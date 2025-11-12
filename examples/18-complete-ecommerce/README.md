# Complete E-Commerce Example

Este es un ejemplo completo que integra todos los conceptos de DDD en un sistema de e-commerce realista.

## Bounded Contexts Identificados

1. **Catalog** - Gestión de productos y categorías
2. **Shopping** - Carrito de compras
3. **Orders** - Procesamiento de pedidos
4. **Payment** - Procesamiento de pagos
5. **Shipping** - Gestión de envíos
6. **Inventory** - Control de stock
7. **Customer** - Gestión de clientes

## Estructura del Proyecto

```
ecommerce/
├── shared-kernel/
│   ├── Money.ts
│   ├── Email.ts
│   ├── Address.ts
│   └── DomainEvent.ts
│
├── contexts/
│   ├── catalog/
│   ├── shopping/
│   ├── orders/
│   ├── payment/
│   ├── shipping/
│   ├── inventory/
│   └── customer/
│
└── infrastructure/
    ├── persistence/
    ├── messaging/
    └── api/
```

## Shared Kernel

```typescript
// ============================================
// SHARED KERNEL - Compartido entre contextos
// ============================================

// Value Objects usados en múltiples contextos
class Money {
  constructor(
    private readonly amount: number,
    private readonly currency: string
  ) {
    if (amount < 0) throw new Error('Amount cannot be negative');
    if (!currency) throw new Error('Currency is required');
  }

  add(other: Money): Money {
    this.assertSameCurrency(other);
    return new Money(this.amount + other.amount, this.currency);
  }

  multiply(multiplier: number): Money {
    return new Money(this.amount * multiplier, this.currency);
  }

  isGreaterThan(other: Money): boolean {
    this.assertSameCurrency(other);
    return this.amount > other.amount;
  }

  private assertSameCurrency(other: Money): void {
    if (this.currency !== other.currency) {
      throw new Error('Cannot operate on different currencies');
    }
  }

  getAmount(): number {
    return this.amount;
  }

  getCurrency(): string {
    return this.currency;
  }

  static zero(currency: string = 'USD'): Money {
    return new Money(0, currency);
  }
}

class Email {
  constructor(private readonly value: string) {
    if (!this.isValid(value)) {
      throw new Error(`Invalid email: ${value}`);
    }
  }

  private isValid(email: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  }

  getValue(): string {
    return this.value;
  }

  equals(other: Email): boolean {
    return this.value === other.value;
  }
}

class Address {
  constructor(
    private readonly street: string,
    private readonly city: string,
    private readonly state: string,
    private readonly zipCode: string,
    private readonly country: string
  ) {
    if (!street || !city || !zipCode) {
      throw new Error('Address must have street, city, and zip code');
    }
  }

  getStreet(): string { return this.street; }
  getCity(): string { return this.city; }
  getState(): string { return this.state; }
  getZipCode(): string { return this.zipCode; }
  getCountry(): string { return this.country; }
}
```

## Context 1: Catalog

```typescript
// ============================================
// BOUNDED CONTEXT: Catalog
// ============================================

// ENTITIES
class Product {
  private readonly productId: ProductId;
  private name: string;
  private description: string;
  private price: Money;
  private category: Category;
  private images: ProductImage[];
  private active: boolean;

  constructor(
    productId: ProductId,
    name: string,
    description: string,
    price: Money,
    category: Category
  ) {
    this.productId = productId;
    this.name = name;
    this.description = description;
    this.price = price;
    this.category = category;
    this.images = [];
    this.active = true;
  }

  updatePrice(newPrice: Money): void {
    if (newPrice.getAmount() <= 0) {
      throw new Error('Price must be positive');
    }

    this.price = newPrice;
  }

  addImage(image: ProductImage): void {
    if (this.images.length >= 10) {
      throw new Error('Cannot add more than 10 images');
    }

    this.images.push(image);
  }

  deactivate(): void {
    this.active = false;
  }

  getId(): ProductId { return this.productId; }
  getName(): string { return this.name; }
  getPrice(): Money { return this.price; }
  isActive(): boolean { return this.active; }
}

class ProductId {
  constructor(private readonly value: string) {
    if (!value) throw new Error('ProductId cannot be empty');
  }

  getValue(): string { return this.value; }
  equals(other: ProductId): boolean {
    return this.value === other.value;
  }
}

// VALUE OBJECTS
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
    readonly description: string
  ) {}
}

// REPOSITORY
interface ProductRepository {
  findById(id: ProductId): Promise<Product | null>;
  findByCategory(category: Category): Promise<Product[]>;
  findActive(): Promise<Product[]>;
  save(product: Product): Promise<void>;
}
```

