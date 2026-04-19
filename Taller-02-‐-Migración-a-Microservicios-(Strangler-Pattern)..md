# Migración a Microservicios — Strangler Pattern

## Contexto del Proyecto

CEFUSA E-Commerce es un monolito Django con arquitectura en 4 capas:
**Presentación → Aplicación → Dominio → Infraestructura**.

El Entregable 1 implementó los patrones **Builder** y **Factory** para crear órdenes
con procesamiento de pagos y notificaciones. El `OrderService.create_order()` ejecuta
8 pasos secuenciales (validación de stock → cálculo de descuentos → procesamiento de
pago → notificación al cliente), lo que lo convierte en el principal candidato para
ser estrangulado.

---

## Módulo Estrangulado: Procesamiento de Pagos

### Matriz de Decisión

| Módulo | Carga CPU/IO | Frecuencia Cambio | Acoplamiento BD | Decisión |
|---|---|---|---|---|
| **Customers** | Baja (CRUD simple) | Baja | Alto — FK en Orders | ✅ Mantener en Django |
| **Products / Inventory** | Media (consultas + stock) | Media | Alto — FK en OrderItem | ✅ Mantener en Django |
| **Orders / Payment** | **Alta** (8 pasos encadenados) | **Alta** (pasarelas, descuentos) | **Bajo** — Factory ya aislada | 🔴 **Estrangular → Flask** |

### Justificación Técnica

El módulo de pagos fue seleccionado por tres razones:

1. **Carga alta y bloqueante:** `OrderService` ejecuta validación de stock, cálculos
   monetarios, procesamiento de pago y envío de notificación en un solo hilo de Django.
   Bajo carga concurrente, esto genera latencia para todos los demás usuarios.

2. **Alta frecuencia de cambio:** La lógica de descuentos, pasarelas de pago y
   notificaciones cambia con frecuencia. Aislarla en Flask permite desplegar nuevas
   versiones sin reiniciar el monolito.

3. **Bajo acoplamiento con la BD:** `PaymentProcessorFactory` y `NotificationFactory`
   (del Entregable 1) ya estaban desacopladas de la base de datos. La extracción
   fue limpia: no se rompe ninguna FK ni migración.

---

## Arquitectura Nueva (Post-Strangler)

```mermaid
graph TD
    Cliente["🌐 Cliente (Browser / App)"]
    Nginx["⚙️ Nginx :80\nOrquestador de Tráfico"]
    Django["🐍 Django :8000\nMonolito Legacy\n/api/orders/  /admin/  /api/products/  /api/customers/"]
    Flask["🔥 Flask :5000\nPayment Microservice\n/api/v2/checkout/"]
    DB[("🗄️ SQLite\nBase de Datos")]
    Pago["💳 Cálculo de pago\n(sin acceso directo a BD Django)"]

    Cliente -->|"HTTP :80"| Nginx
    Nginx -->|"location /api/v2/ → proxy_pass"| Flask
    Nginx -->|"location / → proxy_pass"| Django
    Django --> DB
    Flask --> Pago
```

---

## Separación Técnica

### Antes del Strangler (Monolito puro)

```
POST /api/orders/checkout/
    → Django → CreateOrderView
    → OrderService.create_order() [8 pasos bloqueantes]
    → PaymentProcessorFactory.create().process_payment()
    → NotificationFactory.create().notify()
    → HTTP 201
```

### Después del Strangler

```
POST /api/orders/checkout/  → Nginx → Django (sin cambios, legacy intacto)

POST /api/v2/checkout/  → Nginx → Flask Payment Service
                                  → _process_payment(amount, discount_code)
                                  → transaction_id + total calculado
                                  → HTTP 200
```

---

## Configuración Nginx (Strangler Router)

```nginx
# nginx/nginx.conf — Corazón del Strangler Pattern

upstream django_backend { server 127.0.0.1:8000; }
upstream flask_backend  { server 127.0.0.1:5000; }

server {
    listen 80;

    # ── Microservicio Flask (NUEVO) ──────────────────────────
    location /api/v2/ {
        proxy_pass http://flask_backend;
    }

    # ── Monolito Django (LEGACY) — todo lo demás ─────────────
    location / {
        proxy_pass http://django_backend;
    }
}
```

Nginx es el punto de entrada recomendado para el esquema estrangulador en `:80`.
En desarrollo también se usan accesos directos a `:8000` (Django) y `:5000` (Flask)
para validaciones y depuración.

---

## Estructura de Archivos del Taller

```
CEFUSAE-Commerce/
├── CEFUSAECommerce/           ← Monolito Django (sin cambios)
├── flask_payment_service/     ← Microservicio nuevo (Persona 1)
│   ├── app.py                 ← Lógica de pagos extraída
│   ├── requirements.txt
│   └── test_app.py            ← Tests de integración (Persona 3)
├── nginx/
│   └── nginx.conf             ← Enrutador Strangler (Persona 2)
├── start.ps1                  ← Arranque local Django + Flask + Nginx + Frontend
├── stop.ps1                   ← Detención local de servicios
└── documentacion/
    └── wiki_migracion_microservicios.md  ← Este documento
```

---

## Impacto Esperado

| Métrica | Antes (Monolito) | Después (Strangler) |
|---|---|---|
| Escalabilidad de pagos | Ligada al monolito completo | Flask escala independientemente |
| Riesgo de cambios en pagos | Alto — afecta flujo completo en Django | Bajo — cambios aislados en Flask |
| Latencia bajo carga | Alta — hilo bloqueante | Baja — proceso aislado |
| Cobertura de tests | Tests integrados en Django | Suite aislada en `test_app.py` |
| Tiempo de respuesta | ~800ms (estimado) | ~200ms (estimado, Flask ligero) |

---

## Evidencia de Funcionamiento

### Flask — Health Check (directo al servicio)
```bash
GET http://localhost:5000/health
→ {"service": "flask-payment-service", "status": "ok"}
```

### Flask — Checkout (Strangler)
```bash
POST http://localhost/api/v2/checkout/
Body: {"amount": 120000, "discount_code": "SAVE10", "order_reference": "ORD-001"}
→ {
    "success": true,
    "transaction_id": "MOCK-482910",
    "subtotal": 120000,
    "discount_amount": 12000.0,
    "total": 108000.0,
    "processor": "mock"
  }
```

### Django — Productos (Legacy intacto)
```bash
GET http://localhost/api/products/
→ Lista de productos CEFUSA ✅ (Django responde sin cambios)
```

### Django — Checkout Legacy (sin romperse)
```bash
POST http://localhost/api/orders/checkout/
→ Sigue siendo atendido por Django (CreateOrderView) ✅
```

---

## Ejecución Local Actual

Arranque completo del entorno local:

```powershell
.\start.ps1
```

Esto inicia:
- Django en `http://localhost:8000`
- Flask en `http://localhost:5000`
- Nginx en `http://localhost`
- Frontend React/Vite

Detención de servicios:

```powershell
.\stop.ps1
```
