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
# Equipo

- Andres Velez — Models & Builder
- Sebastian Salazar — Services & Factories
- Nathalia Cardoza — Integration, Tests & Documentation

---


# Estructura del Proyecto

CEFUSA-E-Commerce/ <br>
├── CEFUSAECommerce/                # Backend Django<br>
│   ├── CEFUSAECommerce/            # Config global (settings, urls, admin_urls)<br>
│   ├── products/                   # Catálogo + variantes + inventario<br>
│   ├── customers/                  # Clientes<br>
│   ├── orders/                     # Checkout + órdenes + builder/factory<br>
│   └── manage.py<br>
├── frontend/                       # React + Vite<br>
└── documentacion/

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
source .venv/bin/activate

### 3. Instalar dependencias
pip install django<br>
pip install djangorestframework<br>

### 4. Migraciones
python manage.py makemigrations<br>
python manage.py migrate<br>

### 5. Ejecutar backend (servidor)
python manage.py runserver

### 5. Ejecutar frontend 
cd ../frontend <br>
npm install <br>
npm run dev

---
# Diagrama del modelo
<img width="800" alt="Observer Pattern State Flow-2026-03-06-095524" src="https://github.com/user-attachments/assets/5f6da1e6-1dd8-46c9-9032-88b99332fadc" />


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
orders/services.py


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


<img width="270" height="525" alt="image" src="https://github.com/user-attachments/assets/bcbdc8d3-d094-40d8-9a79-76008f521aa4" />


### Ventajas

- Construcción paso a paso
- Validación antes de crear la orden
- Código más legible


## 2. Factory Pattern

El Factory Pattern se utiliza para crear objetos sin exponer la lógica de creación.

En el sistema se usa para crear servicios.

<img width="400" height="531" alt="image" src="https://github.com/user-attachments/assets/05d9dff4-29a6-4605-8371-c5c4b6b6d41a" />

### Ventajas

- Desacopla la creación de objetos
- Facilita cambiar implementaciones
- Mejora la mantenibilidad


## Flujo de Checkout
<img width="670" height="513" alt="image" src="https://github.com/user-attachments/assets/d0a074e2-0896-49d7-8f78-5e48e45b014c" />


El proceso de checkout sigue el siguiente flujo:

1. Cliente envía request de checkout
2. Se valida la disponibilidad de productos (Inventory)
3. Se crea o actualiza cliente por email
4. Se construye la orden usando OrderBuilder
5. Se guardan los items de la orden
6. Se reserva stock de cada variante
7. Se notifica al cliente (si aplica)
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
GET /api/products/<br>
Lista productos activos con variantes e inventario.<br>

Response (ejemplo):<br>
<img width="356" height="431" alt="image" src="https://github.com/user-attachments/assets/3f271725-795b-4ead-89fe-931215f59456" /><br><br>

POST /api/products/check-stock/
Verifica disponibilidad de una variante.

Request:<br>
<img width="187" height="74" alt="image" src="https://github.com/user-attachments/assets/a410f8fc-67e4-4ddd-ac7a-751cb19a408f" />

Response:<br>
<img width="353" height="97" alt="image" src="https://github.com/user-attachments/assets/8677d637-9807-4d3d-b55c-25ada09b525a" />

---

## Customers
POST /api/customers/
Crea cliente.

Request:<br>
<img width="234" height="130" alt="image" src="https://github.com/user-attachments/assets/325ca6fb-3e8b-47e0-8eea-c1fd35e106e5" />

---

## Orders
POST /api/orders/checkout/
Crea orden de compra.

Request:<br>
<img width="263" height="295" alt="image" src="https://github.com/user-attachments/assets/689af251-c20a-4e99-b1d5-83ca2a9aadbc" />

Response (éxito):<br>
<img width="305" height="111" alt="image" src="https://github.com/user-attachments/assets/89058407-c106-4787-a7ed-73c2318c66f9" />

Response (stock insuficiente):<br>
<img width="326" height="129" alt="image" src="https://github.com/user-attachments/assets/9a5131c8-9691-43f0-be59-124e4b9dd5ea" />

---

## Tests

Los tests deben validar:

- Checkout con variant_id
- Validación de stock por Inventory
- Cálculo de subtotal/total con snapshots
- Construcción de órdenes con OrderBuilder