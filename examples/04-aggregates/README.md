# Aggregates (Agregados)

## Concepto

Un **Aggregate** es un cluster de objetos de dominio (entities y value objects) que se tratan como una unidad para cambios de datos. Tiene una raíz (Aggregate Root) que garantiza la consistencia del grupo.

## Características Clave

1. **Aggregate Root**: Una entity que actúa como punto de entrada al agregado
2. **Boundary (Límite)**: Define qué objetos están dentro del agregado
3. **Invariantes**: Reglas de negocio que deben mantenerse consistentes
4. **Límite Transaccional**: Todo el agregado se guarda/carga como una unidad
5. **Referencias Externas**: Solo por ID, no objetos completos

## Reglas de Oro de Aggregates

1. ✅ **Protege invariantes de negocio** dentro del límite del agregado
2. ✅ **Acceso externo solo a través del root**
3. ✅ **Referencias entre aggregates solo por ID**
4. ✅ **Un agregado por transacción** (generalmente)
5. ✅ **Diseña aggregates pequeños** para mejor rendimiento

## Ejemplo 1: Order Aggregate

```typescript
// ============================================
// AGGREGATE ROOT: Order
// ============================================
class Order {
  private readonly orderId: OrderId;
  private customerId: CustomerId;  // Referencia por ID a otro agregado
  private orderLines: OrderLine[];  // Parte del agregado
  private status: OrderStatus;
  private shippingAddress: Address;  // Value Object
  private totalAmount: Money;

  // Invariante: Una orden debe tener al menos una línea
  private static readonly MIN_LINES = 1;
  // Invariante: Una orden no puede exceder 100 líneas
  private static readonly MAX_LINES = 100;

  constructor(orderId: OrderId, customerId: CustomerId, shippingAddress: Address) {
    this.orderId = orderId;
    this.customerId = customerId;
    this.shippingAddress = shippingAddress;
    this.orderLines = [];
    this.status = OrderStatus.DRAFT;
    this.totalAmount = Money.zero();
  }

  // ============================================
  // ACCESO CONTROLADO - Solo a través del root
  // ============================================

  addLine(product: Product, quantity: number): void {
    this.assertCanModify();
    this.assertNotExceedingMaxLines();

    // Crear nueva OrderLine (entidad dentro del agregado)
    const line = new OrderLine(
      this.generateLineId(),
      product.getId(),
      product.getName(),
      product.getPrice(),
      quantity
    );

    this.orderLines.push(line);
    this.recalculateTotal();  // Mantener invariante de total correcto
  }

  removeLine(lineId: OrderLineId): void {
    this.assertCanModify();

    const index = this.orderLines.findIndex(l => l.getId().equals(lineId));
    if (index === -1) {
      throw new Error('Order line not found');
    }

    this.orderLines.splice(index, 1);
    this.recalculateTotal();
  }

  changeLineQuantity(lineId: OrderLineId, newQuantity: number): void {
    this.assertCanModify();

    const line = this.findLine(lineId);
    line.changeQuantity(newQuantity);  // Solo el root puede modificar entidades internas
    this.recalculateTotal();
  }

  // ============================================
  // PROTECCIÓN DE INVARIANTES
  // ============================================

  placeOrder(): void {
    // Invariante: no se puede colocar orden vacía
    if (this.orderLines.length < Order.MIN_LINES) {
      throw new Error('Cannot place order without items');
    }

    // Invariante: no se puede colocar si ya está colocada
    if (this.status !== OrderStatus.DRAFT) {
      throw new Error('Order is already placed');
    }

    this.status = OrderStatus.PLACED;
  }

  cancel(): void {
    if (this.status === OrderStatus.SHIPPED) {
      throw new Error('Cannot cancel shipped order');
    }

    this.status = OrderStatus.CANCELLED;
  }

  ship(): void {
    if (this.status !== OrderStatus.PLACED) {
      throw new Error('Can only ship placed orders');
    }

    this.status = OrderStatus.SHIPPED;
  }

  // ============================================
  // MÉTODOS AUXILIARES PRIVADOS
  // ============================================

  private recalculateTotal(): void {
    // Invariante: el total siempre refleja la suma de las líneas
    this.totalAmount = this.orderLines.reduce(
      (sum, line) => sum.add(line.getSubtotal()),
      Money.zero()
    );
  }

  private assertCanModify(): void {
    if (this.status !== OrderStatus.DRAFT) {
      throw new Error('Cannot modify order in current status');
    }
  }

  private assertNotExceedingMaxLines(): void {
    if (this.orderLines.length >= Order.MAX_LINES) {
      throw new Error(`Order cannot exceed ${Order.MAX_LINES} lines`);
    }
  }

  private findLine(lineId: OrderLineId): OrderLine {
    const line = this.orderLines.find(l => l.getId().equals(lineId));
    if (!line) {
      throw new Error('Order line not found');
    }
    return line;
  }

  private generateLineId(): OrderLineId {
    return new OrderLineId(`${this.orderId.toString()}-${this.orderLines.length + 1}`);
  }

  // ============================================
  // GETTERS - Exposición controlada
  // ============================================

  getId(): OrderId {
    return this.orderId;
  }

  getCustomerId(): CustomerId {
    return this.customerId;
  }

  getTotal(): Money {
    return this.totalAmount;
  }

  getStatus(): OrderStatus {
    return this.status;
  }

  // Retorna copia defensiva para no exponer el array mutable
  getLines(): readonly OrderLine[] {
    return [...this.orderLines];
  }
}

// ============================================
// ENTITY dentro del agregado (NO es aggregate root)
// ============================================
class OrderLine {
  private readonly id: OrderLineId;
  private readonly productId: ProductId;  // Referencia por ID
  private readonly productName: string;
  private readonly unitPrice: Money;
  private quantity: number;

  constructor(
    id: OrderLineId,
    productId: ProductId,
    productName: string,
    unitPrice: Money,
    quantity: number
  ) {
    if (quantity <= 0) {
      throw new Error('Quantity must be positive');
    }

    this.id = id;
    this.productId = productId;
    this.productName = productName;
    this.unitPrice = unitPrice;
    this.quantity = quantity;
  }

  // Solo el Aggregate Root puede llamar este método
  changeQuantity(newQuantity: number): void {
    if (newQuantity <= 0) {
      throw new Error('Quantity must be positive');
    }
    this.quantity = newQuantity;
  }

  getSubtotal(): Money {
    return this.unitPrice.multiply(this.quantity);
  }

  getId(): OrderLineId {
    return this.id;
  }

  getProductId(): ProductId {
    return this.productId;
  }

  getQuantity(): number {
    return this.quantity;
  }
}

enum OrderStatus {
  DRAFT = 'DRAFT',
  PLACED = 'PLACED',
  SHIPPED = 'SHIPPED',
  CANCELLED = 'CANCELLED'
}
```

