# Repositories (Repositorios)

## Concepto

Un **Repository** es una abstracción que encapsula la lógica de acceso a datos, permitiendo trabajar con aggregates como si fueran colecciones en memoria.

## Características Clave

1. **Abstracción de Persistencia**: Oculta detalles de almacenamiento
2. **Orientado al Dominio**: Métodos expresan conceptos del negocio
3. **Trabaja con Aggregates Completos**: Carga/guarda aggregates enteros
4. **Un Repository por Aggregate Root**: No para entities internas
5. **Interface en la Capa de Dominio**: Implementación en Infraestructura

## ¿Cuándo usar un Repository?

✅ **Usa Repository para:**
- Cada Aggregate Root
- Cuando necesitas consultas complejas
- Para aislar el dominio de la persistencia

❌ **No uses Repository para:**
- Entities que no son aggregate roots
- Value Objects (se persisten con su aggregate)
- Objetos de solo lectura simples

## Ejemplo 1: Order Repository

### Interface (Capa de Dominio)

```typescript
// ============================================
// REPOSITORY INTERFACE - En la capa de dominio
// ============================================
interface OrderRepository {
  // Encontrar por identidad
  findById(orderId: OrderId): Promise<Order | null>;

  // Encontrar por criterios de negocio
  findByCustomer(customerId: CustomerId): Promise<Order[]>;

  findPendingOrders(): Promise<Order[]>;

  findOrdersPlacedBetween(start: Date, end: Date): Promise<Order[]>;

  // Persistencia
  save(order: Order): Promise<void>;

  // Eliminar (si aplica)
  remove(order: Order): Promise<void>;

  // Consultas específicas del dominio
  countOrdersByCustomer(customerId: CustomerId): Promise<number>;

  getTotalRevenueForPeriod(start: Date, end: Date): Promise<Money>;
}
```

### Implementación (Capa de Infraestructura)

