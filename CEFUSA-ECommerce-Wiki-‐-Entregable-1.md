# CEFUSA E-Commerce

CEFUSA E-Commerce es una API backend desarrollada con **Django y Django REST Framework** que simula el proceso de compra de una tienda online.

El sistema implementa una arquitectura por capas y utiliza patrones de diseño para construir órdenes de compra, validar productos y manejar clientes.

---

# Objetivo del Proyecto

Construir una API de e-commerce modular y escalable que permita:

- Gestión de productos
- Gestión de clientes
- Creación de órdenes
- Validación de stock
- Proceso de checkout

---

# Tecnologías Utilizadas

- Python 3
- Django
- Django REST Framework
- SQLite
- Git / GitHub

---

# Estructura del Proyecto
CEFUSA-E-Commerce <br>
│
├── products<br>
│
├── customers<br>
│
├── orders<br>
│
└── CEFUSAECommerce<br>
settings.py<br>
urls.py<br>

## Justificación de la Estructura de Carpetas

El proyecto está dividido en múltiples aplicaciones de Django para separar responsabilidades dentro del sistema.

Cada módulo representa un dominio específico del e-commerce.

### products
Encargado de la gestión de productos.

Responsabilidades:
- Información de productos
- Stock
- Validación de disponibilidad

Esto permite que en el futuro el sistema pueda evolucionar hacia un microservicio de catálogo.


### customers

Gestiona la información de los clientes.

Responsabilidades:
- Registro de clientes
- Recuperación de información de clientes
- Asociación de clientes con órdenes

Separar este módulo permite integrar autenticación o sistemas externos de identidad.


### orders

Contiene la lógica principal del proceso de compra.

Responsabilidades:
- Creación de órdenes
- Manejo de items
- Aplicación de descuentos
- Construcción de órdenes con Builder Pattern

Este módulo implementa la lógica central del sistema.

---

## CEFUSAECommerce (configuración del proyecto)

Contiene la configuración global de Django.

Incluye:
- settings.py
- urls.py
- configuración de apps

Esto centraliza la configuración del proyecto mientras cada app mantiene su propia lógica.

---

# Instalación

### 1. Clonar el repositorio
git clone https://github.com/usuario/CEFUSA-E-Commerce.git<br>
cd CEFUSA-E-Commerce

### 2. Crear entorno virtual
python3 -m venv venv<br>
source venv/bin/activate

### 3. Instalar dependencias
pip install django<br>
pip install djangorestframework<br>

### 4. Migraciones
python manage.py makemigrations<br>
python manage.py migrate<br>

### 5. Ejecutar servidor
python manage.py runserver

---

# Equipo

- Andres Velez — Models & Builder
- Sebastian Salazar — Services & Factories
- Nathalia Cardoza — Integration, Tests & Documentation

---

# Arquitectura del Sistema

El sistema está diseñado utilizando una arquitectura por capas para mejorar la organización del código y facilitar la escalabilidad.

<img width="520" height="437" alt="image" src="https://github.com/user-attachments/assets/9f600d07-0365-4a7b-aab9-cb903c7e2fa9" />

## Capas de la Arquitectura

### 1. Presentation Layer

Contiene las vistas y endpoints de la API.

Responsabilidades:

- Recibir requests HTTP
- Validar datos de entrada
- Llamar a los servicios de negocio
- Retornar respuestas JSON

Ejemplo:
orders/views.py


### 2. Service Layer

Contiene la lógica de negocio del sistema.

Responsabilidades:

- Validar disponibilidad de productos
- Manejar reglas de negocio
- Coordinar la creación de órdenes

Ejemplo:
orders/services/order_service.py


### 3. Domain Layer

Contiene los objetos y patrones de construcción del dominio.

Responsabilidades:

- Construcción de órdenes
- Aplicación de descuentos
- Manejo de items de orden

Ejemplo:
orders/domain/builders.py

### Ventajas de esta arquitectura

- Separación clara de responsabilidades
- Código más mantenible
- Fácil de escalar
- Permite agregar microservicios en el futuro

---
# Patrones de Diseño

El proyecto implementa dos patrones principales:

## 1. Builder Pattern

El Builder Pattern se utiliza para construir objetos complejos paso a paso.

En este proyecto se usa para construir una **orden de compra**.

Esto permite agregar productos, cliente, dirección y descuentos de manera controlada.


<img width="323" height="725" alt="image" src="https://github.com/user-attachments/assets/bcbdc8d3-d094-40d8-9a79-76008f521aa4" />


### Ventajas

- Construcción paso a paso
- Validación antes de crear la orden
- Código más legible


## 2. Factory Pattern

El Factory Pattern se utiliza para crear objetos sin exponer la lógica de creación.

En el sistema se usa para crear servicios.

Ejemplo:
ProductServiceFactory.create()

### Ventajas

- Desacopla la creación de objetos
- Facilita cambiar implementaciones
- Mejora la mantenibilidad


## Flujo de Checkout
<img width="730" height="513" alt="image" src="https://github.com/user-attachments/assets/d0a074e2-0896-49d7-8f78-5e48e45b014c" />


El proceso de checkout sigue el siguiente flujo:

1. Cliente envía request de checkout
2. Se valida la disponibilidad de productos (stock)
4. Se crea o recupera el cliente
5. Se construye la orden usando OrderBuilder
6. Se guardan los items de la orden
7. Se guardan datos en base de datos
8. Se retorna respuesta al cliente

---

## Diagrama de Secuencia

Cliente <br>
↓<br>
API Checkout Endpoint<br>
↓<br>
Product Service<br>
↓<br>
Customer Service<br>
↓<br>
Order Builder<br>
↓<br>
Database


## Explicación

El endpoint de checkout actúa como orquestador del proceso.

Coordina la validación de productos, la creación del cliente y la construcción de la orden.

# API Gateway

Aunque el sistema actualmente funciona como un monolito, su arquitectura está diseñada para evolucionar hacia una arquitectura basada en microservicios.

Cada módulo del sistema representa un dominio independiente:

- Products
- Customers
- Orders

Esto permite que en el futuro cada módulo pueda separarse en un servicio independiente.

---

# Arquitectura futura con API Gateway

<img width="520" height="362" alt="image" src="https://github.com/user-attachments/assets/5384478d-f68f-4d79-8d1c-f4d11dff23c7" />

En el futuro el sistema podría separarse en **microservicios**:

- Products Service
- Customers Service
- Orders Service

El **API Gateway centraliza**:

- routing
- autenticación
- control de tráfico
- seguridad
# API Endpoints

Base URL
http://localhost:8000/api/

---

## Products

### GET products<br>
GET /api/products/<br>
Response:<br>
[<br>
{
"id":1,<br>
"name":"Laptop",<br>
"price":1200,<br>
"stock":5<br>
}<br>
]

---

## Customers

### Create Customer<br>
POST /api/customers/<br>
Request:<br>
{<br>
"name":"Juan Perez",<br>
"email":"juan@example.com"<br>
}

---

## Orders

### Checkout
POST /api/orders/checkout/

Request:<br>
{<br>
"customer":{<br>
"name":"Juan Perez",<br>
"email":"juan@example.com"<br>
},<br>
"items":[<br>
{<br>
"product_name":"Laptop",<br>
"quantity":1,<br>
"price":1200<br>
}<br>
],<br>
"shipping_address":"Calle 123"<br>
}<br>

Response:<br>
{<br>
"order_id":10,<br>
"total":1200,<br>
"status":"created"<br>
}

---

## Tests

Los tests verifican:

- Flujo de checkout
- Validación de stock
- Construcción de órdenes con Builder Pattern