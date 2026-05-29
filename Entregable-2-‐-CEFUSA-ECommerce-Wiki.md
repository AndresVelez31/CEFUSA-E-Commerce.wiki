# CEFUSA E-Commerce — Entregable 2: Migración a Microservicios, Integración y Resiliencia

CEFUSA E-Commerce evoluciona su arquitectura monolítica hacia un **ecosistema híbrido de microservicios** desplegado en AWS Academy. Se aplica el Strangler Pattern para extraer funcionalidades del monolito Django a microservicios Flask independientes, orquestados mediante Nginx como API Gateway.

---

# Objetivo del Proyecto

Evolucionar la arquitectura del Entregable 1 hacia un sistema híbrido y resiliente que permita:

- Migración progresiva de servicios a microservicios (Strangler Pattern)
- Orquestación de tráfico mediante API Gateway (Nginx)
- Integración con servicios externos vía Adapter Pattern (DIP)
- Comunicación asíncrona con Celery + Redis
- Soporte bilingüe (español/inglés) con gettext
- Despliegue en AWS EC2 con Docker Compose

---

# Tecnologías Utilizadas

- Python 3 / Django / Django REST Framework
- Flask 3 (microservicios)
- Nginx 1.27 (API Gateway)
- PostgreSQL 16 (Django legacy)
- SQLite (microservicios independientes)
- Redis 7 (Message Broker)
- Celery 5.4 (tareas asíncronas)
- Docker / Docker Compose
- AWS EC2 (Amazon Linux 2023)
- React + Vite (frontend)
- Git / GitHub

---

# Equipo

- Andrés Vélez — ms-customers + Settings + Configuración central + i18n
- Sebastián Salazar — ms-inventory + ms-cart + Celery + Redis + Docker Compose
- Nathalia Cardoza — ms-shipping + Adapter Pattern + Integrations + Nginx + Wiki + AWS

---

# Estructura del Proyecto

```
CEFUSA-E-Commerce/
├── CEFUSAECommerce/                    # Backend Django (orquestador)
│   ├── CEFUSAECommerce/                # Config global + celery.py + settings.py
│   ├── customers/
│   │   └── api/
│   ├── integrations/                   # App de integraciones
│   │   ├── api/
│   │   │   ├── init.py
│   │   │   └── views.py
│   │   ├── init.py
│   │   ├── apps.py
│   │   ├── services.py
│   │   ├── tests.py
│   │   ├── urls.py
│   │   └── views.py
│   ├── locale/                         # Traducciones es/en
│   │   ├── en/
│   │   └── es/
│   ├── orders/
│   │   ├── api/
│   │   │   ├── serializers.py
│   │   │   └── views.py
│   │   ├── domain/
│   │   │   └── builders.py
│   │   ├── infra/                      # Ya existía del E1
│   │   │   ├── adapters/               # Nuevo en E2
│   │   │   │   ├── init.py
│   │   │   │   ├── ally_service_adapter.py
│   │   │   │   ├── base.py
│   │   │   │   └── exchange_rate_adapter.py
│   │   │   ├── factories.py
│   │   │   ├── microservice_clients.py
│   │   │   ├── notifiers.py
│   │   │   └── payment.py
│   │   ├── tests/
│   │   │   ├── test_builder.py
│   │   │   ├── test_checkout.py
│   │   │   └── test_stock.py
│   │   ├── tasks.py
│   │   └── services.py
│   ├── products/
│   │   ├── api/
│   │   ├── domain/
│   │   │   └── builders.py
│   │   └── infra/
│   ├── db.sqlite3
│   ├── manage.py
│   ├── seed_customers_orders.py
│   └── seed_products.py
├── services/                           # Microservicios Flask
│   ├── flask_payment_service/          # ms-payment  :5000
│   ├── flask_inventory_service/        # ms-inventory :5001
│   ├── flask_cart_service/             # ms-cart      :5002
│   ├── flask_customers_service/        # ms-customers :5003
│   └── flask_shipping_service/         # ms-shipping  :5004
├── documentacion/
├── frontend/                           # React + Vite
├── nginx/
│   └── nginx.docker.conf               # API Gateway
├── docker-compose.yml
├── Dockerfile
└── requirements.txt
```

# Arquitectura General del Sistema