```typescript
// ============================================
// IMPLEMENTACIÓN CON BASE DE DATOS
// ============================================
class PostgresOrderRepository implements OrderRepository {
  constructor(private readonly db: DatabaseConnection) {}

  async findById(orderId: OrderId): Promise<Order | null> {
    // Cargar el aggregate completo
    const orderData = await this.db.query(
      'SELECT * FROM orders WHERE order_id = $1',
      [orderId.toString()]
    );

    if (!orderData) {
      return null;
    }

    // Cargar también las order lines (parte del aggregate)
    const linesData = await this.db.query(
      'SELECT * FROM order_lines WHERE order_id = $1',
      [orderId.toString()]
    );

    // Reconstruir el aggregate desde los datos
    return this.toDomain(orderData, linesData);
  }

  async findByCustomer(customerId: CustomerId): Promise<Order[]> {
    const ordersData = await this.db.query(
      'SELECT * FROM orders WHERE customer_id = $1',
      [customerId.toString()]
    );

    // Cargar todas las órdenes con sus líneas
    const orders: Order[] = [];
    for (const orderData of ordersData) {
      const linesData = await this.db.query(
        'SELECT * FROM order_lines WHERE order_id = $1',
        [orderData.order_id]
      );

      orders.push(this.toDomain(orderData, linesData));
    }

    return orders;
  }

  async findPendingOrders(): Promise<Order[]> {
    const ordersData = await this.db.query(
      'SELECT * FROM orders WHERE status = $1',
      [OrderStatus.PLACED]
    );

    return this.reconstructOrders(ordersData);
  }

  async save(order: Order): Promise<void> {
    // Convertir aggregate a formato de persistencia
    const orderData = this.toDatabase(order);

    // Usar transacción para mantener consistencia del aggregate
    await this.db.transaction(async (trx) => {
      // Guardar el aggregate root
      await trx.query(
        `INSERT INTO orders (order_id, customer_id, status, total, created_at)
         VALUES ($1, $2, $3, $4, $5)
         ON CONFLICT (order_id) DO UPDATE
         SET status = $3, total = $4`,
        [
          orderData.orderId,
          orderData.customerId,
          orderData.status,
          orderData.total,
          orderData.createdAt
        ]
      );

      // Eliminar líneas antiguas
      await trx.query(
        'DELETE FROM order_lines WHERE order_id = $1',
        [orderData.orderId]
      );

      // Guardar líneas nuevas
      for (const line of orderData.lines) {
        await trx.query(
          `INSERT INTO order_lines (line_id, order_id, product_id, quantity, unit_price)
           VALUES ($1, $2, $3, $4, $5)`,
          [line.lineId, orderData.orderId, line.productId, line.quantity, line.unitPrice]
        );
      }
    });
  }

  async remove(order: Order): Promise<void> {
    await this.db.transaction(async (trx) => {
      // Eliminar líneas primero (foreign key)
      await trx.query(
        'DELETE FROM order_lines WHERE order_id = $1',
        [order.getId().toString()]
      );

      // Eliminar orden
      await trx.query(
        'DELETE FROM orders WHERE order_id = $1',
        [order.getId().toString()]
      );
    });
  }

  async countOrdersByCustomer(customerId: CustomerId): Promise<number> {
    const result = await this.db.query(
      'SELECT COUNT(*) as count FROM orders WHERE customer_id = $1',
      [customerId.toString()]
    );

    return parseInt(result.count);
  }

  async getTotalRevenueForPeriod(start: Date, end: Date): Promise<Money> {
    const result = await this.db.query(
      `SELECT SUM(total) as revenue
       FROM orders
       WHERE created_at BETWEEN $1 AND $2
       AND status != $3`,
      [start, end, OrderStatus.CANCELLED]
    );

    return Money.of(parseFloat(result.revenue || '0'), 'USD');
  }

  // ============================================
  // MÉTODOS PRIVADOS DE MAPEO
  // ============================================

  private toDomain(orderData: any, linesData: any[]): Order {
    // Reconstruir aggregate desde datos persistidos
    const order = new Order(
      new OrderId(orderData.order_id),
      new CustomerId(orderData.customer_id),
      new Address(
        orderData.ship_street,
        orderData.ship_city,
        orderData.ship_state,
        orderData.ship_zip,
        orderData.ship_country
      )
    );

    // Reconstruir líneas
    for (const lineData of linesData) {
      const line = new OrderLine(
        new OrderLineId(lineData.line_id),
        new ProductId(lineData.product_id),
        lineData.product_name,
        Money.of(lineData.unit_price, 'USD'),
        lineData.quantity
      );

      // Agregar al aggregate (usando reflection o método especial)
      order['orderLines'].push(line);
    }

    return order;
  }

  private toDatabase(order: Order): any {
    // Convertir aggregate a formato de base de datos
    return {
      orderId: order.getId().toString(),
      customerId: order.getCustomerId().toString(),
      status: order.getStatus(),
      total: order.getTotal().getAmount(),
      createdAt: new Date(),
      lines: order.getLines().map(line => ({
        lineId: line.getId().toString(),
        productId: line.getProductId().toString(),
        quantity: line.getQuantity(),
        unitPrice: line.getSubtotal().getAmount()
      }))
    };
  }

  private async reconstructOrders(ordersData: any[]): Promise<Order[]> {
    const orders: Order[] = [];

    for (const orderData of ordersData) {
      const linesData = await this.db.query(
        'SELECT * FROM order_lines WHERE order_id = $1',
        [orderData.order_id]
      );

      orders.push(this.toDomain(orderData, linesData));
    }

    return orders;
  }
}
```

## Ejemplo 2: Customer Repository

```typescript
// ============================================
// REPOSITORY INTERFACE
// ============================================
interface CustomerRepository {
  findById(customerId: CustomerId): Promise<Customer | null>;

  findByEmail(email: Email): Promise<Customer | null>;

  findActiveCustomers(): Promise<Customer[]>;

  save(customer: Customer): Promise<void>;

  exists(customerId: CustomerId): Promise<boolean>;
}

// ============================================
// IMPLEMENTACIÓN IN-MEMORY (Para Testing)
// ============================================
class InMemoryCustomerRepository implements CustomerRepository {
  private customers: Map<string, Customer> = new Map();

  async findById(customerId: CustomerId): Promise<Customer | null> {
    return this.customers.get(customerId.toString()) || null;
  }

  async findByEmail(email: Email): Promise<Customer | null> {
    for (const customer of this.customers.values()) {
      if (customer.getEmail().equals(email)) {
        return customer;
      }
    }
    return null;
  }

  async findActiveCustomers(): Promise<Customer[]> {
    return Array.from(this.customers.values())
      .filter(c => c.isActive());
  }

  async save(customer: Customer): Promise<void> {
    // Clonar para simular persistencia
    this.customers.set(
      customer.getId().toString(),
      this.clone(customer)
    );
  }

  async exists(customerId: CustomerId): Promise<boolean> {
    return this.customers.has(customerId.toString());
  }

  // Método auxiliar para testing
  clear(): void {
    this.customers.clear();
  }

  private clone(customer: Customer): Customer {
    // Implementación de clonado profundo
    return JSON.parse(JSON.stringify(customer));
  }
}
```

