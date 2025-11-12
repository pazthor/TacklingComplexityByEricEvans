# Bounded Context (Contexto Delimitado)

## Concepto

Un **Bounded Context** es un límite explícito dentro del cual un modelo de dominio particular es definido y aplicable. Es el contexto en el que el lenguaje ubicuo tiene un significado específico.

## Características Clave

1. **Límite Explícito**: Define dónde termina un modelo y empieza otro
2. **Modelo Unificado**: Dentro del contexto, hay un solo modelo consistente
3. **Lenguaje Propio**: Términos del lenguaje ubicuo tienen significado específico
4. **Autonomía**: Puede evolucionar independientemente
5. **Ownership**: Generalmente un equipo por contexto

## ¿Por qué Bounded Contexts?

**Problema**: En sistemas grandes, diferentes partes del negocio usan los mismos términos con significados diferentes.

**Solución**: Dividir el sistema en contextos donde cada término tiene un significado claro y único.

## Ejemplo 1: E-Commerce - Múltiples Contextos

### Contexto 1: Catalog (Catálogo)

```typescript
// ============================================
// BOUNDED CONTEXT: Catalog
// Propósito: Mostrar productos disponibles
// ============================================

// En este contexto, "Product" es información para mostrar
class Product {
  private readonly productId: ProductId;
  private name: string;
  private description: string;
  private price: Money;
  private images: ProductImage[];
  private category: Category;
  private searchTags: string[];

  // Comportamiento enfocado en búsqueda y presentación
  matches(searchTerm: string): boolean {
    return this.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
           this.searchTags.some(tag => tag.includes(searchTerm));
  }

  isInCategory(category: Category): boolean {
    return this.category.equals(category);
  }

  getDisplayPrice(): string {
    return this.price.format();
  }
}

// Value Objects específicos de este contexto
class ProductImage {
  constructor(
    readonly url: string,
    readonly altText: string,
    readonly order: number
  ) {}
}

class Category {
  constructor(
    readonly id: string,
    readonly name: string,
    readonly parentCategory?: Category
  ) {}
}

// Servicios del contexto
class ProductSearchService {
  constructor(private readonly productRepository: ProductRepository) {}

  async search(criteria: SearchCriteria): Promise<Product[]> {
    // Lógica de búsqueda específica del catálogo
    return this.productRepository.findByCriteria(criteria);
  }
}
```

### Contexto 2: Inventory (Inventario)

```typescript
// ============================================
// BOUNDED CONTEXT: Inventory
// Propósito: Gestionar stock y disponibilidad
// ============================================

// En este contexto, "Product" es sobre stock y ubicación
class Product {
  private readonly sku: SKU;  // Diferente ID que en Catalog
  private readonly warehouseLocation: WarehouseLocation;
  private quantityOnHand: number;
  private quantityReserved: number;
  private reorderPoint: number;

  // Comportamiento enfocado en disponibilidad
  getAvailableQuantity(): number {
    return this.quantityOnHand - this.quantityReserved;
  }

  reserve(quantity: number): void {
    if (this.getAvailableQuantity() < quantity) {
      throw new InsufficientInventoryError(this.sku, quantity);
    }

    this.quantityReserved += quantity;
  }

  restock(quantity: number): void {
    this.quantityOnHand += quantity;
  }

  needsReorder(): boolean {
    return this.getAvailableQuantity() <= this.reorderPoint;
  }
}

// Value Objects específicos de este contexto
class SKU {
  constructor(readonly value: string) {
    if (!this.isValid(value)) {
      throw new Error('Invalid SKU format');
    }
  }

  private isValid(sku: string): boolean {
    return /^[A-Z]{3}-\d{6}$/.test(sku);
  }
}

class WarehouseLocation {
  constructor(
    readonly aisle: string,
    readonly rack: string,
    readonly shelf: number
  ) {}

  toString(): string {
    return `${this.aisle}-${this.rack}-${this.shelf}`;
  }
}
```

### Contexto 3: Orders (Pedidos)

```typescript
// ============================================
// BOUNDED CONTEXT: Orders
// Propósito: Procesar pedidos de clientes
// ============================================

// En este contexto, "Product" es solo una referencia
class Order {
  private readonly orderId: OrderId;
  private customerId: CustomerId;
  private orderLines: OrderLine[];
  private status: OrderStatus;

  addLine(productId: ProductId, quantity: number, price: Money): void {
    // Solo guarda referencia al producto (ID)
    const line = new OrderLine(
      this.generateLineId(),
      productId,  // Solo ID, no objeto completo
      quantity,
      price
    );

    this.orderLines.push(line);
  }
}

class OrderLine {
  constructor(
    readonly lineId: OrderLineId,
    readonly productId: ProductId,  // Referencia simple
    readonly quantity: number,
    readonly unitPrice: Money
  ) {}

  getSubtotal(): Money {
    return this.unitPrice.multiply(this.quantity);
  }
}

// En Orders, no necesitamos toda la información del producto
// Solo su ID y precio en el momento de la compra
```

### Contexto 4: Shipping (Envíos)

