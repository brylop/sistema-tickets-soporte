# 🎫 Sistema de Gestión Integral de Tickets (Soporte)

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white)
![Composer](https://img.shields.io/badge/Composer-deps-885630?logo=composer&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white)
![Licencia](https://img.shields.io/badge/Licencia-MIT-green)

Mesa de ayuda (**Helpdesk**) para la gestión integral de tickets de soporte: registro de
casos, asignación a agentes, comentarios, adjuntos y control por roles. Construido en
**PHP** con dependencias gestionadas por **Composer** y base de datos **MySQL**.

## ✨ Características

- **Gestión de tickets** — creación y seguimiento de casos de soporte.
- **Tipos de caso** — clasificación de los tickets por tipo.
- **Asignación a agentes** — derivación de tickets al personal de soporte.
- **Clientes** — registro de los clientes que generan los tickets.
- **Comentarios** — hilo de comentarios por ticket.
- **Archivos adjuntos** — soporte para adjuntar archivos a los casos.
- **Roles y usuarios** — autenticación y control de acceso por roles.

## 🛠️ Tecnologías

- **Backend:** PHP + Composer
- **Base de datos:** MySQL / MariaDB
- **Frontend:** HTML, CSS, JavaScript
- **Entorno de desarrollo:** Laragon / Apache

## 📋 Requisitos

- PHP 8.0 o superior
- Composer
- MySQL 8.x o MariaDB

## 🚀 Instalación

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/brylop/sistema-tickets-soporte.git
   cd sistema-tickets-soporte
   ```

2. **Instalar dependencias**
   ```bash
   composer install
   ```

3. **Crear e importar la base de datos**
   - Crea la base de datos e importa [`soporte_db.sql`](soporte_db.sql).

4. **Configurar la conexión**
   - Ajusta la configuración en `config/` con tus credenciales de MySQL.

5. **Levantar el proyecto**
   - Coloca la carpeta en el directorio web (el punto de entrada está en `public/`).

## 🔑 Credenciales de demostración

| Usuario            | Contraseña   |
|--------------------|--------------|
| `admin@correo.com` | `Xvito2013$` |

> Credenciales correspondientes a los datos de ejemplo. Cámbialas antes de cualquier uso real.

## 📂 Estructura del proyecto

```
sistema_soporte/
├── config/        # Configuración de conexión
├── database/      # Scripts/recursos de base de datos
├── includes/      # Componentes e includes
├── public/        # Punto de entrada público
├── uploads/       # Archivos adjuntos
└── soporte_db.sql # Esquema y datos de ejemplo
```

## 📸 Capturas

_Próximamente._

## 👤 Autor

**Brayan Lopez** — [github.com/brylop](https://github.com/brylop)

## 📄 Licencia

Distribuido bajo la licencia **MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
