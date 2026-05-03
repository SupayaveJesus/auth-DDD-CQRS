# Multipagos Auth & Tenancy

Microservicio académico para el módulo **Auth & Tenancy** del SRS de Multipagos QR.

## Alcance del módulo

Este servicio resuelve:

- registro de usuarios
- login con JWT
- roles globales (`admin`, `provider`, `user`)
- gestión de empresas/tenants
- relación usuario ↔ empresa mediante memberships
- aislamiento multi-tenant para consultas protegidas

> Nota: el rol `public` del SRS se interpreta como **usuario anónimo/no autenticado**.

## Arquitectura

Se aplicó **DDD + CQRS** de forma pragmática:

- **Domain**: entidades, value objects, contratos de repositorio, excepciones
- **Application**: commands, queries, handlers, DTOs, políticas de acceso
- **Infrastructure**: ORM Django, repositorios concretos, JWT, password hasher, tenant resolver
- **Interfaces**: serializers, views, permissions, URLs

### Estructura principal

```text
auth_tenancy/
  domain/
  application/
  infrastructure/
  interfaces/api/
```

## Modelo funcional

### Roles globales

- `admin`: administración global de la plataforma
- `provider`: usuario proveedor afiliado a una o más empresas
- `user`: usuario normal

### Tenant / empresa

Una `Company` representa el tenant.

### Membership

Una `Membership` une un usuario con una empresa.

Campos relevantes:

- `user_id`
- `company_id`
- `company_role` (`provider`, `manager`, `operator`)
- `active`

## Regla multi-tenant

Las consultas protegidas con scope tenant requieren identificar la empresa por:

- header `X-Company-Id`
- o query param `company_id`

### Comportamiento

- `admin` puede ver todo
- `provider` solo puede acceder a empresas donde tenga membership activa
- si no existe acceso al tenant, la API responde **403**

## Endpoints

Base URL local:

```text
http://127.0.0.1:8000/api/auth/
```

### Auth

- `POST /register/`
- `POST /login/`
- `GET /me/`

### Usuarios

- `GET /users/`
- `GET /users/{id}/`
- `PATCH /users/{id}/global-role/`

Alias legacy compatible:

- `PATCH /users/{id}/role/`

### Empresas

- `GET /companies/`
- `POST /companies/`
- `GET /companies/{id}/`
- `PATCH /companies/{id}/`
- `PATCH /companies/{id}/status/`

### Memberships

- `GET /memberships/`
- `POST /memberships/`
- `PATCH /memberships/{id}/`

Alias legacy compatible:

- `GET/POST /user-companies/`

## Flujos de prueba en Postman

### 1. Registrar usuario

`POST /api/auth/register/`

```json
{
  "username": "jesus",
  "email": "jesus@test.com",
  "password": "123456"
}
```

### 2. Login

`POST /api/auth/login/`

```json
{
  "email": "jesus@test.com",
  "password": "123456"
}
```

Guardar el token `access` y usarlo como:

```text
Authorization: Bearer <token>
```

### 3. Obtener usuario autenticado

`GET /api/auth/me/`

### 4. Crear empresa (admin)

`POST /api/auth/companies/`

```json
{
  "name": "Cooperativa Centro",
  "nit": "2001",
  "fiscal_address": "Av. Principal 123",
  "logo_url": "https://example.com/logo.png"
}
```

### 5. Asignar usuario a empresa (admin)

`POST /api/auth/memberships/`

```json
{
  "user_id": 2,
  "company_id": 1,
  "company_role": "provider"
}
```

### 6. Consultar usuarios por tenant (provider)

`GET /api/auth/users/`

Headers:

```text
Authorization: Bearer <token>
X-Company-Id: 1
```

## Ejecución local

Por defecto el proyecto usa **SQLite** en local.

### Requisitos

- Python
- entorno virtual activo
- dependencias instaladas

### Comandos

```bash
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe manage.py migrate
.venv\Scripts\python.exe manage.py runserver
```

## Docker + PostgreSQL

### Archivos incluidos

- `Dockerfile`
- `docker-compose.yml`
- `entrypoint.sh`
- `.env.example`

### Levantar el proyecto

```bash
docker compose up --build
```

La app quedará en:

```text
http://127.0.0.1:8000/
```

## Datos demo

Se agregó un seed para pruebas académicas.

```bash
.venv\Scripts\python.exe manage.py seed_auth_tenancy
```

Usuarios creados:

- `admin@multipagos.dev / admin123`
- `provider@multipagos.dev / provider123`
- `user@multipagos.dev / user12345`

También crea 2 empresas y memberships de ejemplo.

## Validación realizada

Se verificó con:

- `manage.py check`
- `manage.py migrate`
- `manage.py test`
- `docker compose config`

## Notas para el equipo

- Las consultas tenant-scoped deben respetar `X-Company-Id`
- No usar acceso directo al ORM desde views
- Los casos de uso nuevos deben entrar por `application/commands`, `application/queries` y sus handlers
- Los repositorios concretos deben vivir en `infrastructure/persistence/repositories`
- Si se agrega otro microservicio, este módulo debe seguir siendo la fuente de verdad para identidad y tenancy
