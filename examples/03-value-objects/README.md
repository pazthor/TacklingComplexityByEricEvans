# Value Objects (Objetos de Valor)

## Concepto

Un **Value Object** es un objeto que describe características del dominio pero **no tiene identidad**. Está definido únicamente por sus atributos y es **inmutable**.

## Características Clave

1. **Sin Identidad**: No tiene un ID único
2. **Inmutable**: Una vez creado, no puede cambiar
3. **Igualdad por Valores**: Dos value objects son iguales si todos sus atributos son iguales
4. **Intercambiable**: Puedes reemplazar un value object por otro con los mismos valores
5. **Sin Efectos Secundarios**: Operaciones retornan nuevos value objects

## ¿Cuándo usar Value Objects?

✅ **Usa Value Object si:**
- Solo te importan los atributos, no "cuál" instancia es
- El objeto describe o mide algo
- El objeto puede ser compartido libremente
- No necesitas rastrear cambios en el tiempo

❌ **No uses Value Object si:**
- Necesitas una identidad única
- Debes rastrear el objeto a través del tiempo
- (En ese caso, usa una Entity)

## Ejemplo 1: Money (Dinero)

```typescript
class Money {
  private readonly amount: number;
  private readonly currency: string;

  constructor(amount: number, currency: string) {
    // Validación en el constructor
    if (amount < 0) {
      throw new Error('Amount cannot be negative');
    }
    if (!currency || currency.length !== 3) {
      throw new Error('Currency must be a 3-letter code');
    }

    this.amount = amount;
    this.currency = currency;
  }

  // Sin setters - inmutable

  getAmount(): number {
    return this.amount;
  }

  getCurrency(): string {
    return this.currency;
  }

  // Operaciones retornan NUEVOS value objects
  add(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error('Cannot add money with different currencies');
    }

    return new Money(this.amount + other.amount, this.currency);
  }

  subtract(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error('Cannot subtract money with different currencies');
    }

    return new Money(this.amount - other.amount, this.currency);
  }

  multiply(multiplier: number): Money {
    return new Money(this.amount * multiplier, this.currency);
  }

  // Métodos de consulta
  isGreaterThan(other: Money): boolean {
    this.assertSameCurrency(other);
    return this.amount > other.amount;
  }

  isLessThan(other: Money): boolean {
    this.assertSameCurrency(other);
    return this.amount < other.amount;
  }

  isZero(): boolean {
    return this.amount === 0;
  }

  // Igualdad por VALORES
  equals(other: Money): boolean {
    return this.amount === other.amount &&
           this.currency === other.currency;
  }

  private assertSameCurrency(other: Money): void {
    if (this.currency !== other.currency) {
      throw new Error('Cannot compare money with different currencies');
    }
  }

  // Factory methods útiles
  static zero(currency: string = 'USD'): Money {
    return new Money(0, currency);
  }

  static of(amount: number, currency: string): Money {
    return new Money(amount, currency);
  }
}
```

### Uso de Money

```typescript
// Value objects son intercambiables
const price1 = new Money(100, 'USD');
const price2 = new Money(100, 'USD');

console.log(price1.equals(price2));  // true - mismos valores

// Inmutabilidad: las operaciones retornan NUEVOS objetos
const total = price1.add(price2);
console.log(total);  // Money { amount: 200, currency: 'USD' }
console.log(price1);  // Money { amount: 100, currency: 'USD' } - ¡no cambió!

// No puedes modificar un value object
// price1.amount = 200;  // ¡Error! readonly
```

## Ejemplo 2: Email

```typescript
class Email {
  private readonly value: string;

  constructor(value: string) {
    if (!this.isValid(value)) {
      throw new Error(`Invalid email: ${value}`);
    }

    this.value = value.toLowerCase().trim();
  }

  getValue(): string {
    return this.value;
  }

  // Validación de negocio encapsulada
  private isValid(email: string): boolean {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
  }

  getDomain(): string {
    return this.value.split('@')[1];
  }

  equals(other: Email): boolean {
    return this.value === other.value;
  }

  toString(): string {
    return this.value;
  }
}
```

### Beneficios de Email como Value Object

```typescript
// ❌ Sin Value Object - validación dispersa
class UserBad {
  private email: string;

  setEmail(email: string) {
    // Validación repetida en múltiples lugares
    if (!email.includes('@')) {
      throw new Error('Invalid email');
    }
    this.email = email;
  }
}

// ✅ Con Value Object - validación centralizada
class UserGood {
  private email: Email;

  constructor(email: Email) {
    // Email ya está validado por su constructor
    this.email = email;
  }

  changeEmail(newEmail: Email) {
    this.email = newEmail;  // Siempre válido
  }
}

// Uso
const user = new UserGood(new Email('[email protected]'));
// new Email('invalid');  // ¡Error! No se puede crear un email inválido
```

## Ejemplo 3: Address (Dirección)

