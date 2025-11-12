# Anticorruption Layer (Capa Anticorrupción)

## Concepto

Una **Anticorruption Layer (ACL)** es una capa de traducción que protege tu modelo de dominio de influencias externas no deseadas, típicamente de sistemas legacy o APIs de terceros.

## Propósito

1. **Aislar** tu dominio de modelos externos
2. **Traducir** entre tu modelo y modelos externos
3. **Proteger** tu lenguaje ubicuo
4. **Evitar** que cambios externos afecten tu dominio

## Componentes de la ACL

1. **Facade**: Interfaz simplificada al sistema externo
2. **Adapter**: Traduce entre interfaces
3. **Translator**: Convierte objetos de dominio ↔ objetos externos

## Ejemplo 1: Integrando un Sistema Legacy de Clientes

### Sistema Legacy (No podemos cambiar)

```typescript
// ============================================
// SISTEMA LEGACY - Fuera de nuestro control
// ============================================

// API legacy con nombres confusos y modelo pobre
interface LegacyCustomerAPI {
  // Métodos con nombres no intuitivos
  getCustById(id: number): LegacyCustomerDTO;
  getAllCusts(): LegacyCustomerDTO[];
  saveCust(cust: LegacyCustomerDTO): number;
  updateCustInfo(id: number, data: any): boolean;
}

// DTO legacy con estructura problemática
interface LegacyCustomerDTO {
  cust_id: number;                  // Naming pobre
  fname: string;
  lname: string;
  email_addr: string;
  ph_num: string;
  addr_line1: string;               // Estructura plana
  addr_line2: string;
  city: string;
  state: string;
  zip: string;
  country: string;
  cust_type: string;                // String en vez de enum
  created_dt: string;               // Fecha como string
  is_active: number;                // Boolean como number (0/1)
}

// Implementación del sistema legacy
class LegacyCustomerSystem implements LegacyCustomerAPI {
  getCustById(id: number): LegacyCustomerDTO {
    // Llamada a sistema legacy
    return {
      cust_id: id,
      fname: 'John',
      lname: 'Doe',
      email_addr: '[email protected]',
      ph_num: '555-1234',
      addr_line1: '123 Main St',
      addr_line2: '',
      city: 'New York',
      state: 'NY',
      zip: '10001',
      country: 'USA',
      cust_type: 'PREMIUM',
      created_dt: '2024-01-15',
      is_active: 1
    };
  }

  // ... otros métodos
}
```

### Nuestro Modelo de Dominio (Limpio)

```typescript
// ============================================
// NUESTRO MODELO DE DOMINIO - Limpio y expresivo
// ============================================
class Customer {
  private readonly id: CustomerId;
  private name: FullName;
  private email: Email;
  private phone: PhoneNumber;
  private address: Address;
  private type: CustomerType;
  private readonly createdAt: Date;
  private active: boolean;

  constructor(
    id: CustomerId,
    name: FullName,
    email: Email,
    phone: PhoneNumber,
    address: Address,
    type: CustomerType,
    createdAt: Date,
    active: boolean
  ) {
    this.id = id;
    this.name = name;
    this.email = email;
    this.phone = phone;
    this.address = address;
    this.type = type;
    this.createdAt = createdAt;
    this.active = active;
  }

  // Comportamiento rico del dominio
  deactivate(): void {
    if (!this.active) {
      throw new Error('Customer is already inactive');
    }
    this.active = false;
  }

  updateContactInfo(email: Email, phone: PhoneNumber): void {
    this.email = email;
    this.phone = phone;
  }

  isPremium(): boolean {
    return this.type === CustomerType.PREMIUM;
  }

  // Getters...
}

// Value Objects bien definidos
class FullName {
  constructor(
    readonly firstName: string,
    readonly lastName: string
  ) {
    if (!firstName || !lastName) {
      throw new Error('First and last name are required');
    }
  }

  getFullName(): string {
    return `${this.firstName} ${this.lastName}`;
  }
}

enum CustomerType {
  REGULAR = 'REGULAR',
  PREMIUM = 'PREMIUM',
  VIP = 'VIP'
}
```

### Anticorruption Layer

