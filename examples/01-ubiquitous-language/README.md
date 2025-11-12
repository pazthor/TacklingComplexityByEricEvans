# Ubiquitous Language (Lenguaje Ubicuo)

## Concepto

El Lenguaje Ubicuo es un lenguaje común que usan tanto los expertos del dominio como los desarrolladores. Este lenguaje debe ser usado en:
- Conversaciones
- Documentación
- Código fuente
- Diagramas

## Problema que Resuelve

**❌ Sin Lenguaje Ubicuo:**
- Desarrollador: "Voy a crear un `ShoppingCart` con `items` que tiene un método `checkout()`"
- Experto del dominio: "Nosotros llamamos a eso un 'Pedido Pendiente' y cuando se 'confirma' pasa a 'Orden'"
- Resultado: Confusión, malentendidos, y bugs

**✅ Con Lenguaje Ubicuo:**
- Ambos usan: "Orden", "Confirmar Orden", "Producto", "Cliente"
- El código refleja exactamente el lenguaje del negocio

## Ejemplo: E-Commerce

### Vocabulario del Dominio

**Términos acordados con expertos del dominio:**

| Término | Definición | No usar |
|---------|-----------|---------|
| **Order** (Orden) | Una solicitud de compra confirmada por el cliente | ShoppingCart, Purchase, Sale |
| **Place Order** (Hacer un Pedido) | Acción de crear una orden | Submit, Create, Checkout |
| **Product** (Producto) | Artículo disponible para la venta | Item, Article, Good |
| **Fulfill** (Cumplir) | Proceso de preparar y enviar una orden | Ship, Send, Complete |
| **Customer** (Cliente) | Persona o entidad que hace pedidos | User, Buyer, Consumer |

### ❌ Código SIN Lenguaje Ubicuo

```typescript
// ¡MAL! Usa términos técnicos que no son del dominio
class ShoppingBasket {
  items: Array<Thing>;

  submit() {
    // ¿Qué significa "submit"?
  }

  calculateTotal() {
    // La lógica está oculta en términos genéricos
  }
}

// El experto del dominio no reconocería este código
class UserAccount {
  doCheckout() {
    // Término ambiguo
  }
}
```

### ✅ Código CON Lenguaje Ubicuo

```typescript
// ¡BIEN! Usa el lenguaje del dominio
class Order {
  private customer: Customer;
  private items: OrderLine[];
  private status: OrderStatus;

  // "Place Order" es el término que usan en el negocio
  placeOrder(): void {
    this.validateMinimumAmount();
    this.status = OrderStatus.PLACED;
    // El código es legible incluso para no-programadores
  }

  // "Fulfill" es el término del dominio
  fulfill(): void {
    if (this.status !== OrderStatus.PLACED) {
      throw new Error('Only placed orders can be fulfilled');
    }
    this.status = OrderStatus.FULFILLED;
  }

  // Términos del negocio en los métodos
  private validateMinimumAmount(): void {
    const total = this.calculateTotalAmount();
    if (total.isLessThan(MinimumOrderAmount.VALUE)) {
      throw new OrderBelowMinimumAmountError(total);
    }
  }
}

enum OrderStatus {
  DRAFT = 'DRAFT',
  PLACED = 'PLACED',      // No "SUBMITTED"
  FULFILLED = 'FULFILLED', // No "COMPLETED"
  CANCELLED = 'CANCELLED'
}

class Customer {
  // "Customer" es el término del dominio, no "User"
  placeOrder(order: Order): void {
    order.placeOrder();
  }
}
```

## Ejemplo: Sistema Bancario

### ❌ Sin Lenguaje Ubicuo

```typescript
class Account {
  doTransaction(amount: number, type: string) {
    // Ambiguo: ¿qué tipos hay? ¿qué hace?
  }
}
```

### ✅ Con Lenguaje Ubicuo

```typescript
class BankAccount {
  deposit(amount: Money): void {
    // "Deposit" es el término bancario
  }

  withdraw(amount: Money): void {
    // "Withdraw" es el término bancario
  }

  // El negocio habla de "sobregiros", no "saldo negativo"
  hasOverdraft(): boolean {
    return this.balance.isNegative();
  }
}
```

## Ejercicio Práctico

**Contexto**: Estás modelando un sistema de reservas de hotel.

Los expertos del dominio te dicen:
- "Los huéspedes hacen una **reserva** para un **período de estadía**"
- "Una reserva puede estar **confirmada** o **tentativa**"
- "Cuando el huésped llega, hacemos el **check-in**"
- "Cuando se va, hacemos el **check-out**"
- "Si no llegan, la reserva queda como **no-show**"

### Tu tarea:
1. Identifica los términos clave del Lenguaje Ubicuo
2. Crea clases y métodos usando esos términos
3. Evita términos técnicos genéricos como "create", "update", "delete"

### Solución sugerida:

```typescript
enum ReservationStatus {
  TENTATIVE = 'TENTATIVE',
  CONFIRMED = 'CONFIRMED',
  CHECKED_IN = 'CHECKED_IN',
  CHECKED_OUT = 'CHECKED_OUT',
  NO_SHOW = 'NO_SHOW'
}

class Reservation {
  private guest: Guest;
  private stayPeriod: StayPeriod;
  private status: ReservationStatus;

  confirm(): void {
    // Usa el lenguaje del dominio
  }

  checkIn(): void {
    // Usa el lenguaje del dominio
  }

  checkOut(): void {
    // Usa el lenguaje del dominio
  }

  markAsNoShow(): void {
    // Usa el lenguaje del dominio
  }
}

class StayPeriod {
  // "Stay Period" es el término del dominio
  private checkInDate: Date;
  private checkOutDate: Date;
}
```

## Puntos Clave

1. **El código es documentación**: Si un experto del dominio lee tu código, debe reconocer los conceptos
2. **Evoluciona con el tiempo**: A medida que aprendes más del dominio, refactoriza el código
3. **Es un lenguaje vivo**: Se refina en conversaciones continuas con expertos
4. **Sin traducciones**: No tengas un "lenguaje de negocio" y otro "lenguaje técnico"

## Señales de Alerta

🚨 **Necesitas trabajar en tu Lenguaje Ubicuo si:**
- Los expertos del dominio no entienden tu código
- Constantemente "traduces" entre términos técnicos y de negocio
- El mismo concepto tiene múltiples nombres
- Los métodos tienen nombres genéricos (process, handle, execute, do)
- Términos de negocio aparecen solo en comentarios, no en el código
