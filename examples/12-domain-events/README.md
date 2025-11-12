# Domain Events (Eventos de Dominio)

## Concepto

Un **Domain Event** es algo significativo que ocurrió en el dominio y que otras partes del sistema deben conocer. Son hechos del pasado que representan cambios de estado importantes.

## Características Clave

1. **Inmutables**: Una vez creados, no cambian
2. **Nombrados en Pasado**: OrderPlaced, PaymentReceived, CustomerRegistered
3. **Contienen Datos Relevantes**: Información necesaria para los listeners
4. **Timestamp**: Cuándo ocurrió el evento
5. **Desacoplamiento**: Productores y consumidores no se conocen directamente

## ¿Cuándo usar Domain Events?

✅ **Usa Domain Events cuando:**
- Algo importante ocurrió en el dominio
- Múltiples partes del sistema necesitan reaccionar
- Quieres desacoplar aggregates
- Necesitas audit trail / historial
- Quieres integrar bounded contexts

❌ **No uses Domain Events para:**
- Comunicación interna dentro de un aggregate
- Cambios triviales que no importan al negocio

## Ejemplo 1: E-Commerce - OrderPlaced Event

### Definición del Evento

```typescript
// ============================================
// DOMAIN EVENT - Inmutable, en pasado
// ============================================
class OrderPlacedEvent {
  readonly occurredAt: Date;
  readonly orderId: OrderId;
  readonly customerId: CustomerId;
  readonly orderTotal: Money;
  readonly items: ReadonlyArray<OrderItemData>;

  constructor(
    orderId: OrderId,
    customerId: CustomerId,
    orderTotal: Money,
    items: ReadonlyArray<OrderItemData>
  ) {
    this.occurredAt = new Date();
    this.orderId = orderId;
    this.customerId = customerId;
    this.orderTotal = orderTotal;
    this.items = items;
  }

  // Solo getters, sin setters (inmutable)
}

interface OrderItemData {
  readonly productId: ProductId;
  readonly quantity: number;
  readonly price: Money;
}
```

### Generación del Evento en el Aggregate

```typescript
// ============================================
// AGGREGATE que genera eventos
// ============================================
class Order {
  private readonly orderId: OrderId;
  private customerId: CustomerId;
  private orderLines: OrderLine[];
  private status: OrderStatus;

  // Colección de eventos de dominio
  private domainEvents: DomainEvent[] = [];

  placeOrder(): void {
    if (this.orderLines.length === 0) {
      throw new Error('Cannot place empty order');
    }

    if (this.status !== OrderStatus.DRAFT) {
      throw new Error('Order already placed');
    }

    // Cambiar el estado
    this.status = OrderStatus.PLACED;

    // Registrar el evento de dominio
    this.addDomainEvent(new OrderPlacedEvent(
      this.orderId,
      this.customerId,
      this.calculateTotal(),
      this.orderLines.map(line => ({
        productId: line.getProductId(),
        quantity: line.getQuantity(),
        price: line.getUnitPrice()
      }))
    ));
  }

  private addDomainEvent(event: DomainEvent): void {
    this.domainEvents.push(event);
  }

  // Obtener y limpiar eventos
  getDomainEvents(): DomainEvent[] {
    return [...this.domainEvents];
  }

  clearDomainEvents(): void {
    this.domainEvents = [];
  }
}
```

### Publicación de Eventos

```typescript
// ============================================
// EVENT DISPATCHER
// ============================================
interface DomainEventHandler<T extends DomainEvent> {
  handle(event: T): Promise<void>;
}

class DomainEventDispatcher {
  private handlers: Map<string, DomainEventHandler<any>[]> = new Map();

  register<T extends DomainEvent>(
    eventName: string,
    handler: DomainEventHandler<T>
  ): void {
    if (!this.handlers.has(eventName)) {
      this.handlers.set(eventName, []);
    }

    this.handlers.get(eventName)!.push(handler);
  }

  async dispatch(event: DomainEvent): Promise<void> {
    const eventName = event.constructor.name;
    const handlers = this.handlers.get(eventName) || [];

    // Ejecutar todos los handlers
    await Promise.all(
      handlers.map(handler => handler.handle(event))
    );
  }
}

// ============================================
// USO: Publicar eventos después de guardar
// ============================================
class OrderApplicationService {
  constructor(
    private readonly orderRepository: OrderRepository,
    private readonly eventDispatcher: DomainEventDispatcher
  ) {}

  async placeOrder(orderId: OrderId): Promise<void> {
    // Cargar aggregate
    const order = await this.orderRepository.findById(orderId);
    if (!order) {
      throw new Error('Order not found');
    }

    // Ejecutar comando
    order.placeOrder();

    // Guardar aggregate
    await this.orderRepository.save(order);

    // Publicar eventos de dominio
    const events = order.getDomainEvents();
    for (const event of events) {
      await this.eventDispatcher.dispatch(event);
    }

    // Limpiar eventos
    order.clearDomainEvents();
  }
}
```