```typescript
// ============================================
// ANTICORRUPTION LAYER
// ============================================

// 1. FACADE - Interface que queremos en nuestro dominio
interface CustomerRepository {
  findById(id: CustomerId): Promise<Customer | null>;
  findAll(): Promise<Customer[]>;
  save(customer: Customer): Promise<void>;
}

// 2. ADAPTER - Implementa nuestra interface usando el sistema legacy
class LegacyCustomerAdapter implements CustomerRepository {
  constructor(
    private readonly legacySystem: LegacyCustomerAPI,
    private readonly translator: CustomerTranslator
  ) {}

  async findById(id: CustomerId): Promise<Customer | null> {
    try {
      // Llamar al sistema legacy
      const legacyDTO = this.legacySystem.getCustById(
        parseInt(id.getValue())
      );

      // Traducir al modelo de dominio
      return this.translator.toDomain(legacyDTO);
    } catch (error) {
      // Manejar errores del sistema legacy
      console.error('Error fetching customer from legacy system:', error);
      return null;
    }
  }

  async findAll(): Promise<Customer[]> {
    const legacyDTOs = this.legacySystem.getAllCusts();

    return legacyDTOs.map(dto =>
      this.translator.toDomain(dto)
    );
  }

  async save(customer: Customer): Promise<void> {
    // Traducir de dominio a DTO legacy
    const legacyDTO = this.translator.toLegacy(customer);

    // Verificar si es update o insert
    if (this.exists(customer.getId())) {
      this.legacySystem.updateCustInfo(
        parseInt(customer.getId().getValue()),
        legacyDTO
      );
    } else {
      this.legacySystem.saveCust(legacyDTO);
    }
  }

  private exists(id: CustomerId): boolean {
    try {
      this.legacySystem.getCustById(parseInt(id.getValue()));
      return true;
    } catch {
      return false;
    }
  }
}

// 3. TRANSLATOR - Convierte entre modelos
class CustomerTranslator {
  // Legacy DTO → Domain Model
  toDomain(dto: LegacyCustomerDTO): Customer {
    return new Customer(
      new CustomerId(dto.cust_id.toString()),

      // Combinar fname y lname en FullName
      new FullName(dto.fname, dto.lname),

      // Validar email
      new Email(dto.email_addr),

      // Formatear teléfono
      new PhoneNumber(dto.ph_num),

      // Crear Address desde campos planos
      new Address(
        dto.addr_line1,
        dto.city,
        dto.state,
        dto.zip,
        dto.country
      ),

      // Convertir string a enum
      this.translateCustomerType(dto.cust_type),

      // Parsear fecha
      new Date(dto.created_dt),

      // Convertir 0/1 a boolean
      dto.is_active === 1
    );
  }

  // Domain Model → Legacy DTO
  toLegacy(customer: Customer): LegacyCustomerDTO {
    const name = customer.getName();
    const address = customer.getAddress();

    return {
      cust_id: parseInt(customer.getId().getValue()),
      fname: name.firstName,
      lname: name.lastName,
      email_addr: customer.getEmail().getValue(),
      ph_num: customer.getPhone().getValue(),
      addr_line1: address.getStreet(),
      addr_line2: '',
      city: address.getCity(),
      state: address.getState(),
      zip: address.getZipCode(),
      country: address.getCountry(),
      cust_type: customer.getType().toString(),
      created_dt: customer.getCreatedAt().toISOString(),
      is_active: customer.isActive() ? 1 : 0
    };
  }

  private translateCustomerType(legacyType: string): CustomerType {
    const mapping: Record<string, CustomerType> = {
      'PREMIUM': CustomerType.PREMIUM,
      'VIP': CustomerType.VIP,
      'REGULAR': CustomerType.REGULAR,
      'STANDARD': CustomerType.REGULAR  // Mapeo de sinónimos
    };

    return mapping[legacyType] || CustomerType.REGULAR;
  }
}
```

### Uso en la Aplicación

```typescript
// ============================================
// USO - El dominio no conoce el sistema legacy
// ============================================
class CustomerService {
  constructor(
    private readonly customerRepository: CustomerRepository
    // No sabe que detrás hay un sistema legacy
  ) {}

  async getCustomer(customerId: CustomerId): Promise<Customer | null> {
    // Código limpio, sin mencionar legacy
    return this.customerRepository.findById(customerId);
  }

  async upgradeToPremium(customerId: CustomerId): Promise<void> {
    const customer = await this.customerRepository.findById(customerId);

    if (!customer) {
      throw new Error('Customer not found');
    }

    // Lógica de dominio limpia
    customer.upgradeToPremium();

    // Guardar - la ACL se encarga de traducir
    await this.customerRepository.save(customer);
  }
}

// Configuración (Dependency Injection)
const legacySystem = new LegacyCustomerSystem();
const translator = new CustomerTranslator();
const customerRepository = new LegacyCustomerAdapter(legacySystem, translator);
const customerService = new CustomerService(customerRepository);

// Uso
const customer = await customerService.getCustomer(new CustomerId('123'));
```

## Ejemplo 2: Integrando API de Terceros (Stripe)

