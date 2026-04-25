# node-core-inventory-pro
# Backend Core: Sistema de Gestión e Inventario (Node.js)

Este repositorio contiene la estructura base y la lógica de negocio para un sistema de gestión de inventario de alto rendimiento, implementando tecnologías de demanda actual y procesos de optimización de datos.

## 🛠 Stack Tecnológico
- **Runtime:** Node.js (v20+)
- **Framework:** Express.js
- **Base de Datos:** PostgreSQL
- **Caché/Estado:** Redis
- **Tiempo Real:** Socket.io
- **Seguridad:** JWT (JSON Web Tokens) & Argon2

## 🚀 Características Principales
- **Capa de Caché:** Implementación de Redis para reducir la latencia en lecturas recurrentes.
- **Notificaciones Push:** Actualización automática de la UI mediante WebSockets al detectar cambios en el stock.
- **Arquitectura Limpia:** Separación de responsabilidades en Controladores, Servicios y Middlewares.
- **Seguridad:** Gestión de sesiones mediante HttpOnly Cookies y validación de esquemas.

## 📋 Requisitos Previos
- Node.js instalado.
- Instancia de PostgreSQL activa.
- Instancia de Redis activa.

## 🔧 Configuración Inicial

1. **Instalación de dependencias:**
   ```bash
   npm install