## Ejemplo 2: Múltiples Handlers para un Evento

```typescript
// ============================================
// HANDLER 1: Enviar email de confirmación
// ============================================
class SendOrderConfirmationEmailHandler
  implements DomainEventHandler<OrderPlacedEvent> {

  constructor(private readonly emailService: EmailService) {}

  async handle(event: OrderPlacedEvent): Promise<void> {
    console.log(`Sending confirmation email for order ${event.orderId}`);

    await this.emailService.send({
      to: event.customerId,
      subject: 'Order Confirmation',
      body: `Your order ${event.orderId} has been placed successfully.`
    });
  }
}

// ============================================
// HANDLER 2: Reservar inventario
// ============================================
class ReserveInventoryHandler
  implements DomainEventHandler<OrderPlacedEvent> {

  constructor(private readonly inventoryService: InventoryService) {}

  async handle(event: OrderPlacedEvent): Promise<void> {
    console.log(`Reserving inventory for order ${event.orderId}`);

    for (const item of event.items) {
      await this.inventoryService.reserve(
        item.productId,
        item.quantity
      );
    }
  }
}

// ============================================
// HANDLER 3: Actualizar customer loyalty points
// ============================================
class AwardLoyaltyPointsHandler
  implements DomainEventHandler<OrderPlacedEvent> {

  constructor(private readonly loyaltyService: LoyaltyService) {}

  async handle(event: OrderPlacedEvent): Promise<void> {
    console.log(`Awarding loyalty points for order ${event.orderId}`);

    const points = Math.floor(event.orderTotal.getAmount() / 10);

    await this.loyaltyService.awardPoints(
      event.customerId,
      points
    );
  }
}

// ============================================
// CONFIGURACIÓN: Registrar todos los handlers
// ============================================
function setupEventHandlers(dispatcher: DomainEventDispatcher) {
  dispatcher.register(
    'OrderPlacedEvent',
    new SendOrderConfirmationEmailHandler(emailService)
  );

  dispatcher.register(
    'OrderPlacedEvent',
    new ReserveInventoryHandler(inventoryService)
  );

  dispatcher.register(
    'OrderPlacedEvent',
    new AwardLoyaltyPointsHandler(loyaltyService)
  );
}
```

## Ejemplo 3: Event Sourcing Básico

```typescript
// ============================================
// EVENTOS como fuente de verdad
// ============================================
class BankAccount {
  private readonly accountNumber: AccountNumber;
  private balance: Money;
  private readonly events: DomainEvent[] = [];

  // Estado reconstruido desde eventos
  static fromEvents(
    accountNumber: AccountNumber,
    events: DomainEvent[]
  ): BankAccount {
    const account = new BankAccount(accountNumber, Money.zero());

    for (const event of events) {
      account.apply(event);
    }

    return account;
  }

  deposit(amount: Money): void {
    if (amount.isNegative() || amount.isZero()) {
      throw new Error('Deposit amount must be positive');
    }

    const event = new MoneyDepositedEvent(
      this.accountNumber,
      amount,
      new Date()
    );

    this.apply(event);
    this.events.push(event);
  }

  withdraw(amount: Money): void {
    if (amount.isNegative() || amount.isZero()) {
      throw new Error('Withdrawal amount must be positive');
    }

    if (this.balance.isLessThan(amount)) {
      throw new InsufficientFundsError();
    }

    const event = new MoneyWithdrawnEvent(
      this.accountNumber,
      amount,
      new Date()
    );

    this.apply(event);
    this.events.push(event);
  }

  // Aplicar evento al estado interno
  private apply(event: DomainEvent): void {
    if (event instanceof MoneyDepositedEvent) {
      this.balance = this.balance.add(event.amount);
    } else if (event instanceof MoneyWithdrawnEvent) {
      this.balance = this.balance.subtract(event.amount);
    }
  }

  getUncommittedEvents(): DomainEvent[] {
    return [...this.events];
  }

  markEventsAsCommitted(): void {
    this.events.length = 0;
  }
}

// ============================================
// EVENTOS
// ============================================
class MoneyDepositedEvent {
  readonly occurredAt: Date;

  constructor(
    readonly accountNumber: AccountNumber,
    readonly amount: Money,
    occurredAt: Date
  ) {
    this.occurredAt = occurredAt;
  }
}

class MoneyWithdrawnEvent {
  readonly occurredAt: Date;

  constructor(
    readonly accountNumber: AccountNumber,
    readonly amount: Money,
    occurredAt: Date
  ) {
    this.occurredAt = occurredAt;
  }
}

// ============================================
// EVENT STORE
// ============================================
interface EventStore {
  save(
    aggregateId: string,
    events: DomainEvent[],
    expectedVersion: number
  ): Promise<void>;

  getEvents(aggregateId: string): Promise<DomainEvent[]>;
}

class InMemoryEventStore implements EventStore {
  private events: Map<string, DomainEvent[]> = new Map();

  async save(
    aggregateId: string,
    events: DomainEvent[],
    expectedVersion: number
  ): Promise<void> {
    const existingEvents = this.events.get(aggregateId) || [];

    // Optimistic concurrency check
    if (existingEvents.length !== expectedVersion) {
      throw new Error('Concurrency conflict');
    }

    this.events.set(aggregateId, [...existingEvents, ...events]);
  }

  async getEvents(aggregateId: string): Promise<DomainEvent[]> {
    return this.events.get(aggregateId) || [];
  }
}
```