```typescript
// ============================================
// BOUNDED CONTEXT: Shipping
// Propósito: Gestionar envíos y entregas
// ============================================

// En este contexto, los productos son "paquetes"
class Shipment {
  private readonly shipmentId: ShipmentId;
  private readonly orderId: OrderId;  // Referencia al contexto Orders
  private packages: Package[];
  private shippingAddress: ShippingAddress;
  private carrier: Carrier;
  private status: ShipmentStatus;

  schedulePickup(date: Date): void {
    if (this.status !== ShipmentStatus.PENDING) {
      throw new Error('Cannot schedule pickup for non-pending shipment');
    }

    this.status = ShipmentStatus.SCHEDULED;
  }

  markAsShipped(trackingNumber: TrackingNumber): void {
    this.status = ShipmentStatus.SHIPPED;
  }

  markAsDelivered(): void {
    this.status = ShipmentStatus.DELIVERED;
  }
}

// En Shipping, "Product" se convierte en Package
class Package {
  constructor(
    readonly packageId: PackageId,
    readonly weight: Weight,
    readonly dimensions: Dimensions,
    readonly items: ShipmentItem[]  // Referencia simple a productos
  ) {}

  calculateShippingCost(carrier: Carrier): Money {
    return carrier.calculateCost(this.weight, this.dimensions);
  }
}

class ShipmentItem {
  constructor(
    readonly productId: ProductId,  // Referencia simple
    readonly quantity: number
  ) {}
}
```

## Ejemplo 2: Banking - Múltiples Contextos

### Contexto 1: Customer Management

```typescript
// ============================================
// BOUNDED CONTEXT: Customer Management
// ============================================
class Customer {
  private readonly customerId: CustomerId;
  private personalInfo: PersonalInfo;
  private contactInfo: ContactInfo;
  private kycStatus: KYCStatus;  // Know Your Customer
  private riskRating: RiskRating;

  completeKYC(documents: IdentityDocument[]): void {
    // Validar documentos
    this.kycStatus = KYCStatus.VERIFIED;
  }

  updateRiskRating(newRating: RiskRating): void {
    this.riskRating = newRating;
  }
}

class PersonalInfo {
  constructor(
    readonly fullName: string,
    readonly dateOfBirth: Date,
    readonly nationality: string
  ) {}
}
```

### Contexto 2: Accounts

```typescript
// ============================================
// BOUNDED CONTEXT: Accounts
// ============================================
class BankAccount {
  private readonly accountNumber: AccountNumber;
  private readonly customerId: CustomerId;  // Referencia a Customer Management
  private balance: Money;
  private accountType: AccountType;
  private transactions: Transaction[];

  deposit(amount: Money): void {
    this.balance = this.balance.add(amount);
    this.recordTransaction(TransactionType.DEPOSIT, amount);
  }

  withdraw(amount: Money): void {
    if (this.balance.isLessThan(amount)) {
      throw new InsufficientFundsError();
    }

    this.balance = this.balance.subtract(amount);
    this.recordTransaction(TransactionType.WITHDRAWAL, amount);
  }
}

enum AccountType {
  CHECKING = 'CHECKING',
  SAVINGS = 'SAVINGS',
  INVESTMENT = 'INVESTMENT'
}
```

### Contexto 3: Lending

```typescript
// ============================================
// BOUNDED CONTEXT: Lending
// ============================================
class LoanApplication {
  private readonly applicationId: ApplicationId;
  private readonly applicantId: CustomerId;  // Referencia a Customer
  private requestedAmount: Money;
  private purpose: LoanPurpose;
  private status: ApplicationStatus;
  private creditScore: CreditScore;

  submit(): void {
    this.status = ApplicationStatus.SUBMITTED;
  }

  approve(terms: LoanTerms): Loan {
    this.status = ApplicationStatus.APPROVED;

    return new Loan(
      new LoanId(generateId()),
      this.applicantId,
      this.requestedAmount,
      terms
    );
  }

  reject(reason: string): void {
    this.status = ApplicationStatus.REJECTED;
  }
}

class Loan {
  private readonly loanId: LoanId;
  private readonly borrowerId: CustomerId;
  private principal: Money;
  private interestRate: number;
  private remainingBalance: Money;
  private payments: Payment[];

  makePayment(amount: Money): void {
    if (amount.isLessThan(this.calculateMinimumPayment())) {
      throw new InsufficientPaymentError();
    }

    this.remainingBalance = this.remainingBalance.subtract(amount);
    this.payments.push(new Payment(amount, new Date()));
  }

  calculateMinimumPayment(): Money {
    // Cálculo del pago mínimo
    return this.remainingBalance.multiply(0.02);  // 2% del balance
  }
}
```

## Identificando Límites de Bounded Contexts

### Señales de que necesitas un nuevo Bounded Context

✅ **Crea un nuevo contexto si:**
- Diferentes equipos trabajan en diferentes partes
- Mismo término significa cosas diferentes
- Diferentes reglas de negocio aplican
- Diferentes modelos de datos
- Diferentes ciclos de evolución

### Ejemplo: ¿Es "Customer" lo mismo en todos lados?

