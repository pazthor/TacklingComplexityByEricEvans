# Domain-Driven Design Roadmap
## Guía de Aprendizaje - Tackling Complexity in the Heart of Software

Este roadmap te guiará a través de los conceptos clave del libro de Eric Evans, organizados de forma progresiva desde lo fundamental hasta los patrones más avanzados.

---

## 📚 Fase 1: Fundamentos del Lenguaje Ubicuo

### 1.1 Ubiquitous Language (Lenguaje Ubicuo)
**Concepto**: Un lenguaje común compartido entre desarrolladores y expertos del dominio.

**Por qué es importante**: Elimina ambigüedades y asegura que todos hablen el mismo idioma.

**Ejemplo práctico**: Ver `examples/01-ubiquitous-language/`

**Puntos clave**:
- El lenguaje debe evolucionar con el entendimiento del dominio
- Usar los mismos términos en el código, documentación y conversaciones
- Evitar traducciones entre "lenguaje técnico" y "lenguaje de negocio"

---

## 📦 Fase 2: Bloques de Construcción Tácticos (Building Blocks)

### 2.1 Entities (Entidades)
**Concepto**: Objetos definidos por su identidad, no por sus atributos.

**Características**:
- Tienen un identificador único que persiste en el tiempo
- Pueden cambiar sus atributos pero mantienen su identidad
- Ejemplo: Un Usuario, una Orden de Compra

**Ejemplo práctico**: Ver `examples/02-entities/`

### 2.2 Value Objects (Objetos de Valor)
**Concepto**: Objetos definidos únicamente por sus atributos, sin identidad.

**Características**:
- Inmutables
- Intercambiables si tienen los mismos valores
- Ejemplo: Una Dirección, un Rango de Fechas, una Cantidad de Dinero

**Ejemplo práctico**: Ver `examples/03-value-objects/`

### 2.3 Aggregates (Agregados)
**Concepto**: Cluster de objetos tratados como una unidad para cambios de datos.

**Características**:
- Tiene una raíz (Aggregate Root) que controla el acceso
- Mantiene invariantes del negocio
- Define límites transaccionales

**Ejemplo práctico**: Ver `examples/04-aggregates/`

### 2.4 Repositories (Repositorios)
**Concepto**: Abstracción para acceder a agregados como si fueran colecciones en memoria.

**Características**:
- Encapsula la lógica de persistencia
- Trabaja con agregados completos
- Provee métodos orientados al dominio

**Ejemplo práctico**: Ver `examples/05-repositories/`

### 2.5 Services (Servicios de Dominio)
**Concepto**: Operaciones del dominio que no pertenecen naturalmente a una entidad o value object.

**Características**:
- Sin estado (stateless)
- Contienen lógica de dominio
- Nombrados con verbos del lenguaje ubicuo

**Ejemplo práctico**: Ver `examples/06-domain-services/`

### 2.6 Factories (Fábricas)
**Concepto**: Encapsulación de la lógica compleja de creación de objetos.

**Características**:
- Mantienen invariantes al crear agregados
- Esconden la complejidad de construcción
- Pueden ser métodos o clases especializadas

**Ejemplo práctico**: Ver `examples/07-factories/`

---

## 🏗️ Fase 3: Patrones Estratégicos

### 3.1 Bounded Context (Contexto Delimitado)
**Concepto**: Límites explícitos donde un modelo particular es definido y aplicable.

**Características**:
- Cada bounded context tiene su propio modelo
- El mismo término puede significar cosas diferentes en contextos distintos
- Define límites de consistencia y responsabilidad

**Ejemplo práctico**: Ver `examples/08-bounded-contexts/`

### 3.2 Context Mapping (Mapeo de Contextos)
**Concepto**: Documentación de las relaciones entre bounded contexts.

**Patrones de integración**:
- **Partnership**: Colaboración cercana entre equipos
- **Shared Kernel**: Código compartido entre contextos
- **Customer-Supplier**: Relación cliente-proveedor
- **Conformist**: Downstream acepta el modelo upstream
- **Anticorruption Layer**: Capa protectora entre contextos
- **Open Host Service**: API pública para múltiples consumidores
- **Published Language**: Lenguaje compartido para integración

**Ejemplo práctico**: Ver `examples/09-context-mapping/`

### 3.3 Anticorruption Layer (Capa Anticorrupción)
**Concepto**: Capa de traducción que protege tu dominio de sistemas externos.

**Características**:
- Traduce modelos externos a tu modelo interno
- Aísla tu dominio de cambios externos
- Puede usar Adapters, Facades y Translators

**Ejemplo práctico**: Ver `examples/10-anticorruption-layer/`

---

## 🎯 Fase 4: Modelado Avanzado

### 4.1 Supple Design (Diseño Flexible)
**Concepto**: Diseño que hace el código un placer de trabajar y fácil de cambiar.

**Principios**:
- **Intention-Revealing Interfaces**: Nombres que revelan intención
- **Side-Effect-Free Functions**: Funciones sin efectos secundarios
- **Assertions**: Contratos claros con pre/post condiciones
- **Conceptual Contours**: Agrupación natural de conceptos

**Ejemplo práctico**: Ver `examples/11-supple-design/`