## Ejemplo 4: Comunicación entre Bounded Contexts

```typescript
// ============================================
// BOUNDED CONTEXT: Orders
// ============================================
class OrderPlacedEvent {
  constructor(
    readonly orderId: OrderId,
    readonly customerId: CustomerId,
    readonly orderTotal: Money,
    readonly occurredAt: Date = new Date()
  ) {}
}

// ============================================
// BOUNDED CONTEXT: Shipping
// Este contexto escucha eventos del contexto de Orders
// ============================================
class CreateShipmentHandler
  implements DomainEventHandler<OrderPlacedEvent> {

  constructor(
    private readonly shipmentRepository: ShipmentRepository
  ) {}

  async handle(event: OrderPlacedEvent): Promise<void> {
    // Crear shipment en su propio bounded context
    const shipment = new Shipment(
      new ShipmentId(generateId()),
      event.orderId,  // Referencia al agregado de otro contexto
      event.customerId
    );

    shipment.schedulePickup();

    await this.shipmentRepository.save(shipment);
  }
}

// ============================================
// BOUNDED CONTEXT: Analytics
// ============================================
class RecordOrderMetricsHandler
  implements DomainEventHandler<OrderPlacedEvent> {

  constructor(
    private readonly metricsRepository: MetricsRepository
  ) {}

  async handle(event: OrderPlacedEvent): Promise<void> {
    // Registrar métricas para analytics
    await this.metricsRepository.recordSale({
      orderId: event.orderId.toString(),
      customerId: event.customerId.toString(),
      amount: event.orderTotal.getAmount(),
      timestamp: event.occurredAt
    });
  }
}
```

## Patrón: Event Bus

```typescript
// ============================================
// EVENT BUS - Infraestructura compartida
// ============================================
interface EventBus {
  publish(event: DomainEvent): Promise<void>;
  subscribe<T extends DomainEvent>(
    eventType: string,
    handler: DomainEventHandler<T>
  ): void;
}

class InMemoryEventBus implements EventBus {
  private subscribers: Map<string, DomainEventHandler<any>[]> = new Map();

  subscribe<T extends DomainEvent>(
    eventType: string,
    handler: DomainEventHandler<T>
  ): void {
    if (!this.subscribers.has(eventType)) {
      this.subscribers.set(eventType, []);
    }

    this.subscribers.get(eventType)!.push(handler);
  }

  async publish(event: DomainEvent): Promise<void> {
    const eventType = event.constructor.name;
    const handlers = this.subscribers.get(eventType) || [];

    // Ejecutar handlers asíncronamente
    await Promise.all(
      handlers.map(async (handler) => {
        try {
          await handler.handle(event);
        } catch (error) {
          console.error(`Error handling ${eventType}:`, error);
          // Podrías implementar retry logic, dead letter queue, etc.
        }
      })
    );
  }
}

// ============================================
// USO con Message Broker (RabbitMQ, Kafka, etc.)
// ============================================
class RabbitMQEventBus implements EventBus {
  constructor(private readonly connection: RabbitMQConnection) {}

  async publish(event: DomainEvent): Promise<void> {
    const eventType = event.constructor.name;
    const message = JSON.stringify(event);

    await this.connection.publish(eventType, message);
  }

  subscribe<T extends DomainEvent>(
    eventType: string,
    handler: DomainEventHandler<T>
  ): void {
    this.connection.subscribe(eventType, async (message: string) => {
      const event = JSON.parse(message) as T;
      await handler.handle(event);
    });
  }
}
```