## Ejemplo 3: Repository con Specifications

```typescript
// ============================================
// REPOSITORY CON ESPECIFICACIONES
// ============================================
interface ProductRepository {
  findById(productId: ProductId): Promise<Product | null>;

  // Uso de Specification para consultas complejas
  findBySpecification(spec: Specification<Product>): Promise<Product[]>;

  save(product: Product): Promise<void>;
}

// Specification (ver ejemplo 13-specifications para más detalle)
interface Specification<T> {
  isSatisfiedBy(candidate: T): boolean;
  toSqlWhere(): string;  // Para traducir a SQL
}

class ProductsInPriceRange implements Specification<Product> {
  constructor(
    private readonly minPrice: Money,
    private readonly maxPrice: Money
  ) {}

  isSatisfiedBy(product: Product): boolean {
    const price = product.getPrice();
    return price.isGreaterThanOrEqual(this.minPrice) &&
           price.isLessThanOrEqual(this.maxPrice);
  }

  toSqlWhere(): string {
    return `price BETWEEN ${this.minPrice.getAmount()} AND ${this.maxPrice.getAmount()}`;
  }
}

class SqlProductRepository implements ProductRepository {
  constructor(private readonly db: DatabaseConnection) {}

  async findBySpecification(spec: Specification<Product>): Promise<Product[]> {
    // Traducir specification a SQL
    const whereClause = spec.toSqlWhere();

    const productsData = await this.db.query(
      `SELECT * FROM products WHERE ${whereClause}`
    );

    return productsData.map(data => this.toDomain(data));
  }

  // ... otros métodos
}
```

## Patrones de Repository

### 1. Collection-Like Interface

```typescript
interface OrderRepository {
  // Como una colección
  findById(id: OrderId): Promise<Order | null>;
  findAll(): Promise<Order[]>;
  save(order: Order): Promise<void>;
  remove(order: Order): Promise<void>;
  count(): Promise<number>;
}
```

### 2. Query Methods Específicos del Dominio

```typescript
interface OrderRepository {
  // ✅ BUENO: Lenguaje del dominio
  findOverdueOrders(): Promise<Order[]>;
  findHighValueOrders(threshold: Money): Promise<Order[]>;
  findOrdersRequiringApproval(): Promise<Order[]>;

  // ❌ MALO: Lenguaje técnico genérico
  findByStatusAndAmountGreaterThan(status: string, amount: number): Promise<Order[]>;
}
```

### 3. Unit of Work Pattern

```typescript
// ============================================
// UNIT OF WORK - Gestiona múltiples repositories
// ============================================
interface UnitOfWork {
  orderRepository: OrderRepository;
  customerRepository: CustomerRepository;
  productRepository: ProductRepository;

  commit(): Promise<void>;
  rollback(): Promise<void>;
}

class DatabaseUnitOfWork implements UnitOfWork {
  constructor(private readonly db: DatabaseConnection) {
    this.orderRepository = new PostgresOrderRepository(db);
    this.customerRepository = new PostgresCustomerRepository(db);
    this.productRepository = new PostgresProductRepository(db);
  }

  orderRepository: OrderRepository;
  customerRepository: CustomerRepository;
  productRepository: ProductRepository;

  async commit(): Promise<void> {
    await this.db.commit();
  }

  async rollback(): Promise<void> {
    await this.db.rollback();
  }
}

// Uso
async function placeOrder(
  orderId: OrderId,
  customerId: CustomerId,
  uow: UnitOfWork
): Promise<void> {
  const customer = await uow.customerRepository.findById(customerId);
  if (!customer) {
    throw new Error('Customer not found');
  }

  const order = new Order(orderId, customerId, customer.getDefaultAddress());

  // ... agregar líneas, etc.

  await uow.orderRepository.save(order);
  await uow.commit();  // Commit de todo junto
}
```

## Testing con Repositories