### API de Stripe (Simplificado)

```typescript
// ============================================
// API EXTERNA - Stripe
// ============================================
interface StripeAPI {
  charges: {
    create(params: {
      amount: number;           // En centavos
      currency: string;
      source: string;
      description: string;
    }): Promise<StripeCharge>;
  };

  customers: {
    create(params: {
      email: string;
      source: string;
    }): Promise<StripeCustomer>;
  };
}

interface StripeCharge {
  id: string;
  amount: number;
  currency: string;
  status: string;
  created: number;  // Unix timestamp
}

interface StripeCustomer {
  id: string;
  email: string;
  created: number;
}
```

### Nuestro Modelo de Dominio

```typescript
// ============================================
// NUESTRO MODELO DE DOMINIO
// ============================================
class Payment {
  private readonly id: PaymentId;
  private amount: Money;
  private status: PaymentStatus;
  private readonly createdAt: Date;

  constructor(
    id: PaymentId,
    amount: Money,
    status: PaymentStatus,
    createdAt: Date
  ) {
    this.id = id;
    this.amount = amount;
    this.status = status;
    this.createdAt = createdAt;
  }

  isSuccessful(): boolean {
    return this.status === PaymentStatus.SUCCEEDED;
  }

  isFailed(): boolean {
    return this.status === PaymentStatus.FAILED;
  }
}

enum PaymentStatus {
  PENDING = 'PENDING',
  SUCCEEDED = 'SUCCEEDED',
  FAILED = 'FAILED'
}

// Interface que queremos en nuestro dominio
interface PaymentGateway {
  processPayment(
    customerId: CustomerId,
    amount: Money,
    paymentMethod: PaymentMethod
  ): Promise<Payment>;
}
```

### Anticorruption Layer para Stripe

```typescript
// ============================================
// ANTICORRUPTION LAYER - Stripe
// ============================================
class StripePaymentGatewayAdapter implements PaymentGateway {
  constructor(
    private readonly stripe: StripeAPI,
    private readonly translator: StripeTranslator
  ) {}

  async processPayment(
    customerId: CustomerId,
    amount: Money,
    paymentMethod: PaymentMethod
  ): Promise<Payment> {
    try {
      // Traducir nuestro Money a formato Stripe (centavos)
      const amountInCents = this.translator.moneyToCents(amount);

      // Llamar a Stripe
      const stripeCharge = await this.stripe.charges.create({
        amount: amountInCents,
        currency: amount.getCurrency().toLowerCase(),
        source: paymentMethod.getToken(),
        description: `Payment for customer ${customerId.getValue()}`
      });

      // Traducir respuesta de Stripe a nuestro dominio
      return this.translator.chargeToDomain(stripeCharge);
    } catch (error) {
      // Envolver errores de Stripe en nuestras excepciones
      throw new PaymentProcessingError(
        `Failed to process payment: ${error.message}`
      );
    }
  }
}

class StripeTranslator {
  moneyToCents(money: Money): number {
    return Math.round(money.getAmount() * 100);
  }

  chargeToDomain(charge: StripeCharge): Payment {
    return new Payment(
      new PaymentId(charge.id),
      Money.of(charge.amount / 100, charge.currency.toUpperCase()),
      this.translateStatus(charge.status),
      new Date(charge.created * 1000)  // Unix timestamp a Date
    );
  }

  private translateStatus(stripeStatus: string): PaymentStatus {
    const mapping: Record<string, PaymentStatus> = {
      'succeeded': PaymentStatus.SUCCEEDED,
      'pending': PaymentStatus.PENDING,
      'failed': PaymentStatus.FAILED
    };

    return mapping[stripeStatus] || PaymentStatus.FAILED;
  }
}
```

### Cambiar de Proveedor es Fácil

```typescript
// ============================================
// NUEVA IMPLEMENTACIÓN - PayPal
// ============================================
class PayPalPaymentGatewayAdapter implements PaymentGateway {
  constructor(
    private readonly paypal: PayPalAPI,
    private readonly translator: PayPalTranslator
  ) {}

  async processPayment(
    customerId: CustomerId,
    amount: Money,
    paymentMethod: PaymentMethod
  ): Promise<Payment> {
    // Implementación diferente, misma interface
    // ...
  }
}

// El dominio no cambia, solo la configuración
const paymentGateway = new PayPalPaymentGatewayAdapter(paypal, translator);
const orderService = new OrderService(paymentGateway);
```

## Ejemplo 3: Sistema Legacy con Lógica Problemática

### Sistema Legacy con Lógica Embebida