## Patrón: Event Store con Snapshots

```typescript
// ============================================
// SNAPSHOT para optimización
// ============================================
interface Snapshot {
  aggregateId: string;
  version: number;
  state: any;
  timestamp: Date;
}

class EventStoreWithSnapshots implements EventStore {
  private readonly SNAPSHOT_INTERVAL = 100;  // Snapshot cada 100 eventos

  constructor(
    private readonly eventStore: EventStore,
    private readonly snapshotStore: SnapshotStore
  ) {}

  async save(
    aggregateId: string,
    events: DomainEvent[],
    expectedVersion: number
  ): Promise<void> {
    await this.eventStore.save(aggregateId, events, expectedVersion);

    const newVersion = expectedVersion + events.length;

    // Crear snapshot cada cierto número de eventos
    if (newVersion % this.SNAPSHOT_INTERVAL === 0) {
      const allEvents = await this.eventStore.getEvents(aggregateId);
      const aggregate = this.reconstructFromEvents(aggregateId, allEvents);

      await this.snapshotStore.save({
        aggregateId,
        version: newVersion,
        state: aggregate,
        timestamp: new Date()
      });
    }
  }

  async getEvents(aggregateId: string): Promise<DomainEvent[]> {
    // Intentar cargar desde snapshot
    const snapshot = await this.snapshotStore.getLatest(aggregateId);

    if (snapshot) {
      // Cargar solo eventos después del snapshot
      const events = await this.eventStore.getEvents(aggregateId);
      return events.filter((_, index) => index >= snapshot.version);
    }

    // Sin snapshot, cargar todos los eventos
    return this.eventStore.getEvents(aggregateId);
  }

  private reconstructFromEvents(
    aggregateId: string,
    events: DomainEvent[]
  ): any {
    // Lógica para reconstruir aggregate desde eventos
    // ...
  }
}
```

## Beneficios de Domain Events

### 1. Desacoplamiento

```typescript
// ❌ SIN eventos - acoplado
class Order {
  placeOrder() {
    this.status = OrderStatus.PLACED;

    // ¡Acoplamiento directo!
    emailService.sendConfirmation(this);
    inventoryService.reserve(this.items);
    loyaltyService.awardPoints(this.customerId, this.total);
  }
}

// ✅ CON eventos - desacoplado
class Order {
  placeOrder() {
    this.status = OrderStatus.PLACED;

    // Solo emitir evento
    this.addDomainEvent(new OrderPlacedEvent(/*...*/));

    // Los handlers se encargan del resto
  }
}
```

### 2. Audit Trail

```typescript
// Todos los eventos son un historial completo
const events = await eventStore.getEvents(orderId);

console.log('Historial de la orden:');
for (const event of events) {
  console.log(`${event.occurredAt}: ${event.constructor.name}`);
}

// Output:
// 2024-01-01 10:00: OrderCreatedEvent
// 2024-01-01 10:05: OrderItemAddedEvent
// 2024-01-01 10:10: OrderPlacedEvent
// 2024-01-02 14:30: OrderShippedEvent
```

### 3. Integración entre Bounded Contexts

```typescript
// Contexto A publica eventos
// Contextos B, C, D pueden suscribirse sin conocer A

// Orders context
order.placeOrder();  // Emite OrderPlacedEvent

// Shipping context (escucha)
eventBus.subscribe('OrderPlacedEvent', shipmentHandler);

// Analytics context (escucha)
eventBus.subscribe('OrderPlacedEvent', analyticsHandler);

// Billing context (escucha)
eventBus.subscribe('OrderPlacedEvent', billingHandler);
```

## Puntos Clave

1. **Inmutables y en Pasado**: OrderPlaced, PaymentReceived
2. **Desacopla Aggregates**: Comunicación indirecta
3. **Audit Trail**: Historial completo de cambios
4. **Event Sourcing**: Eventos como fuente de verdad
5. **Integración**: Entre bounded contexts
6. **Asíncronos**: Handlers pueden ejecutarse después
7. **Múltiples Handlers**: Un evento, múltiples reacciones

## Referencias

- DDD Book: Capítulo 6 - "Domain Events"
- Ver también: `08-bounded-contexts/` para integración entre contextos