## Context 2: Shopping (Carrito)

```typescript
// ============================================
// BOUNDED CONTEXT: Shopping
// ============================================

// AGGREGATE ROOT
class ShoppingCart {
  private readonly cartId: CartId;
  private readonly customerId: CustomerId;
  private items: CartItem[];
  private readonly createdAt: Date;
  private expiresAt: Date;

  private static readonly MAX_ITEMS = 50;
  private static readonly EXPIRATION_HOURS = 24;

  constructor(cartId: CartId, customerId: CustomerId) {
    this.cartId = cartId;
    this.customerId = customerId;
    this.items = [];
    this.createdAt = new Date();
    this.expiresAt = this.calculateExpiration();
  }

  addItem(productId: ProductId, price: Money, quantity: number): void {
    this.assertNotExpired();

    const existingItem = this.findItem(productId);

    if (existingItem) {
      existingItem.increaseQuantity(quantity);
    } else {
      if (this.items.length >= ShoppingCart.MAX_ITEMS) {
        throw new Error(`Cart cannot exceed ${ShoppingCart.MAX_ITEMS} items`);
      }

      this.items.push(new CartItem(productId, price, quantity));
    }
  }

  removeItem(productId: ProductId): void {
    this.assertNotExpired();

    const index = this.items.findIndex(item =>
      item.getProductId().equals(productId)
    );

    if (index === -1) {
      throw new Error('Item not found in cart');
    }

    this.items.splice(index, 1);
  }

  updateQuantity(productId: ProductId, newQuantity: number): void {
    this.assertNotExpired();

    const item = this.findItem(productId);
    if (!item) {
      throw new Error('Item not found in cart');
    }

    item.updateQuantity(newQuantity);
  }

  getTotal(): Money {
    return this.items.reduce(
      (total, item) => total.add(item.getSubtotal()),
      Money.zero()
    );
  }

  clear(): void {
    this.items = [];
  }

  isExpired(): boolean {
    return new Date() > this.expiresAt;
  }

  private assertNotExpired(): void {
    if (this.isExpired()) {
      throw new Error('Cart has expired');
    }
  }

  private findItem(productId: ProductId): CartItem | undefined {
    return this.items.find(item => item.getProductId().equals(productId));
  }

  private calculateExpiration(): Date {
    const expiration = new Date();
    expiration.setHours(expiration.getHours() + ShoppingCart.EXPIRATION_HOURS);
    return expiration;
  }

  getId(): CartId { return this.cartId; }
  getCustomerId(): CustomerId { return this.customerId; }
  getItems(): readonly CartItem[] { return [...this.items]; }
}

// ENTITY dentro del aggregate
class CartItem {
  constructor(
    private readonly productId: ProductId,
    private readonly price: Money,
    private quantity: number
  ) {
    if (quantity <= 0) {
      throw new Error('Quantity must be positive');
    }
  }

  increaseQuantity(amount: number): void {
    this.updateQuantity(this.quantity + amount);
  }

  updateQuantity(newQuantity: number): void {
    if (newQuantity <= 0) {
      throw new Error('Quantity must be positive');
    }

    if (newQuantity > 100) {
      throw new Error('Cannot add more than 100 units of a single product');
    }

    this.quantity = newQuantity;
  }

  getSubtotal(): Money {
    return this.price.multiply(this.quantity);
  }

  getProductId(): ProductId { return this.productId; }
  getQuantity(): number { return this.quantity; }
  getPrice(): Money { return this.price; }
}

class CartId {
  constructor(private readonly value: string) {}
  getValue(): string { return this.value; }
  equals(other: CartId): boolean {
    return this.value === other.value;
  }
}
```

