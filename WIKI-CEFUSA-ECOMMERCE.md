# Implementación del Patrón Creacional

## Módulo: Procesamiento de Órdenes de Compra

### Problema Identificado

La creación de órdenes de compra en el sistema CEFUSAE-Commerce implicaba múltiples responsabilidades mezcladas en una única vista:
- Validación de datos del cliente
- Validación de items y cantidades
- Cálculo de totales y descuentos
- Creación de registros en la base de datos
- Envío de notificaciones al cliente
- Procesamiento de pagos

Todo este código estaba acoplado en la vista, violando el principio de **Responsabilidad Única (SRP)** y dificultando el mantenimiento, las pruebas y la escalabilidad del sistema.

---

## Solución Arquitectónica

Se aplicó una arquitectura limpia basada en capas, implementando principios SOLID y patrones creacionales:

### 1. **Service Layer**

Se creó `OrderService` en `services.py` para **orquestar la lógica de negocio**. Este servicio:
- Coordina la interacción entre el Builder y las Factories
- Aplica **Inyección de Dependencias** para el notificador y procesador de pagos
- Maneja las validaciones de negocio
- Retorna respuestas estructuradas

**Snippet Clave:**

```python
class OrderService:
    def __init__(self, notifier=None, payment_processor=None):
        if notifier is None and NotificationFactory:
            self.notifier = NotificationFactory.create()
        else:
            self.notifier = notifier
        
        if payment_processor is None and PaymentProcessorFactory:
            self.payment_processor = PaymentProcessorFactory.create()
        else:
            self.payment_processor = payment_processor
    
    def create_order(self, customer_data, items, shipping_address, discount_code=None):
        # Validaciones de negocio
        if not customer_data or not customer_data.get('name') or not customer_data.get('email'):
            raise ValueError("Customer name and email are required")
        
        # Construcción usando Builder
        builder = OrderBuilder()
        builder.for_customer(customer_data)
        
        for item in items:
            builder.add_item(
                product_name=item['product_name'],
                quantity=item['quantity'],
                price=item['price']
            )
        
        builder.with_shipping_address(shipping_address)
        
        if discount_code:
            builder.with_discount(discount_code)
        
        order = builder.build()
        
        # Notificación al cliente
        if self.notifier:
            message = f"Your order #{order.id} has been created successfully. Total: ${order.total_amount}"
            self.notifier.notify(
                user_email=customer_data['email'],
                message=message
            )
        
        return {
            'success': True,
            'order_id': order.id,
            'total_amount': float(order.total_amount),
            'message': 'Order created successfully'
        }
```

---

### 2. **Factory Pattern**

Se implementaron dos factories en `infra/factories.py`:

#### `NotificationFactory`
Decide en tiempo de ejecución si enviar notificaciones reales por email o usar un mock para desarrollo, basándose en la variable de entorno `ENV_TYPE`.

```python
class NotificationFactory:
    @staticmethod
    def create():
        if settings.ENV_TYPE == 'development':
            return MockNotifier()
        return EmailNotifier()
```

#### `PaymentProcessorFactory`
Selecciona el procesador de pagos apropiado según el entorno:

```python
class PaymentProcessorFactory:
    @staticmethod
    def create():
        if settings.ENV_TYPE == 'development':
            return MockPaymentProcessor()
        return RealPaymentProcessor()
```

**Ventajas:**
- Cambio de comportamiento sin modificar código (Open/Closed Principle)
- Facilita las pruebas en desarrollo sin afectar servicios reales
- Configuración centralizada basada en entorno

---

### 3. **Builder Pattern**

Se implementó `OrderBuilder` en `domain/builders.py` para construir objetos `Order` de forma incremental y validada, usando **Fluent Interface**:

```python
class OrderBuilder:
    def __init__(self):
        self._customer_data = None
        self._items = []
        self._shipping_address = None
        self._discount_code = None
    
    def for_customer(self, customer_data: dict):
        self._customer_data = customer_data
        return self
    
    def add_item(self, product_name: str, quantity: int, price: float):
        if quantity <= 0:
            raise ValueError("Quantity must be greater than 0")
        if price < 0:
            raise ValueError("Price cannot be negative")
        
        self._items.append({
            "product_name": product_name,
            "quantity": quantity,
            "price": Decimal(price)
        })
        return self
    
    def with_shipping_address(self, address: str):
        self._shipping_address = address
        return self
    
    def with_discount(self, discount_code=None):
        self._discount_code = discount_code
        return self
    
    def build(self):
        # Validaciones antes de construir
        if not self._customer_data:
            raise ValueError("Customer data is required")
        if not self._items:
            raise ValueError("At least one item is required")
        if not self._shipping_address:
            raise ValueError("Shipping address is required")
        
        # Cálculo del total
        total = sum(item["quantity"] * item["price"] for item in self._items)
        
        if self._discount_code:
            total *= Decimal("0.90")  # 10% de descuento
        
        # Creación de la orden
        order = Order.objects.create(
            customer_name=self._customer_data.get("name"),
            customer_email=self._customer_data.get("email"),
            shipping_address=self._shipping_address,
            discount_code=self._discount_code,
            total_amount=total
        )
        
        # Creación de los items
        for item in self._items:
            OrderItem.objects.create(
                order=order,
                product_name=item["product_name"],
                quantity=item["quantity"],
                price=item["price"]
            )
        
        return order
```