```typescript
class Address {
  private readonly street: string;
  private readonly city: string;
  private readonly state: string;
  private readonly zipCode: string;
  private readonly country: string;

  constructor(
    street: string,
    city: string,
    state: string,
    zipCode: string,
    country: string
  ) {
    if (!street || !city || !zipCode) {
      throw new Error('Address must have street, city, and zip code');
    }

    this.street = street;
    this.city = city;
    this.state = state;
    this.zipCode = zipCode;
    this.country = country;
  }

  // Solo getters, sin setters
  getStreet(): string {
    return this.street;
  }

  getCity(): string {
    return this.city;
  }

  getState(): string {
    return this.state;
  }

  getZipCode(): string {
    return this.zipCode;
  }

  getCountry(): string {
    return this.country;
  }

  // Método de negocio
  isSameCity(other: Address): boolean {
    return this.city === other.city &&
           this.country === other.country;
  }

  // Para cambiar una dirección, creas una NUEVA
  withStreet(newStreet: string): Address {
    return new Address(
      newStreet,
      this.city,
      this.state,
      this.zipCode,
      this.country
    );
  }

  equals(other: Address): boolean {
    return this.street === other.street &&
           this.city === other.city &&
           this.state === other.state &&
           this.zipCode === other.zipCode &&
           this.country === other.country;
  }

  toString(): string {
    return `${this.street}, ${this.city}, ${this.state} ${this.zipCode}, ${this.country}`;
  }
}
```

### Inmutabilidad en Acción

```typescript
const address1 = new Address(
  '123 Main St',
  'New York',
  'NY',
  '10001',
  'USA'
);

// Para "cambiar" una dirección, creas una nueva
const address2 = address1.withStreet('456 Park Ave');

console.log(address1.getStreet());  // '123 Main St' - no cambió
console.log(address2.getStreet());  // '456 Park Ave' - nuevo objeto
```

## Ejemplo 4: DateRange (Rango de Fechas)

```typescript
class DateRange {
  private readonly start: Date;
  private readonly end: Date;

  constructor(start: Date, end: Date) {
    if (start > end) {
      throw new Error('Start date must be before end date');
    }

    // Defensively copy dates (son mutables en JS/TS)
    this.start = new Date(start);
    this.end = new Date(end);
  }

  getStart(): Date {
    return new Date(this.start);  // Return a copy
  }

  getEnd(): Date {
    return new Date(this.end);
  }

  getDurationInDays(): number {
    const diffMs = this.end.getTime() - this.start.getTime();
    return Math.floor(diffMs / (1000 * 60 * 60 * 24));
  }

  contains(date: Date): boolean {
    return date >= this.start && date <= this.end;
  }

  overlaps(other: DateRange): boolean {
    return this.start <= other.end && this.end >= other.start;
  }

  equals(other: DateRange): boolean {
    return this.start.getTime() === other.start.getTime() &&
           this.end.getTime() === other.end.getTime();
  }
}
```

### Uso de DateRange

```typescript
const vacation = new DateRange(
  new Date('2024-07-01'),
  new Date('2024-07-15')
);

console.log(vacation.getDurationInDays());  // 14

const christmas = new DateRange(
  new Date('2024-12-24'),
  new Date('2024-12-26')
);

console.log(vacation.overlaps(christmas));  // false
```

## Ejemplo 5: Coordinate (Coordenada Geográfica)

```typescript
class Coordinate {
  private readonly latitude: number;
  private readonly longitude: number;

  constructor(latitude: number, longitude: number) {
    if (latitude < -90 || latitude > 90) {
      throw new Error('Latitude must be between -90 and 90');
    }
    if (longitude < -180 || longitude > 180) {
      throw new Error('Longitude must be between -180 and 180');
    }

    this.latitude = latitude;
    this.longitude = longitude;
  }

  getLatitude(): number {
    return this.latitude;
  }

  getLongitude(): number {
    return this.longitude;
  }

  // Cálculo de distancia (fórmula de Haversine simplificada)
  distanceTo(other: Coordinate): number {
    const R = 6371; // Radio de la Tierra en km
    const dLat = this.toRadians(other.latitude - this.latitude);
    const dLon = this.toRadians(other.longitude - this.longitude);

    const a = Math.sin(dLat / 2) * Math.sin(dLat / 2) +
              Math.cos(this.toRadians(this.latitude)) *
              Math.cos(this.toRadians(other.latitude)) *
              Math.sin(dLon / 2) * Math.sin(dLon / 2);

    const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
    return R * c;
  }

  private toRadians(degrees: number): number {
    return degrees * (Math.PI / 180);
  }

  equals(other: Coordinate): boolean {
    return this.latitude === other.latitude &&
           this.longitude === other.longitude;
  }
}
```

## Patrones Comunes

### 1. Validación en el Constructor

```typescript
class PhoneNumber {
  private readonly value: string;

  constructor(value: string) {
    // Toda la validación en UN lugar
    const cleaned = value.replace(/\D/g, '');

    if (cleaned.length !== 10) {
      throw new Error('Phone number must have 10 digits');
    }

    this.value = cleaned;
  }

  format(): string {
    return `(${this.value.slice(0, 3)}) ${this.value.slice(3, 6)}-${this.value.slice(6)}`;
  }
}
```