```mermaid
graph TD
    Cliente["🌐 Cliente React :3000"]
    Nginx["⚙️ Nginx :80\nAPI Gateway — AWS EC2"]
    Django["🐍 Django :8000\nOrquestador ligero"]
    Pay["🔥 ms-payment :5000"]
    Inv["🔥 ms-inventory :5001"]
    Cart["🔥 ms-cart :5002"]
    Cust["🔥 ms-customers :5003"]
    Ship["🔥 ms-shipping :5004"]
    Postgres[("🗄️ PostgreSQL :5432")]
    Redis["📮 Redis :6379\nMessage Broker"]
    Celery["⚡ Celery Worker\nTareas asíncronas"]

    Cliente -->|HTTP :80| Nginx
    Nginx -->|/api/v2/checkout/| Pay
    Nginx -->|/api/v2/products/ + /inventory/| Inv
    Nginx -->|/api/v2/cart/| Cart
    Nginx -->|/api/v2/customers/| Cust
    Nginx -->|/api/v2/shipping/| Ship
    Nginx -->|/api/* y /| Django

    Django --> Postgres
    Django --> Redis
    Redis --> Celery
```

---

# Patrones de Diseño

## 1. Strangler Pattern

Permite migrar el monolito progresivamente extrayendo dominios a microservicios independientes sin interrumpir el servicio. El monolito Django sigue respondiendo en `/api/` mientras los microservicios atienden `/api/v2/`.

```mermaid
graph LR
    subgraph "Entregable 1 — Monolito"
        M["🐍 Django\nProducts + Customers\n+ Orders + Payment"]
    end

    subgraph "Entregable 2 — Híbrido"
        D["🐍 Django\nOrquestador\n+ Orders"]
        P["🔥 ms-payment"]
        I["🔥 ms-inventory"]
        C["🔥 ms-cart"]
        Cu["🔥 ms-customers"]
        S["🔥 ms-shipping"]
    end

    M -->|"Strangler Pattern"| D
    M -->|"Extraído"| P
    M -->|"Extraído"| I
    M -->|"Extraído"| C
    M -->|"Extraído"| Cu
    M -->|"Extraído"| S
```

### Porcentaje migrado

| Microservicio | Métodos migrados |
|---|---|
| ms-payment | 2 |
| ms-inventory | 8 |
| ms-cart | 5 |
| ms-customers | 6 |
| ms-shipping | 3 |
| **Total migrado** | **24 / 34 = 76% ✅** |

Supera el 70% requerido para la exención del Parcial 02.

---

## 2. Adapter Pattern (DIP)

Implementado en `orders/infra/adapters/`. Permite consumir APIs externas sin acoplar el sistema a una implementación concreta. La clase `BaseCurrencyAdapter` define la interfaz; las implementaciones concretas pueden cambiarse sin tocar el resto del código.

```mermaid
graph TD
    Base["BaseCurrencyAdapter\n(interfaz abstracta)\norders/infra/adapters/base.py"]
    ExR["ExchangeRateAdapter\nexchange_rate_adapter.py"]
    Ally["AllyServiceAdapter\nally_service_adapter.py"]
    ExtAPI["🌐 api.exchangerate-api.com"]
    AllyAPI["🌐 Servicio del equipo aliado\n(URL en settings.ALLY_SERVICE_URL)"]
    View["integrations/api/views.py\n(consume solo la interfaz)"]

    Base --> ExR
    Base --> Ally
    ExR -->|HTTP GET| ExtAPI
    Ally -->|HTTP GET /api/public/stats/| AllyAPI
    View -->|DIP| Base
```

---

## 3. Builder Pattern (heredado del E1)

Se mantiene en `orders/domain/builders.py` y `products/domain/builders.py`. En E2 la notificación al final del checkout se despacha de forma asíncrona vía Celery en lugar de ejecutarse síncronamente.

---

## 4. Factory Pattern (heredado del E1)

Se mantiene en `orders/infra/factories.py`. Selecciona la implementación correcta de notificadores y procesadores de pago según el entorno (development / production).

---

# Microservicios

| Servicio | Puerto | Ruta v2 | Persistencia |
|---|---|---|---|
| ms-payment | 5000 | `/api/v2/checkout/` | Sin BD |
| ms-inventory | 5001 | `/api/v2/products/`, `/api/v2/inventory/` | SQLite |
| ms-cart | 5002 | `/api/v2/cart/` | Memoria |
| ms-customers | 5003 | `/api/v2/customers/` | SQLite |
| ms-shipping | 5004 | `/api/v2/shipping/` | Memoria |