**Ventajas:**
- Construcción paso a paso de objetos complejos
- Validación antes de persistir en base de datos
- Código legible y mantenible
- Garantiza que el objeto esté completo y válido

---
## Diagrama de Clases
<img width="1000" height=auto alt="Observer Pattern State Flow-2026-02-13-144047" src="https://github.com/user-attachments/assets/b9493305-7858-43f8-a82f-fdc5da2bf8b2" />


--- 
## Diagrama de Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                         INTERFACE LAYER                          │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              CreateOrderView (CBV)                       │   │
│  │  • Recibe request HTTP                                   │   │
│  │  • Extrae datos JSON                                     │   │
│  │  • Delega a OrderService                                 │   │
│  │  • Retorna JsonResponse                                  │   │
│  └───────────────────┬──────────────────────────────────────┘   │
└────────────────────────┼──────────────────────────────────────────┘
                         │
                         │ llama a
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                      APPLICATION LAYER                           │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                   OrderService                           │   │
│  │  • Orquesta la lógica de negocio                         │   │
│  │  • Valida datos de entrada                               │   │
│  │  • Usa Builder para construir Order                      │   │
│  │  • Usa Factories para obtener dependencias               │   │
│  └───┬─────────────────────────┬────────────────────────────┘   │
└──────┼─────────────────────────┼──────────────────────────────────┘
       │                         │
       │ usa                     │ usa
       ▼                         ▼
┌─────────────────────┐    ┌──────────────────────────────────────┐
│   DOMAIN LAYER      │    │       INFRASTRUCTURE LAYER           │
│                     │    │                                      │
│  ┌──────────────┐   │    │  ┌─────────────────────────────┐   │
│  │OrderBuilder  │   │    │  │  NotificationFactory        │   │
│  │              │   │    │  │  • MockNotifier             │   │
│  │• for_customer│   │    │  │  • EmailNotifier            │   │
│  │• add_item    │   │    │  └─────────────────────────────┘   │
│  │• with_address│   │    │                                      │
│  │• with_discount│  │    │  ┌─────────────────────────────┐   │
│  │• build()     │   │    │  │  PaymentProcessorFactory    │   │
│  │              │   │    │  │  • MockPaymentProcessor     │   │
│  │Crea:         │   │    │  │  • RealPaymentProcessor     │   │
│  │• Order       │   │    │  └─────────────────────────────┘   │
│  │• OrderItem   │   │    │                                      │
│  └──────────────┘   │    └──────────────────────────────────────┘
└─────────────────────┘
```

## Justificación de Decisiones de Diseño

### **1. ¿Por qué separar en Service Layer?**
- **SRP (Single Responsibility Principle)**: La vista solo se encarga de HTTP, el servicio de la lógica de negocio
- **Testabilidad**: Podemos probar la lógica de negocio sin necesidad de simular requests HTTP
- **Reutilización**: El servicio puede ser usado desde otras vistas, comandos de Django, tests, etc.

### **2. ¿Por qué usar Factory Pattern?**
- **DIP (Dependency Inversion Principle)**: El servicio depende de abstracciones, no de implementaciones concretas
- **Flexibilidad**: Podemos cambiar entre mocks y servicios reales solo modificando una variable de entorno
- **OCP (Open/Closed Principle)**: Podemos agregar nuevos tipos de notificadores sin modificar el código existente

### **3. ¿Por qué usar Builder Pattern?**
- **Construcción compleja**: La orden requiere múltiples pasos y validaciones
- **Inmutabilidad parcial**: Construimos el objeto hasta que esté completo antes de guardarlo
- **Validación centralizada**: Todas las validaciones están en el Builder
- **Fluent Interface**: Mejora la legibilidad del código

### **4. ¿Por qué aplicar Inyección de Dependencias?**
- **ISP (Interface Segregation Principle)**: Cada dependencia tiene una interfaz clara
- **Facilita testing**: Podemos inyectar mocks en las pruebas
- **Desacoplamiento**: El servicio no conoce las implementaciones concretas