## Context 3: Orders

```typescript
// ============================================
// BOUNDED CONTEXT: Orders
// ============================================

// AGGREGATE ROOT
class Order {
  private readonly orderId: OrderId;
  private readonly customerId: CustomerId;
  private orderLines: OrderLine[];
  private status: OrderStatus;
  private shippingAddress: Address;
  private totalAmount: Money;
  private readonly placedAt: Date;
  private readonly domainEvents: DomainEvent[];

  constructor(
    orderId: OrderId,
    customerId: CustomerId,
    shippingAddress: Address
  ) {
    this.orderId = orderId;
    this.customerId = customerId;
    this.shippingAddress = shippingAddress;
    this.orderLines = [];
    this.status = OrderStatus.DRAFT;
    this.totalAmount = Money.zero();
    this.placedAt = new Date();
    this.domainEvents = [];
  }

  addLine(
    productId: ProductId,
    productName: string,
    price: Money,
    quantity: number
  ): void {
    this.assertStatus(OrderStatus.DRAFT, 'Cannot modify placed order');

    const line = new OrderLine(
      new OrderLineId(this.generateLineId()),
      productId,
      productName,
      price,
      quantity
    );

    this.orderLines.push(line);
    this.recalculateTotal();
  }

  placeOrder(): void {
    if (this.orderLines.length === 0) {
      throw new Error('Cannot place empty order');
    }

    this.assertStatus(OrderStatus.DRAFT, 'Order already placed');

    this.status = OrderStatus.PLACED;

    // Emitir evento de dominio
    this.addDomainEvent(new OrderPlacedEvent(
      this.orderId,
      this.customerId,
      this.totalAmount,
      this.orderLines.map(line => ({
        productId: line.getProductId(),
        quantity: line.getQuantity(),
        price: line.getUnitPrice()
      }))
    ));
  }

  pay(): void {
    this.assertStatus(OrderStatus.PLACED, 'Can only pay placed orders');

    this.status = OrderStatus.PAID;

    this.addDomainEvent(new OrderPaidEvent(
      this.orderId,
      this.totalAmount
    ));
  }

  ship(): void {
    this.assertStatus(OrderStatus.PAID, 'Can only ship paid orders');

    this.status = OrderStatus.SHIPPED;

    this.addDomainEvent(new OrderShippedEvent(
      this.orderId,
      this.shippingAddress
    ));
  }

  cancel(): void {
    if (this.status === OrderStatus.SHIPPED ||
        this.status === OrderStatus.DELIVERED) {
      throw new Error('Cannot cancel shipped or delivered order');
    }

    this.status = OrderStatus.CANCELLED;

    this.addDomainEvent(new OrderCancelledEvent(this.orderId));
  }

  private recalculateTotal(): void {
    this.totalAmount = this.orderLines.reduce(
      (sum, line) => sum.add(line.getSubtotal()),
      Money.zero()
    );
  }

  private assertStatus(expected: OrderStatus, message: string): void {
    if (this.status !== expected) {
      throw new Error(message);
    }
  }

  private generateLineId(): string {
    return `${this.orderId.getValue()}-${this.orderLines.length + 1}`;
  }

  private addDomainEvent(event: DomainEvent): void {
    this.domainEvents.push(event);
  }

  getDomainEvents(): DomainEvent[] {
    return [...this.domainEvents];
  }

  getId(): OrderId { return this.orderId; }
  getStatus(): OrderStatus { return this.status; }
  getTotal(): Money { return this.totalAmount; }
  getLines(): readonly OrderLine[] { return [...this.orderLines]; }
}

class OrderLine {
  constructor(
    private readonly id: OrderLineId,
    private readonly productId: ProductId,
    private readonly productName: string,
    private readonly unitPrice: Money,
    private quantity: number
  ) {
    if (quantity <= 0) {
      throw new Error('Quantity must be positive');
    }
  }

  getSubtotal(): Money {
    return this.unitPrice.multiply(this.quantity);
  }

  getId(): OrderLineId { return this.id; }
  getProductId(): ProductId { return this.productId; }
  getQuantity(): number { return this.quantity; }
  getUnitPrice(): Money { return this.unitPrice; }
}

enum OrderStatus {
  DRAFT = 'DRAFT',
  PLACED = 'PLACED',
  PAID = 'PAID',
  SHIPPED = 'SHIPPED',
  DELIVERED = 'DELIVERED',
  CANCELLED = 'CANCELLED'
}

// DOMAIN EVENTS
class OrderPlacedEvent {
  readonly occurredAt: Date;

  constructor(
    readonly orderId: OrderId,
    readonly customerId: CustomerId,
    readonly totalAmount: Money,
    readonly items: Array<{ productId: ProductId; quantity: number; price: Money }>
  ) {
    this.occurredAt = new Date();
  }
}

class OrderPaidEvent {
  readonly occurredAt: Date;

  constructor(
    readonly orderId: OrderId,
    readonly amount: Money
  ) {
    this.occurredAt = new Date();
  }
}

class OrderShippedEvent {
  readonly occurredAt: Date;

  constructor(
    readonly orderId: OrderId,
    readonly shippingAddress: Address
  ) {
    this.occurredAt = new Date();
  }
}

class OrderCancelledEvent {
  readonly occurredAt: Date;

  constructor(readonly orderId: OrderId) {
    this.occurredAt = new Date();
  }
}

// APPLICATION SERVICE
class PlaceOrderService {
  constructor(
    private readonly orderRepository: OrderRepository,
    private readonly cartRepository: CartRepository,
    private readonly eventBus: EventBus
  ) {}

  async execute(cartId: CartId): Promise<OrderId> {
    // Cargar carrito
    const cart = await this.cartRepository.findById(cartId);
    if (!cart) {
      throw new Error('Cart not found');
    }

    if (cart.isExpired()) {
      throw new Error('Cart has expired');
    }

    // Crear orden desde carrito
    const orderId = new OrderId(this.generateOrderId());
    const order = new Order(
      orderId,
      cart.getCustomerId(),
      this.getDefaultAddress(cart.getCustomerId())  // Simplificado
    );

    // Agregar líneas desde carrito
    for (const item of cart.getItems()) {
      order.addLine(
        item.getProductId(),
        'Product Name',  // En realidad lo buscarías del catálogo
        item.getPrice(),
        item.getQuantity()
      );
    }

    // Colocar orden
    order.placeOrder();

    // Guardar orden
    await this.orderRepository.save(order);

    // Publicar eventos
    for (const event of order.getDomainEvents()) {
      await this.eventBus.publish(event);
    }

    // Limpiar carrito
    cart.clear();
    await this.cartRepository.save(cart);

    return orderId;
  }

  private generateOrderId(): string {
    return `ORD-${Date.now()}`;
  }

  private getDefaultAddress(customerId: CustomerId): Address {
    // Simplificado - en realidad lo buscarías del Customer context
    return new Address('123 Main St', 'New York', 'NY', '10001', 'USA');
  }
}
```