```typescript
describe('OrderService', () => {
  let orderRepository: OrderRepository;
  let customerRepository: CustomerRepository;

  beforeEach(() => {
    // Usar implementación in-memory para testing
    orderRepository = new InMemoryOrderRepository();
    customerRepository = new InMemoryCustomerRepository();
  });

  it('should place order for existing customer', async () => {
    // Arrange
    const customer = new Customer(
      new CustomerId('CUST-1'),
      'John Doe',
      new Email('[email protected]')
    );
    await customerRepository.save(customer);

    // Act
    const order = new Order(
      new OrderId('ORD-1'),
      customer.getId(),
      customer.getDefaultAddress()
    );
    order.addLine(product, 2);
    order.placeOrder();

    await orderRepository.save(order);

    // Assert
    const savedOrder = await orderRepository.findById(new OrderId('ORD-1'));
    expect(savedOrder).not.toBeNull();
    expect(savedOrder!.getStatus()).toBe(OrderStatus.PLACED);
  });
});
```

## Repository vs DAO

### ❌ DAO (Data Access Object) - Enfoque Técnico

```typescript
// Enfoque técnico, centrado en tablas
interface OrderDAO {
  insert(orderData: any): Promise<void>;
  update(orderData: any): Promise<void>;
  delete(orderId: string): Promise<void>;
  selectById(orderId: string): Promise<any>;
  selectAll(): Promise<any[]>;
}
```

### ✅ Repository - Enfoque de Dominio

```typescript
// Enfoque de dominio, centrado en aggregates
interface OrderRepository {
  save(order: Order): Promise<void>;  // No "insert" o "update"
  remove(order: Order): Promise<void>;  // No "delete"
  findById(orderId: OrderId): Promise<Order | null>;  // Retorna objetos de dominio
  findPendingOrders(): Promise<Order[]>;  // Lenguaje del dominio
}
```

## Caching en Repositories

```typescript
class CachedOrderRepository implements OrderRepository {
  private cache: Map<string, Order> = new Map();

  constructor(
    private readonly decorated: OrderRepository,
    private readonly cacheTTL: number = 5000  // 5 segundos
  ) {}

  async findById(orderId: OrderId): Promise<Order | null> {
    const cacheKey = orderId.toString();

    // Verificar cache
    if (this.cache.has(cacheKey)) {
      return this.cache.get(cacheKey)!;
    }

    // Cache miss - cargar desde repository real
    const order = await this.decorated.findById(orderId);

    if (order) {
      this.cache.set(cacheKey, order);

      // Expirar después de TTL
      setTimeout(() => {
        this.cache.delete(cacheKey);
      }, this.cacheTTL);
    }

    return order;
  }

  async save(order: Order): Promise<void> {
    // Invalidar cache al guardar
    this.cache.delete(order.getId().toString());

    await this.decorated.save(order);
  }

  // ... otros métodos
}
```

## Puntos Clave

1. **Un Repository por Aggregate Root**: No para entities internas
2. **Abstracción de Persistencia**: El dominio no conoce detalles de BD
3. **Interface en Dominio**: Implementación en Infraestructura
4. **Trabaja con Aggregates Completos**: Carga/guarda todo el aggregate
5. **Lenguaje del Dominio**: Métodos expresan conceptos de negocio
6. **Facilita Testing**: Usa implementaciones in-memory
7. **Collection-Like**: Parece una colección en memoria

## Ejercicio Práctico

Diseña un `LibraryRepository` para el sistema de biblioteca:

```typescript
// Tu tarea: diseñar esta interface
interface LoanRepository {
  // ¿Qué métodos necesitas?
  // Piensa en términos del dominio de biblioteca
}

// Solución sugerida:
interface LoanRepository {
  findById(loanId: LoanId): Promise<Loan | null>;

  // Consultas de negocio
  findActiveLoansForMember(memberId: MemberId): Promise<Loan[]>;
  findOverdueLoans(): Promise<Loan[]>;
  findLoansByBook(bookId: BookId): Promise<Loan[]>;

  // Persistencia
  save(loan: Loan): Promise<void>;

  // Estadísticas
  countActiveLoans(): Promise<number>;
  countOverdueLoansForMember(memberId: MemberId): Promise<number>;
}
```

## Referencias

- DDD Book: Capítulo 6 - "The Life Cycle of a Domain Object"
- Ver también: `04-aggregates/` para entender qué persiste el repository
