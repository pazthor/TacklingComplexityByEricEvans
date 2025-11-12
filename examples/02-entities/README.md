# Entities (Entidades)

## Concepto

Una **Entity** es un objeto que tiene una **identidad única** que persiste a través del tiempo y diferentes estados. La identidad es lo que define a la entidad, no sus atributos.

## Características Clave

1. **Identidad Única**: Tiene un identificador que no cambia
2. **Mutabilidad**: Sus atributos pueden cambiar en el tiempo
3. **Continuidad**: La misma entidad persiste a través de su ciclo de vida
4. **Igualdad por Identidad**: Dos entidades son iguales si tienen el mismo ID

## ¿Cuándo usar una Entity?

✅ **Usa Entity si:**
- El objeto tiene un identificador único
- Necesitas rastrear cambios en el tiempo
- Importa "cuál" objeto es, no solo "qué" atributos tiene
- El objeto tiene un ciclo de vida

❌ **No uses Entity si:**
- Solo importan los atributos, no la identidad
- El objeto es intercambiable con otro que tenga los mismos valores
- (En ese caso, usa un Value Object)

## Ejemplo 1: Usuario

### Implementación

```typescript
// Usuario es una ENTITY porque tiene identidad única
class User {
  private readonly id: UserId;  // Identidad inmutable
  private email: Email;         // Atributos mutables
  private name: string;
  private createdAt: Date;

  constructor(id: UserId, email: Email, name: string) {
    this.id = id;
    this.email = email;
    this.name = name;
    this.createdAt = new Date();
  }

  // La identidad nunca cambia
  getId(): UserId {
    return this.id;
  }

  // Los atributos pueden cambiar
  changeEmail(newEmail: Email): void {
    // Validación de negocio
    if (!newEmail.isValid()) {
      throw new Error('Invalid email');
    }
    this.email = newEmail;
  }

  changeName(newName: string): void {
    if (!newName || newName.trim().length === 0) {
      throw new Error('Name cannot be empty');
    }
    this.name = newName;
  }

  // Igualdad basada en IDENTIDAD, no en atributos
  equals(other: User): boolean {
    return this.id.equals(other.id);
  }
}

// Value Object para el ID
class UserId {
  private readonly value: string;

  constructor(value: string) {
    if (!value) {
      throw new Error('UserId cannot be empty');
    }
    this.value = value;
  }

  equals(other: UserId): boolean {
    return this.value === other.value;
  }

  toString(): string {
    return this.value;
  }
}
```

### Por qué User es una Entity

```typescript
// Mismo usuario, diferentes estados
const user1 = new User(
  new UserId('123'),
  new Email('[email protected]'),
  'John Doe'
);

user1.changeName('John Smith');  // Cambió el nombre
user1.changeEmail(new Email('[email protected]'));  // Cambió el email

// Sigue siendo el MISMO usuario porque tiene el mismo ID
const user2 = new User(
  new UserId('123'),  // Mismo ID
  new Email('[email protected]'),
  'Different Name'
);

console.log(user1.equals(user2));  // true - mismo ID = mismo usuario
// Aunque los atributos sean diferentes, es el MISMO usuario
```

## Ejemplo 2: Orden de Compra

```typescript
class Order {
  private readonly orderId: OrderId;
  private customerId: CustomerId;
  private items: OrderLine[];
  private status: OrderStatus;
  private totalAmount: Money;
  private placedAt: Date;

  constructor(orderId: OrderId, customerId: CustomerId) {
    this.orderId = orderId;
    this.customerId = customerId;
    this.items = [];
    this.status = OrderStatus.DRAFT;
    this.totalAmount = Money.zero();
    this.placedAt = new Date();
  }

  // Identidad
  getOrderId(): OrderId {
    return this.orderId;
  }

  // Comportamiento que cambia el estado
  addItem(product: Product, quantity: number): void {
    if (this.status !== OrderStatus.DRAFT) {
      throw new Error('Cannot modify a placed order');
    }

    const line = new OrderLine(product, quantity);
    this.items.push(line);
    this.recalculateTotal();
  }

  placeOrder(): void {
    if (this.items.length === 0) {
      throw new Error('Cannot place an empty order');
    }

    this.status = OrderStatus.PLACED;
  }

  cancel(): void {
    if (this.status === OrderStatus.SHIPPED) {
      throw new Error('Cannot cancel a shipped order');
    }

    this.status = OrderStatus.CANCELLED;
  }

  private recalculateTotal(): void {
    this.totalAmount = this.items.reduce(
      (sum, line) => sum.add(line.getSubtotal()),
      Money.zero()
    );
  }

  // Igualdad por identidad
  equals(other: Order): boolean {
    return this.orderId.equals(other.orderId);
  }
}

enum OrderStatus {
  DRAFT = 'DRAFT',
  PLACED = 'PLACED',
  SHIPPED = 'SHIPPED',
  CANCELLED = 'CANCELLED'
}
```

### Ciclo de vida de la Entity

```typescript
// La orden pasa por diferentes estados
const order = new Order(
  new OrderId('ORD-001'),
  new CustomerId('CUST-123')
);

order.addItem(product1, 2);
order.addItem(product2, 1);
// Estado: DRAFT, tiene items

order.placeOrder();
// Estado: PLACED, mismo ID

// ... tiempo después ...
order.cancel();
// Estado: CANCELLED, SIGUE SIENDO LA MISMA ORDEN

// La identidad persiste a través de todos los cambios
```