## Context Integration: Event Handlers

```typescript
// ============================================
// INTEGRACIÓN ENTRE CONTEXTOS VÍA EVENTOS
// ============================================

// Inventory Context escucha OrderPlaced
class ReserveInventoryWhenOrderPlacedHandler {
  constructor(
    private readonly inventoryService: InventoryService
  ) {}

  async handle(event: OrderPlacedEvent): Promise<void> {
    console.log(`Reserving inventory for order ${event.orderId.getValue()}`);

    for (const item of event.items) {
      await this.inventoryService.reserve(
        item.productId,
        item.quantity
      );
    }
  }
}

// Email/Notification Context escucha OrderPlaced
class SendOrderConfirmationHandler {
  constructor(
    private readonly emailService: EmailService,
    private readonly customerRepository: CustomerRepository
  ) {}

  async handle(event: OrderPlacedEvent): Promise<void> {
    const customer = await this.customerRepository.findById(event.customerId);

    if (!customer) {
      console.error('Customer not found');
      return;
    }

    await this.emailService.send(
      customer.getEmail(),
      'Order Confirmation',
      `Your order ${event.orderId.getValue()} has been placed.`
    );
  }
}

// Shipping Context escucha OrderPaid
class CreateShipmentWhenOrderPaidHandler {
  constructor(
    private readonly shipmentRepository: ShipmentRepository
  ) {}

  async handle(event: OrderPaidEvent): Promise<void> {
    // Crear envío cuando la orden esté pagada
    const shipment = new Shipment(
      new ShipmentId(this.generateShipmentId()),
      event.orderId
    );

    shipment.schedulePickup();

    await this.shipmentRepository.save(shipment);
  }

  private generateShipmentId(): string {
    return `SHIP-${Date.now()}`;
  }
}
```