## Ejemplo 2: BankAccount Aggregate (Más Simple)

```typescript
// ============================================
// AGGREGATE ROOT: BankAccount
// Este es un agregado simple con una sola entity
// ============================================
class BankAccount {
  private readonly accountNumber: AccountNumber;
  private balance: Money;
  private status: AccountStatus;
  private readonly transactions: Transaction[];  // Parte del agregado

  // Invariante de negocio
  private static readonly OVERDRAFT_LIMIT = Money.of(-1000, 'USD');

  constructor(accountNumber: AccountNumber, initialDeposit: Money) {
    if (initialDeposit.isNegative()) {
      throw new Error('Initial deposit cannot be negative');
    }

    this.accountNumber = accountNumber;
    this.balance = initialDeposit;
    this.status = AccountStatus.ACTIVE;
    this.transactions = [];

    // Registrar transacción inicial
    this.recordTransaction(TransactionType.DEPOSIT, initialDeposit);
  }

  // ============================================
  // COMPORTAMIENTO QUE PROTEGE INVARIANTES
  // ============================================

  deposit(amount: Money): void {
    this.assertActive();

    if (amount.isNegative() || amount.isZero()) {
      throw new Error('Deposit amount must be positive');
    }

    this.balance = this.balance.add(amount);
    this.recordTransaction(TransactionType.DEPOSIT, amount);
  }

  withdraw(amount: Money): void {
    this.assertActive();

    if (amount.isNegative() || amount.isZero()) {
      throw new Error('Withdrawal amount must be positive');
    }

    const newBalance = this.balance.subtract(amount);

    // Invariante: no exceder límite de sobregiro
    if (newBalance.isLessThan(BankAccount.OVERDRAFT_LIMIT)) {
      throw new OverdraftLimitExceededError(newBalance);
    }

    this.balance = newBalance;
    this.recordTransaction(TransactionType.WITHDRAWAL, amount);
  }

  close(): void {
    // Invariante: solo se puede cerrar con balance cero
    if (!this.balance.isZero()) {
      throw new Error('Cannot close account with non-zero balance');
    }

    this.status = AccountStatus.CLOSED;
  }

  private assertActive(): void {
    if (this.status !== AccountStatus.ACTIVE) {
      throw new Error('Account is not active');
    }
  }

  private recordTransaction(type: TransactionType, amount: Money): void {
    const transaction = new Transaction(
      new TransactionId(this.generateTransactionId()),
      type,
      amount,
      new Date(),
      this.balance  // Balance después de la transacción
    );

    this.transactions.push(transaction);
  }

  private generateTransactionId(): string {
    return `${this.accountNumber.toString()}-${this.transactions.length + 1}`;
  }

  getAccountNumber(): AccountNumber {
    return this.accountNumber;
  }

  getBalance(): Money {
    return this.balance;
  }

  getTransactions(): readonly Transaction[] {
    return [...this.transactions];  // Copia defensiva
  }
}

// Value Object dentro del agregado
class Transaction {
  private readonly id: TransactionId;
  private readonly type: TransactionType;
  private readonly amount: Money;
  private readonly timestamp: Date;
  private readonly balanceAfter: Money;

  constructor(
    id: TransactionId,
    type: TransactionType,
    amount: Money,
    timestamp: Date,
    balanceAfter: Money
  ) {
    this.id = id;
    this.type = type;
    this.amount = amount;
    this.timestamp = timestamp;
    this.balanceAfter = balanceAfter;
  }

  // Solo getters - es un value object inmutable
  getId(): TransactionId {
    return this.id;
  }

  getType(): TransactionType {
    return this.type;
  }

  getAmount(): Money {
    return this.amount;
  }

  getTimestamp(): Date {
    return new Date(this.timestamp);
  }

  getBalanceAfter(): Money {
    return this.balanceAfter;
  }
}

enum TransactionType {
  DEPOSIT = 'DEPOSIT',
  WITHDRAWAL = 'WITHDRAWAL'
}

enum AccountStatus {
  ACTIVE = 'ACTIVE',
  CLOSED = 'CLOSED'
}
```