### 2. Factory Methods

```typescript
class Temperature {
  private readonly celsius: number;

  private constructor(celsius: number) {
    this.celsius = celsius;
  }

  static fromCelsius(value: number): Temperature {
    return new Temperature(value);
  }

  static fromFahrenheit(value: number): Temperature {
    return new Temperature((value - 32) * 5 / 9);
  }

  static fromKelvin(value: number): Temperature {
    return new Temperature(value - 273.15);
  }

  toCelsius(): number {
    return this.celsius;
  }

  toFahrenheit(): number {
    return (this.celsius * 9 / 5) + 32;
  }
}
```

### 3. Side-Effect-Free Functions

```typescript
class Percentage {
  private readonly value: number;

  constructor(value: number) {
    if (value < 0 || value > 100) {
      throw new Error('Percentage must be between 0 and 100');
    }
    this.value = value;
  }

  // Todas las operaciones retornan NUEVOS value objects
  add(other: Percentage): Percentage {
    return new Percentage(
      Math.min(this.value + other.value, 100)
    );
  }

  applyTo(amount: Money): Money {
    return amount.multiply(this.value / 100);
  }
}
```

## Beneficios de Value Objects

### 1. Type Safety

```typescript
// ❌ Primitivo - fácil confundir
function transferMoney(
  from: string,
  to: string,
  amount: number,
  currency: string
) {
  // Fácil pasar parámetros en orden incorrecto
}

// Llamada incorrecta - compila pero está mal
transferMoney('USD', '123', 'Acc-001', 100);  // ¡Orden incorrecto!

// ✅ Value Objects - type safe
function transferMoneyBetter(
  from: AccountId,
  to: AccountId,
  amount: Money
) {
  // No puedes pasar los parámetros en orden incorrecto
}

// No compila si está mal
// transferMoneyBetter(money, accountId, accountId);  // ¡Error de compilación!
```

### 2. Validación Centralizada

```typescript
// Validación solo en un lugar
class Email {
  constructor(value: string) {
    if (!this.isValid(value)) {
      throw new Error('Invalid email');
    }
    this.value = value;
  }

  // ...
}

// Ahora email SIEMPRE es válido
function sendEmail(to: Email, subject: string, body: string) {
  // No necesitas validar aquí - Email ya es válido
}
```

### 3. Expresividad

```typescript
// ❌ Primitivos - poco expresivo
class Order {
  private totalAmount: number;
  private totalCurrency: string;
  private shipStreet: string;
  private shipCity: string;
  // ... muchos campos primitivos
}

// ✅ Value Objects - muy expresivo
class Order {
  private total: Money;
  private shippingAddress: Address;
  // Intención clara
}
```

## Ejercicio Práctico

Crea value objects para:

1. **ISBN** (número de libro internacional)
2. **CreditCardNumber**
3. **FullName** (nombre completo con validaciones)
4. **ProductCode**

### Ejemplo de solución para ISBN

```typescript
class ISBN {
  private readonly value: string;

  constructor(value: string) {
    const cleaned = value.replace(/[-\s]/g, '');

    if (!this.isValid(cleaned)) {
      throw new Error('Invalid ISBN');
    }

    this.value = cleaned;
  }

  private isValid(isbn: string): boolean {
    if (isbn.length === 10) {
      return this.validateISBN10(isbn);
    } else if (isbn.length === 13) {
      return this.validateISBN13(isbn);
    }
    return false;
  }

  private validateISBN10(isbn: string): boolean {
    // Implementar algoritmo de validación ISBN-10
    // ...
    return true; // Simplificado
  }

  private validateISBN13(isbn: string): boolean {
    // Implementar algoritmo de validación ISBN-13
    // ...
    return true; // Simplificado
  }

  format(): string {
    if (this.value.length === 10) {
      return `${this.value.slice(0, 1)}-${this.value.slice(1, 5)}-${this.value.slice(5, 9)}-${this.value.slice(9)}`;
    } else {
      return `${this.value.slice(0, 3)}-${this.value.slice(3, 4)}-${this.value.slice(4, 9)}-${this.value.slice(9, 12)}-${this.value.slice(12)}`;
    }
  }

  equals(other: ISBN): boolean {
    return this.value === other.value;
  }
}
```

## Puntos Clave

1. **Inmutabilidad**: Value objects no cambian después de crearse
2. **Igualdad por valores**: Dos value objects con los mismos atributos son intercambiables
3. **Sin identidad**: No tienen ID, están definidos solo por sus atributos
4. **Validación en constructor**: Garantiza que el objeto siempre es válido
5. **Side-effect free**: Operaciones retornan nuevos value objects
6. **Expresividad**: Hacen el código más legible y type-safe

## Referencias

- DDD Book: Capítulo 5 - "A Model Expressed in Software"
- Ver también: `02-entities/` para comparación con Entities