## Ejemplo 3: Cuenta Bancaria

```typescript
class BankAccount {
  private readonly accountNumber: AccountNumber;
  private balance: Money;
  private status: AccountStatus;
  private transactions: Transaction[];

  constructor(accountNumber: AccountNumber, initialDeposit: Money) {
    this.accountNumber = accountNumber;
    this.balance = initialDeposit;
    this.status = AccountStatus.ACTIVE;
    this.transactions = [];
  }

  deposit(amount: Money): void {
    if (this.status !== AccountStatus.ACTIVE) {
      throw new Error('Account is not active');
    }

    this.balance = this.balance.add(amount);
    this.transactions.push(
      new Transaction(TransactionType.DEPOSIT, amount)
    );
  }

  withdraw(amount: Money): void {
    if (this.status !== AccountStatus.ACTIVE) {
      throw new Error('Account is not active');
    }

    if (this.balance.isLessThan(amount)) {
      throw new InsufficientFundsError();
    }

    this.balance = this.balance.subtract(amount);
    this.transactions.push(
      new Transaction(TransactionType.WITHDRAWAL, amount)
    );
  }

  close(): void {
    if (!this.balance.isZero()) {
      throw new Error('Cannot close account with remaining balance');
    }

    this.status = AccountStatus.CLOSED;
  }

  getAccountNumber(): AccountNumber {
    return this.accountNumber;
  }

  equals(other: BankAccount): boolean {
    return this.accountNumber.equals(other.accountNumber);
  }
}
```

## Entity vs Value Object

### Comparación

| Aspecto | Entity | Value Object |
|---------|--------|--------------|
| Identidad | ✅ Tiene ID único | ❌ No tiene identidad |
| Mutabilidad | ✅ Mutable | ❌ Inmutable |
| Igualdad | Por identidad (ID) | Por atributos |
| Ejemplo | User, Order, Account | Email, Money, Address |

### Ejemplo Comparativo

```typescript
// ENTITY: Persona
class Person {
  private readonly id: PersonId;
  private name: string;
  private address: Address;  // Value Object

  constructor(id: PersonId, name: string, address: Address) {
    this.id = id;
    this.name = name;
    this.address = address;
  }

  // La persona puede mudarse (cambiar address)
  moveTo(newAddress: Address): void {
    this.address = newAddress;
    // Sigue siendo la MISMA persona
  }

  equals(other: Person): boolean {
    return this.id.equals(other.id);  // Por identidad
  }
}

// VALUE OBJECT: Address
class Address {
  private readonly street: string;
  private readonly city: string;
  private readonly zipCode: string;

  constructor(street: string, city: string, zipCode: string) {
    this.street = street;
    this.city = city;
    this.zipCode = zipCode;
  }

  // Inmutable - no hay setters

  equals(other: Address): boolean {
    // Por atributos, no por identidad
    return this.street === other.street &&
           this.city === other.city &&
           this.zipCode === other.zipCode;
  }
}
```

## Patrones Comunes

### 1. Proteger la Identidad

```typescript
class Product {
  private readonly id: ProductId;

  // ID es readonly y solo se establece en el constructor
  constructor(id: ProductId, name: string, price: Money) {
    this.id = id;
    // ... otros atributos
  }

  // NO expongas setters para el ID
  // ❌ setId(id: ProductId) { ... }  // ¡MAL!

  // Solo getter
  getId(): ProductId {
    return this.id;
  }
}
```

### 2. Validar Invariantes

```typescript
class Customer {
  private readonly id: CustomerId;
  private email: Email;
  private creditLimit: Money;

  changeCreditLimit(newLimit: Money): void {
    // Invariante de negocio
    if (newLimit.isNegative()) {
      throw new Error('Credit limit cannot be negative');
    }

    // Otra regla de negocio
    if (newLimit.isGreaterThan(Money.of(100000, 'USD'))) {
      throw new Error('Credit limit exceeds maximum allowed');
    }

    this.creditLimit = newLimit;
  }
}
```

## Ejercicio Práctico

**Decide si los siguientes conceptos deben ser Entities o Value Objects:**

1. ✅ **Entity**: Estudiante en un sistema universitario
   - Tiene número de matrícula único
   - Sus calificaciones cambian en el tiempo
   - Necesitas rastrear su historial

2. ❌ **Value Object**: Calificación (nota)
   - Solo importa el valor (A, B, C, 10/10, etc.)
   - No tiene identidad propia
   - Es inmutable

3. ✅ **Entity**: Vehículo en un sistema de alquiler
   - Tiene placa/VIN único
   - Rastrear kilometraje, mantenimientos
   - Importa cuál vehículo específico

4. ❌ **Value Object**: Distancia recorrida
   - Solo importa el valor (100 km)
   - No tiene identidad
   - Inmutable

## Puntos Clave

1. **Identidad es lo primero**: Si necesitas distinguir un objeto de otro con los mismos atributos, es una Entity
2. **Protege la identidad**: El ID debe ser inmutable
3. **Encapsula cambios**: Los métodos deben mantener invariantes del negocio
4. **Ciclo de vida**: Las entities tienen un ciclo de vida con estados
5. **Igualdad**: Dos entities son iguales si tienen el mismo ID, sin importar sus atributos

## Referencias

- DDD Book: Capítulo 5 - "A Model Expressed in Software"
- Ver también: `03-value-objects/` para el complemento de las Entities