```typescript
// ============================================
// SISTEMA LEGACY - Con lógica de negocio problemática
// ============================================
class LegacyPricingSystem {
  calculatePrice(productCode: string, quantity: number, customerType: string): number {
    let basePrice = this.getBasePrice(productCode);

    // Lógica de descuento embebida en el sistema legacy
    if (customerType === 'GOLD') {
      basePrice = basePrice * 0.8;  // 20% descuento
    } else if (customerType === 'SILVER') {
      basePrice = basePrice * 0.9;  // 10% descuento
    }

    // Descuento por volumen
    if (quantity > 100) {
      basePrice = basePrice * 0.95;  // 5% descuento adicional
    }

    return basePrice * quantity;
  }

  private getBasePrice(productCode: string): number {
    // Lookup de precio base
    return 100;
  }
}
```

### Anticorruption Layer que Re-implementa la Lógica

```typescript
// ============================================
// ACL - Re-implementa lógica en nuestro dominio
// ============================================

// Nuestro modelo rico
class PricingService {
  calculatePrice(
    product: Product,
    quantity: Quantity,
    customer: Customer
  ): Money {
    let price = product.getBasePrice();

    // Aplicar descuentos según nuestras reglas
    const discounts = [
      new CustomerTierDiscount(customer.getTier()),
      new VolumeDiscount(quantity)
    ];

    for (const discount of discounts) {
      price = discount.apply(price);
    }

    return price.multiply(quantity.getValue());
  }
}

// Adapter que usa el legacy solo para datos base
class LegacyPricingAdapter {
  constructor(
    private readonly legacySystem: LegacyPricingSystem,
    private readonly pricingService: PricingService
  ) {}

  getBasePrice(productCode: string): Money {
    // Usar legacy solo para el precio base
    const basePrice = this.legacySystem.getBasePrice(productCode);

    return Money.of(basePrice, 'USD');
  }

  // NO usar calculatePrice del legacy
  // En su lugar, usar nuestro PricingService
}
```

## Patrones de la ACL

### 1. Facade Pattern

```typescript
// Interface simplificada
interface ShippingService {
  calculateShippingCost(
    from: Address,
    to: Address,
    weight: Weight
  ): Promise<Money>;

  createShipment(
    from: Address,
    to: Address,
    packages: Package[]
  ): Promise<Shipment>;
}

// Facade que oculta complejidad de API externa
class FedExShippingFacade implements ShippingService {
  constructor(private readonly fedex: ComplexFedExAPI) {}

  async calculateShippingCost(
    from: Address,
    to: Address,
    weight: Weight
  ): Promise<Money> {
    // Simplificar llamadas complejas a FedEx
    const rate = await this.fedex.rateService.getRates({
      origin: this.toFedExAddress(from),
      destination: this.toFedExAddress(to),
      weight: { value: weight.inPounds(), units: 'LB' },
      serviceType: 'FEDEX_GROUND'
    });

    return Money.of(rate.totalNetCharge, rate.currency);
  }

  private toFedExAddress(address: Address): any {
    // Traducción de formato
    // ...
  }
}
```

### 2. Adapter Pattern

```typescript
// Nuestra interface
interface EmailService {
  send(email: Email, subject: string, body: string): Promise<void>;
}

// Adapter para SendGrid
class SendGridAdapter implements EmailService {
  async send(email: Email, subject: string, body: string): Promise<void> {
    await this.sendGrid.send({
      to: email.getValue(),
      from: '[email protected]',
      subject: subject,
      html: body
    });
  }
}

// Adapter para AWS SES
class SESAdapter implements EmailService {
  async send(email: Email, subject: string, body: string): Promise<void> {
    await this.ses.sendEmail({
      Destination: { ToAddresses: [email.getValue()] },
      Message: {
        Subject: { Data: subject },
        Body: { Html: { Data: body } }
      },
      Source: '[email protected]'
    });
  }
}
```

## Beneficios de la ACL

1. **Protege tu dominio** de cambios externos
2. **Permite evolución independiente** de tu modelo
3. **Facilita cambiar proveedores** (Stripe → PayPal)
4. **Centraliza traducciones** en un solo lugar
5. **Testing más fácil** con mocks de la ACL

## Puntos Clave

1. **Nunca dejes que modelos externos "infecten" tu dominio**
2. **Usa Facade, Adapter y Translator** para aislar
3. **Re-implementa lógica** si el legacy tiene lógica de negocio
4. **Tu dominio no debe conocer** sistemas externos
5. **Facilita migración** de sistemas legacy

## Referencias

- DDD Book: Capítulo 14 - "Anticorruption Layer"
- Ver también: `09-context-mapping/` para otros patrones de integración
