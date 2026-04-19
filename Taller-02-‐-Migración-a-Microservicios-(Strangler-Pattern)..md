# Migración a Microservicios (Strangler Pattern)

## Contexto

CEFUSA E-Commerce partió como monolito Django. El flujo de checkout concentraba
validación de stock, descuentos, pago y notificaciones dentro de `OrderService`,
por lo que fue el candidato principal para aplicar Strangler Pattern.

## Módulo Estrangulado: Pagos

### Matriz de Decisión

| Módulo | Carga CPU/IO | Frecuencia de cambio | Acoplamiento BD | Decisión |
|---|---|---|---|---|
| Customers | Baja | Baja | Alto (FK con órdenes) | Mantener en Django |
| Products / Inventory | Media | Media | Alto (FK con OrderItem) | Mantener en Django |
| Orders / Payment | Alta | Alta | Bajo (Factory desacoplada) | Estrangular a Flask |

### Justificación

1. El checkout era el flujo más sensible en latencia al ejecutar pasos secuenciales.
2. Reglas de pago y descuento cambian con frecuencia y conviene desplegarlas aisladas.
3. El pago ya estaba abstraído con Factory, facilitando extracción sin romper FK.

## Arquitectura Final

```mermaid
graph TD

    Docker[" Docker / docker-compose\nInfraestructura"]

    Postgres[(PostgreSQL :5432)]

    Docker --> Nginx
    Docker --> Django
    Docker --> Flask
    Docker --> Postgres

    Cliente[" Cliente (Browser / App)"]

    Nginx[" Nginx :80\nOrquestador de tráfico"]

    Django[" Django :8000\nMonolito Legacy"]
    Flask[" Flask :5000\n/api/v2/checkout/"]

    Orders[" OrderService\nCheckout + Validación + Stock"]
    Admin[" Admin API\n/api/admin/orders/"]
    Dashboard[" Dashboard API\n/api/admin/dashboard/"]

    %% Flujo del usuario (REAL)
    Cliente --> Nginx

    Nginx -->|/api/v2/*| Flask
    Nginx -->|/api/orders/* y /| Django

    %% Backend Django
    Django --> Orders
    Django --> Admin
    Django --> Dashboard

    %% Base de datos
    Django --> Postgres
    Orders --> Postgres
    Admin --> Postgres
    Dashboard --> Postgres
```

## Separación Técnica

### Legacy intacto

```text
POST /api/orders/checkout/ -> Django (CreateOrderView)
```

### Ruta estrangulada

```text
POST /api/v2/checkout/ -> Nginx -> Flask
```

El monolito no se elimina; se redirige progresivamente solo la funcionalidad elegida.

## Infraestructura Docker

Se implementó contenedorización completa con:

1. `Dockerfile` del monolito Django.
2. `flask_payment_service/Dockerfile` para microservicio de pagos.
3. `docker-compose.yml` con 4 servicios:
   - `db` (PostgreSQL)
   - `django_app`
   - `flask_payment`
   - `nginx`
4. `nginx/nginx.docker.conf` para ruteo por nombre de servicio dentro de la red Docker.

Snippet de enrutamiento (Docker):

```nginx
upstream django_backend { server django_app:8000; }
upstream flask_backend  { server flask_payment:5000; }

location /api/v2/ { proxy_pass http://flask_backend; }
location /        { proxy_pass http://django_backend; }
```

## Evidencia de Pruebas

### Microservicio Flask

```bash
python -m pytest flask_payment_service/test_app.py -q
```

Resultado validado: `16 passed`.

### Estado del stack Docker

```bash
docker compose ps
```

Resultado validado: servicios `db`, `django_app`, `flask_payment` y `nginx` activos
(DB y Flask en estado healthy).

### Validaciones HTTP ejecutadas

```bash
GET  http://localhost/api/products/
GET  http://localhost:8000/api/products/
POST http://localhost/api/orders/checkout/
POST http://localhost/api/v2/checkout/
GET  http://localhost:5000/health
```

Resultado validado: endpoints respondiendo HTTP 200 en rutas de productos, dashboard
admin y health del microservicio.

### Integración Frontend + Backend

El frontend se ejecuta fuera de Docker y se conecta al backend Dockerizado mediante
proxy de Vite hacia Nginx (`http://localhost`).

- Frontend: `http://localhost:3000`
- Proxy frontend: `/api/* -> http://localhost/*`
- Nginx enruta:
    - `/api/v2/* -> flask_payment`
    - resto de `/api/* -> django_app`

### Datos de prueba (seed)

Con el stack levantado se cargaron datos de prueba desde el contenedor Django:

```bash
docker compose exec django_app sh -lc "cd /app/CEFUSAECommerce ; python seed_products.py"
docker compose exec django_app sh -lc "cd /app/CEFUSAECommerce ; python seed_customers_orders.py"
```

Esto permitió validar el frontend con datos reales en catálogo, clientes y órdenes.

## Ejecución

### Opción local (scripts)

```powershell
.\start.ps1
.\stop.ps1
```

### Opción Docker

```bash
docker compose up --build
docker compose down
```

## Estado de cumplimiento (rúbrica)

| Componente | Estado |
|---|---|
| Matriz de decisión (3 módulos + justificación) | Cumplido |
| Microservicio Flask (JSON + errores 400 estructurados) | Cumplido |
| Infraestructura Docker (Django + Flask + BD + Nginx) | Cumplido |
| Bifurcación por Nginx (legacy vs estrangulado) | Cumplido |
| Documentación técnica con diagrama e impacto | Cumplido |