Cada microservicio tiene su propio `Dockerfile`, `requirements.txt` y `test_app.py`.

## ms-shipping — Endpoints

| Endpoint | Método | Descripción |
|---|---|---|
| `/health` | GET | Health check |
| `/api/v2/shipping/` | POST | Crear envío para una orden |
| `/api/v2/shipping/<order_id>/` | GET | Consultar estado del envío |
| `/api/v2/shipping/<order_id>/status/` | PUT | Actualizar estado |

Estados válidos: `preparing` → `shipped` → `in_transit` → `delivered`

---

# API Gateway (Nginx)

```mermaid
graph TD
    Nginx["⚙️ Nginx :80"]
    Pay["ms-payment :5000"]
    Inv["ms-inventory :5001"]
    Cart["ms-cart :5002"]
    Cust["ms-customers :5003"]
    Ship["ms-shipping :5004"]
    Django["Django :8000"]

    Nginx -->|"/api/v2/checkout/"| Pay
    Nginx -->|"/api/v2/products/ + /inventory/"| Inv
    Nginx -->|"/api/v2/cart/"| Cart
    Nginx -->|"/api/v2/customers/"| Cust
    Nginx -->|"/api/v2/shipping/"| Ship
    Nginx -->|"/api/* y /"| Django
```

---

# Integraciones

```mermaid
sequenceDiagram
    participant Cliente
    participant Django
    participant ExchangeAdapter
    participant ExternalAPI
    participant AllyAdapter
    participant AllyService

    Cliente->>Django: GET /api/integrations/exchange-rate/?from=USD&to=COP
    Django->>ExchangeAdapter: get_exchange_rate("USD", "COP")
    ExchangeAdapter->>ExternalAPI: GET api.exchangerate-api.com/v4/latest/USD
    ExternalAPI-->>ExchangeAdapter: { rates: { COP: 4150.5 } }
    ExchangeAdapter-->>Django: 4150.5
    Django-->>Cliente: { from: USD, to: COP, rate: 4150.5 }

    Cliente->>Django: GET /api/integrations/ally/
    Django->>AllyAdapter: get_info()
    AllyAdapter->>AllyService: GET ALLY_SERVICE_URL/api/public/stats/
    AllyService-->>AllyAdapter: { service, version, stats }
    AllyAdapter-->>Django: { ally_name, ally_version, ally_stats }
    Django-->>Cliente: { ally_name, ally_version, ally_stats }
```

| Endpoint | Descripción |
|---|---|
| `GET /api/public/stats/` | Expone métricas del sistema para el equipo aliado |
| `GET /api/integrations/exchange-rate/?from=USD&to=COP` | Tasas de cambio vía Adapter (DIP) |
| `GET /api/integrations/ally/` | Consumo del servicio del equipo aliado |

---

# Comunicación Asíncrona — Celery + Redis

```mermaid
sequenceDiagram
    participant Cliente
    participant Django
    participant Redis
    participant Celery

    Cliente->>Django: POST /api/orders/checkout/
    Django->>Django: Validar + crear orden (OrderBuilder)
    Django->>Redis: send_order_notification.delay(email, order_id, total)
    Django-->>Cliente: 201 Created (respuesta inmediata)
    Redis->>Celery: Encolar tarea
    Celery->>Celery: Ejecutar notificación en background
```

| Tarea | Archivo | Descripción |
|---|---|---|
| `send_order_notification` | `orders/tasks.py` | Confirmación al cliente sin bloquear el checkout |
| `generate_sales_report` | `orders/tasks.py` | Reporte de ventas en background |

---

# Internacionalización (i18n)

Soporte bilingüe completo mediante `gettext`. Los archivos de traducción están en `CEFUSAECommerce/locale/`.

```python
from django.utils.translation import gettext as _

raise ValueError(_("Producto no encontrado"))
# Accept-Language: es  →  "Producto no encontrado"
# Accept-Language: en  →  "Product not found"
```

Apps cubiertas: `orders/`, `customers/`, `products/`

---

# Infraestructura — Docker Compose

10 servicios orquestados:

| Servicio | Imagen | Puerto |
|---|---|---|
| db | postgres:16-alpine | 5432 |
| redis | redis:7-alpine | 6379 |
| django_app | Dockerfile local | 8000 |
| celery_worker | Dockerfile local | — |
| flask_payment | Dockerfile local | 5000 |
| ms_inventory | Dockerfile local | 5001 |
| ms_cart | Dockerfile local | 5002 |
| ms_customers | Dockerfile local | 5003 |
| ms_shipping | Dockerfile local | 5004 |
| nginx | nginx:1.27-alpine | 80 |

---

# Flujo de Checkout Completo

```mermaid
sequenceDiagram
    participant Cliente
    participant Nginx
    participant Django
    participant OrderBuilder
    participant PostgreSQL
    participant Redis
    participant Celery

    Cliente->>Nginx: POST /api/orders/checkout/
    Nginx->>Django: proxy_pass :8000
    Django->>Django: Validar datos de entrada
    Django->>OrderBuilder: Construir orden paso a paso
    OrderBuilder->>PostgreSQL: Verificar stock (Inventory)
    OrderBuilder->>PostgreSQL: Reservar stock
    OrderBuilder-->>Django: Orden construida
    Django->>PostgreSQL: INSERT order + order_items
    Django->>Redis: send_order_notification.delay()
    Django-->>Nginx: 201 Created
    Nginx-->>Cliente: { success, order_id, tracking }
    Redis->>Celery: Encolar tarea
    Celery-->>Cliente: Email de confirmación (async)
```

---

# Despliegue en AWS EC2

```mermaid
graph TD
    Internet["🌐 Internet"]
    EC2["☁️ AWS EC2\nAmazon Linux 2023 — t2.micro\nIP Elástica — Puerto 80 abierto"]
    Compose["🐳 Docker Compose\n10 servicios"]
    Nginx2["⚙️ Nginx"]
    Services["🔥 5 Microservicios Flask\n(en services/)"]
    DjangoAWS["🐍 Django + Celery Worker"]
    DBAWS[("🗄️ PostgreSQL + Redis")]

    Internet -->|HTTP :80| EC2
    EC2 --> Compose
    Compose --> Nginx2
    Nginx2 --> Services
    Nginx2 --> DjangoAWS
    DjangoAWS --> DBAWS
```

```bash
# En la instancia EC2:
sudo dnf install git docker -y
sudo service docker start
sudo usermod -a -G docker ec2-user
exit  # reconectar para aplicar permisos
git clone https://github.com/AndresVelez31/CEFUSA-E-Commerce.git
cd CEFUSA-E-Commerce
docker compose up --build -d
```

---

# API Endpoints Completos

## v1 — Django legacy
```
GET/POST  /api/products/
GET/POST  /api/customers/
POST      /api/orders/checkout/
```

## v2 — Microservicios (vía Nginx)
```
GET/POST  /api/v2/products/
POST      /api/v2/inventory/check-stock/
POST      /api/v2/inventory/reserve/
GET       /api/v2/cart/<cart_id>/
POST      /api/v2/cart/<cart_id>/items/
PUT/DEL   /api/v2/cart/<cart_id>/items/<variant_id>/
DEL       /api/v2/cart/<cart_id>/
GET/POST  /api/v2/customers/
GET/PUT/DEL /api/v2/customers/<id>/
POST      /api/v2/checkout/
POST      /api/v2/shipping/
GET       /api/v2/shipping/<order_id>/
PUT       /api/v2/shipping/<order_id>/status/
```

## Integraciones
```
GET  /api/public/stats/
GET  /api/integrations/exchange-rate/?from=USD&to=COP
GET  /api/integrations/ally/
GET  /nginx-health
```
---

# Tests

## Microservicios Flask
```bash
cd services/flask_shipping_service   && python -m pytest test_app.py -v
cd services/flask_inventory_service  && python -m pytest test_app.py -v
cd services/flask_cart_service       && python -m pytest test_app.py -v
cd services/flask_customers_service  && python -m pytest test_app.py -v
cd services/flask_payment_service    && python -m pytest test_app.py -v
```

## Django
```bash
cd CEFUSAECommerce
python manage.py test orders.tests
python manage.py test integrations
```

---

# Ejecución Local (Docker)

```bash
docker compose up --build
```

Seeds:
```bash
docker compose exec ms_inventory python seed_products.py
docker compose exec django_app sh -lc "cd /app/CEFUSAECommerce && python seed_customers_orders.py"
```