### 4.2 Domain Events (Eventos de Dominio)
**Concepto**: Algo significativo que ocurrió en el dominio.

**Características**:
- Inmutables
- Nombrados en pasado (OrderPlaced, PaymentReceived)
- Pueden desencadenar acciones en otros agregados o contextos

**Ejemplo práctico**: Ver `examples/12-domain-events/`

### 4.3 Specifications (Especificaciones)
**Concepto**: Predicados reutilizables para validar objetos o seleccionar elementos.

**Casos de uso**:
- Validación de objetos
- Selección/filtrado
- Construcción on-demand

**Ejemplo práctico**: Ver `examples/13-specifications/`

---

## 🔄 Fase 5: Proceso de Diseño

### 5.1 Refactoring Hacia Deeper Insight
**Concepto**: Proceso iterativo de refinamiento del modelo basado en nuevo conocimiento.

**Técnicas**:
- Hacer implícito explícito
- Extraer conceptos ocultos
- Dividir grandes agregados
- Reconocer nuevos value objects

**Ejemplo práctico**: Ver `examples/14-refactoring-deeper-insight/`

### 5.2 Knowledge Crunching
**Concepto**: Exploración colaborativa del dominio entre expertos y desarrolladores.

**Actividades**:
- Sesiones de modelado
- Event Storming
- Example Mapping
- Documentación del modelo

**Ejemplo práctico**: Ver `examples/15-knowledge-crunching/`

---

## 🎓 Fase 6: Integrando Todo

### 6.1 Arquitectura en Capas
**Capas típicas**:
- **User Interface**: Presentación e interacción
- **Application Layer**: Coordinación y casos de uso
- **Domain Layer**: Lógica de negocio y reglas
- **Infrastructure**: Persistencia, mensajería, etc.

**Ejemplo práctico**: Ver `examples/16-layered-architecture/`

### 6.2 Hexagonal Architecture (Puertos y Adaptadores)
**Concepto**: El dominio en el centro, aislado de infraestructura.

**Beneficios**:
- Testabilidad
- Independencia de frameworks
- Flexibilidad para cambiar adaptadores

**Ejemplo práctico**: Ver `examples/17-hexagonal-architecture/`

---

## 📖 Orden de Lectura Recomendado del Libro

### Lectura Inicial (Fundamentos)
1. **Capítulo 1**: Crunching Knowledge
2. **Capítulo 2**: Communication and the Use of Language
3. **Capítulo 3**: Binding Model and Implementation

### Building Blocks (Lo esencial)
4. **Capítulo 4**: Isolating the Domain
5. **Capítulo 5**: A Model Expressed in Software
6. **Capítulo 6**: The Life Cycle of a Domain Object

### Modelado Avanzado
7. **Capítulo 8**: Breakthrough
8. **Capítulo 9**: Making Implicit Concepts Explicit
9. **Capítulo 10**: Supple Design

### Estrategia
10. **Capítulo 14**: Maintaining Model Integrity
11. **Capítulo 15**: Distillation
12. **Capítulo 16**: Large-Scale Structure

### Refinamiento
13. **Capítulo 7**: Using the Language (revisitar)
14. **Capítulo 11-13**: Applying Analysis Patterns

---

## 🛠️ Ejercicios Prácticos

### Proyecto Integrador: Sistema de E-Commerce
Un proyecto completo que integra todos los conceptos: Ver `examples/18-complete-ecommerce/`

**Dominios a modelar**:
- Catálogo de Productos
- Carrito de Compras
- Gestión de Pedidos
- Pagos
- Envíos
- Clientes

---

## 📚 Recursos Adicionales

### Patrones Complementarios
- CQRS (Command Query Responsibility Segregation)
- Event Sourcing
- Saga Pattern

### Herramientas Útiles
- Event Storming para descubrimiento
- Context Canvas para documentar bounded contexts
- Aggregate Design Canvas

### Comunidad
- DDD Community: https://www.domainlanguage.com/
- Virtual DDD: https://virtualddd.com/

---

## ✅ Checklist de Aprendizaje

- [ ] Entiendo qué es el Lenguaje Ubicuo y por qué es importante
- [ ] Puedo identificar Entidades vs Value Objects
- [ ] Sé diseñar y proteger invariantes en Agregados
- [ ] Entiendo el propósito de Repositorios y Servicios
- [ ] Puedo identificar límites de Bounded Contexts
- [ ] Conozco los patrones de Context Mapping
- [ ] Puedo implementar una Capa Anticorrupción
- [ ] Entiendo los principios de Supple Design
- [ ] Sé usar Domain Events para desacoplar
- [ ] Puedo aplicar Specifications
- [ ] Entiendo el proceso iterativo de refinamiento del modelo
- [ ] Puedo diseñar una arquitectura que proteja el dominio

---

## 🚀 Siguientes Pasos

1. Comienza explorando los ejemplos de código en orden
2. Intenta modelar un dominio que conozcas usando estos conceptos
3. Discute el modelo con otros desarrolladores o expertos del dominio
4. Refactoriza código existente aplicando patrones DDD
5. Lee el libro con estos ejemplos como referencia

**¡Buena suerte en tu viaje por Domain-Driven Design!**