## Ejemplo 3: Referencias Entre Aggregates

```typescript
// ============================================
// AGGREGATE 1: Product
// ============================================
class Product {
  private readonly productId: ProductId;
  private name: string;
  private price: Money;

  // ... métodos
}

// ============================================
// AGGREGATE 2: Customer
// ============================================
class Customer {
  private readonly customerId: CustomerId;
  private name: string;
  private email: Email;

  // ... métodos
}

// ============================================
// AGGREGATE 3: Order
// ============================================
class Order {
  private readonly orderId: OrderId;

  // ✅ CORRECTO: Referencias a otros aggregates por ID
  private customerId: CustomerId;  // No Customer completo

  private orderLines: OrderLine[];

  addLine(product: Product, quantity: number): void {
    // ✅ CORRECTO: Extraer lo necesario y guardar ID
    const line = new OrderLine(
      this.generateLineId(),
      product.getId(),  // Solo el ID, no el Product completo
      product.getName(),  // Datos copiados
      product.getPrice(),
      quantity
    );

    this.orderLines.push(line);
  }
}

class OrderLine {
  // ✅ CORRECTO: Referencia por ID, no objeto completo
  private readonly productId: ProductId;

  // ❌ INCORRECTO sería:
  // private readonly product: Product;  // ¡No!
}
```

### ❌ Anti-patrón: Aggregates Anidados

```typescript
// ¡MAL! No hagas esto
class OrderBad {
  private customer: Customer;  // Aggregate completo dentro de otro
  private orderLines: OrderLineBad[];
}

class OrderLineBad {
  private product: Product;  // Aggregate completo dentro de otro
}

// Problemas:
// 1. Límites transaccionales confusos
// 2. Difícil de persistir
// 3. Posibles inconsistencias
// 4. Carga innecesaria de datos
```

## Diseño de Aggregates: ¿Qué va adentro?

### Checklist para Definir Límites

Incluye en el aggregate:

- ✅ Entities y Value Objects que deben cambiar juntos
- ✅ Objetos cuyas invariantes están fuertemente relacionadas
- ✅ Objetos que no tienen sentido sin el aggregate root

Mantén fuera del aggregate:

- ❌ Entities que tienen su propio ciclo de vida independiente
- ❌ Datos que pueden estar en caché o compartirse
- ❌ Relaciones que pueden ser eventuales (no necesitan consistencia inmediata)

### Ejemplo: E-Commerce