```typescript
// Contexto: Sales (Ventas)
class Customer {
  // Enfocado en historial de compras
  private purchaseHistory: Order[];
  private loyaltyPoints: number;

  canGetDiscount(): boolean {
    return this.loyaltyPoints > 1000;
  }
}

// Contexto: Support (Soporte)
class Customer {
  // Enfocado en tickets y problemas
  private supportTickets: Ticket[];
  private satisfactionRating: number;

  needsPrioritySupport(): boolean {
    return this.supportTickets.filter(t => t.isOpen()).length > 3;
  }
}

// Contexto: Billing (Facturación)
class Customer {
  // Enfocado en pagos
  private paymentMethods: PaymentMethod[];
  private invoices: Invoice[];
  private creditLimit: Money;

  canPurchase(amount: Money): boolean {
    return this.creditLimit.isGreaterThanOrEqual(amount);
  }
}

// ¡Son modelos DIFERENTES aunque compartan el nombre!
```

## Context Map (Mapeo entre Contextos)

```typescript
// ============================================
// INTEGRACIÓN entre contextos
// ============================================

// Orders Context emite evento
class OrderPlacedEvent {
  constructor(
    readonly orderId: OrderId,
    readonly customerId: CustomerId,
    readonly items: Array<{ productId: ProductId; quantity: number }>
  ) {}
}

// Inventory Context escucha y reacciona
class ReserveInventoryHandler {
  async handle(event: OrderPlacedEvent): Promise<void> {
    for (const item of event.items) {
      // Traducir ProductId de Orders a SKU de Inventory
      const sku = await this.translateProductIdToSKU(item.productId);

      const product = await this.inventoryRepository.findBySKU(sku);
      product.reserve(item.quantity);

      await this.inventoryRepository.save(product);
    }
  }

  private async translateProductIdToSKU(productId: ProductId): Promise<SKU> {
    // Traducción entre modelos de diferentes contextos
    const mapping = await this.mappingRepository.findMapping(productId);
    return mapping.sku;
  }
}
```

## Organización de Código por Bounded Context

```
src/
├── contexts/
│   ├── catalog/
│   │   ├── domain/
│   │   │   ├── Product.ts
│   │   │   ├── Category.ts
│   │   │   └── ProductRepository.ts
│   │   ├── application/
│   │   │   └── ProductSearchService.ts
│   │   └── infrastructure/
│   │       └── PostgresProductRepository.ts
│   │
│   ├── inventory/
│   │   ├── domain/
│   │   │   ├── Product.ts  (¡Diferente Product!)
│   │   │   ├── SKU.ts
│   │   │   └── InventoryRepository.ts
│   │   ├── application/
│   │   │   └── InventoryService.ts
│   │   └── infrastructure/
│   │       └── PostgresInventoryRepository.ts
│   │
│   ├── orders/
│   │   ├── domain/
│   │   │   ├── Order.ts
│   │   │   ├── OrderLine.ts
│   │   │   └── OrderRepository.ts
│   │   ├── application/
│   │   │   └── OrderService.ts
│   │   └── infrastructure/
│   │       └── PostgresOrderRepository.ts
│   │
│   └── shipping/
│       ├── domain/
│       │   ├── Shipment.ts
│       │   ├── Package.ts
│       │   └── ShipmentRepository.ts
│       ├── application/
│       │   └── ShippingService.ts
│       └── infrastructure/
│           └── PostgresShipmentRepository.ts
│
└── shared-kernel/
    ├── Money.ts
    ├── Email.ts
    └── Address.ts
```

## Ejercicio Práctico

**Sistema de Universidad**

Identifica los bounded contexts y sus modelos:

### Dominios:
- Admisiones
- Registro Académico
- Biblioteca
- Finanzas
- Recursos Humanos

### ¿Cómo modelarías "Student" en cada contexto?

### Solución sugerida:

```typescript
// Context: Admissions
class Applicant {
  private applicationStatus: ApplicationStatus;
  private testScores: TestScore[];
  private essays: Essay[];
}

// Context: Academic Registry
class Student {
  private enrolledCourses: Course[];
  private grades: Grade[];
  private gpa: number;
}

// Context: Library
class LibraryMember {
  private activeLoans: Loan[];
  private fines: Money;
}

// Context: Finance
class Student {
  private tuitionBalance: Money;
  private paymentHistory: Payment[];
  private scholarships: Scholarship[];
}

// Context: HR (para estudiantes que trabajan)
class StudentEmployee {
  private position: Position;
  private hoursWorked: number;
  private payRate: Money;
}
```

## Puntos Clave

1. **Límites Explícitos**: Define claramente dónde termina un contexto
2. **Modelo Unificado**: Un solo modelo consistente dentro del contexto
3. **Lenguaje Específico**: Términos tienen significado claro en su contexto
4. **Autonomía**: Contextos evolucionan independientemente
5. **Mismo Nombre, Diferente Significado**: "Customer" puede ser diferente en cada contexto
6. **Un Equipo por Contexto**: Facilita ownership y evolución

## Referencias

- DDD Book: Capítulo 14 - "Maintaining Model Integrity"
- Ver también: `09-context-mapping/` para relaciones entre contextos