## Testing

```typescript
// ============================================
// UNIT TESTS
// ============================================
describe('ShoppingCart', () => {
  it('should add item to cart', () => {
    const cart = new ShoppingCart(
      new CartId('cart-1'),
      new CustomerId('cust-1')
    );

    const productId = new ProductId('prod-1');
    const price = Money.of(100, 'USD');

    cart.addItem(productId, price, 2);

    expect(cart.getItems()).toHaveLength(1);
    expect(cart.getTotal().getAmount()).toBe(200);
  });

  it('should increase quantity when adding same product', () => {
    const cart = new ShoppingCart(
      new CartId('cart-1'),
      new CustomerId('cust-1')
    );

    const productId = new ProductId('prod-1');
    const price = Money.of(100, 'USD');

    cart.addItem(productId, price, 2);
    cart.addItem(productId, price, 3);

    expect(cart.getItems()).toHaveLength(1);
    expect(cart.getItems()[0].getQuantity()).toBe(5);
  });
});

describe('Order', () => {
  it('should place order with items', () => {
    const order = new Order(
      new OrderId('order-1'),
      new CustomerId('cust-1'),
      new Address('123 Main St', 'NYC', 'NY', '10001', 'USA')
    );

    order.addLine(
      new ProductId('prod-1'),
      'Product 1',
      Money.of(50, 'USD'),
      2
    );

    order.placeOrder();

    expect(order.getStatus()).toBe(OrderStatus.PLACED);
    expect(order.getTotal().getAmount()).toBe(100);
  });

  it('should emit OrderPlacedEvent when placing order', () => {
    const order = new Order(
      new OrderId('order-1'),
      new CustomerId('cust-1'),
      new Address('123 Main St', 'NYC', 'NY', '10001', 'USA')
    );

    order.addLine(
      new ProductId('prod-1'),
      'Product 1',
      Money.of(50, 'USD'),
      2
    );

    order.placeOrder();

    const events = order.getDomainEvents();
    expect(events).toHaveLength(1);
    expect(events[0]).toBeInstanceOf(OrderPlacedEvent);
  });

  it('should not allow placing empty order', () => {
    const order = new Order(
      new OrderId('order-1'),
      new CustomerId('cust-1'),
      new Address('123 Main St', 'NYC', 'NY', '10001', 'USA')
    );

    expect(() => order.placeOrder()).toThrow('Cannot place empty order');
  });
});
```

## Puntos Clave del Ejemplo Completo

1. **Múltiples Bounded Contexts** con modelos diferentes
2. **Shared Kernel** para conceptos compartidos (Money, Email, Address)
3. **Aggregates** bien definidos con invariantes protegidas
4. **Domain Events** para comunicación entre contextos
5. **Repository Pattern** para persistencia
6. **Application Services** orquestan casos de uso
7. **Value Objects** inmutables para conceptos del dominio
8. **Testing** enfocado en comportamiento del dominio

## Próximos Pasos

1. Agregar **CQRS** para separar lecturas de escrituras
2. Implementar **Event Sourcing** para audit trail completo
3. Agregar **Sagas** para procesos de larga duración
4. Implementar **Anticorruption Layers** para integraciones externas
5. Agregar **Specifications** para consultas complejas

Este ejemplo demuestra cómo todos los conceptos de DDD trabajan juntos en un sistema real.