```typescript
// ✅ BUEN DISEÑO: Aggregates separados

// Aggregate 1: Customer
class Customer {
  private readonly customerId: CustomerId;
  private name: string;
  private email: Email;
  private shippingAddresses: Address[];  // Colección de value objects
}

// Aggregate 2: Product
class Product {
  private readonly productId: ProductId;
  private name: string;
  private price: Money;
  private stock: number;
}

// Aggregate 3: Order
class Order {
  private readonly orderId: OrderId;
  private customerId: CustomerId;  // Referencia por ID
  private orderLines: OrderLine[];
  // orderLines tiene productId, no Product completo
}

// Aggregate 4: ShoppingCart
class ShoppingCart {
  private readonly cartId: CartId;
  private customerId: CustomerId;  // Referencia por ID
  private items: CartItem[];
}
```

## Tamaño de Aggregates

### 🎯 Principio: Diseña Aggregates Pequeños

```typescript
// ✅ BUENO: Aggregate pequeño, enfocado
class ShoppingCart {
  private readonly cartId: CartId;
  private customerId: CustomerId;
  private items: CartItem[];  // 10-20 items máximo
  private expiresAt: Date;

  // Fácil de cargar, guardar y razonar
}

// ❌ MALO: Aggregate muy grande
class CustomerBad {
  private readonly customerId: CustomerId;
  private name: string;
  private orders: Order[];  // ¡Podrían ser miles!
  private shoppingCart: ShoppingCart;
  private wishlist: Wishlist;
  private paymentMethods: PaymentMethod[];
  private addresses: Address[];

  // Problemas:
  // - Lento de cargar
  // - Conflictos de concurrencia
  // - Difícil de mantener consistente
}
```

### Regla Práctica

- 🟢 **Pequeño**: 1-5 entities/value objects → Óptimo
- 🟡 **Medio**: 5-15 entities/value objects → Aceptable
- 🔴 **Grande**: 15+ entities/value objects → Considera dividir

## Consistencia Eventual Entre Aggregates

```typescript
// Dos aggregates que necesitan sincronizarse
class Order {
  placeOrder(): void {
    this.status = OrderStatus.PLACED;

    // ✅ CORRECTO: Emitir evento para actualizar otro aggregate
    this.addDomainEvent(new OrderPlacedEvent(
      this.orderId,
      this.customerId,
      this.orderLines.map(l => l.getProductId())
    ));

    // ❌ INCORRECTO: No modificar directamente otro aggregate
    // product.reserveStock(quantity);  // ¡No!
  }
}

class Product {
  // Este aggregate escucha eventos y actualiza su stock
  on(event: OrderPlacedEvent): void {
    // Consistencia eventual
    this.reserveStock(event.productQuantities);
  }
}
```

## Ejercicio Práctico

**Diseña los aggregates para un sistema de biblioteca:**

Entidades:
- Book (Libro físico con ISBN, ubicación)
- Member (Miembro de la biblioteca)
- Loan (Préstamo de libro)
- Reservation (Reserva de libro)

### Preguntas:
1. ¿Cuántos aggregates hay?
2. ¿Cuál es el root de cada uno?
3. ¿Qué invariantes protege cada aggregate?

### Solución sugerida:

```typescript
// Aggregate 1: Member
class Member {
  private readonly memberId: MemberId;
  private name: string;
  // Invariante: máximo 5 préstamos activos
  private activeLoansCount: number;

  canBorrow(): boolean {
    return this.activeLoansCount < 5;
  }
}

// Aggregate 2: Book
class Book {
  private readonly bookId: BookId;
  private isbn: ISBN;
  private status: BookStatus;  // AVAILABLE, LOANED, RESERVED
}

// Aggregate 3: Loan
class Loan {
  private readonly loanId: LoanId;
  private memberId: MemberId;  // Referencia por ID
  private bookId: BookId;      // Referencia por ID
  private dueDate: Date;
  private returnedAt: Date | null;

  // Invariante: no se puede devolver dos veces
  returnBook(): void {
    if (this.returnedAt !== null) {
      throw new Error('Book already returned');
    }
    this.returnedAt = new Date();
  }
}
```

## Puntos Clave

1. **Aggregate Root** controla el acceso a todo el aggregate
2. **Protege invariantes** de negocio dentro del aggregate
3. **Referencias externas solo por ID**, no objetos completos
4. **Diseña aggregates pequeños** para mejor rendimiento
5. **Un aggregate por transacción** (generalmente)
6. **Consistencia eventual** entre aggregates

## Referencias

- DDD Book: Capítulo 6 - "The Life Cycle of a Domain Object"
- Ver también: `05-repositories/` para persistencia de aggregates
