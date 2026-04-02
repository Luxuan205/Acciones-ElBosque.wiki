# 🗺️ Diagrama de Casos de Uso - Sistema Acciones El Bosque

Esta página contiene la representación de los actores y sus interacciones con el sistema, detallando las funcionalidades disponibles para cada rol.

---

## 🔗 Diagrama Interactivo
Puedes visualizar, hacer zoom y explorar el diagrama completo directamente en la herramienta de diseño:
* 👉 **[Ver Diagrama Interactivo en Lucidchart](https://lucid.app/lucidchart/1c1932b3-a04a-4a79-ac8f-61d2a0b157b1/edit?viewport_loc=-4578%2C-2944%2C13468%2C6873%2C0_0&invitationId=inv_dff5c09a-8ac4-419b-a877-7aa900caef77)**

## 🔗 Diagrama en Archivo PDF
También puedes descargar el diagrama de casos de uso directamente del sisguiente enlace.
**[👉 Descargar Archivo](https://github.com/user-attachments/files/26441342/Diagrama.en.blanco.-.Pagina.1.pdf)**

---

## 👥 Actores del Sistema
El ecosistema está compuesto por los siguientes roles que interactúan con la plataforma:

* **Inversionista:** Usuario principal enfocado en la consulta de mercado, gestión de portafolio y transacciones.
* **Comisionista:** Encargado de la intermediación y revisión de operaciones.
* **Responsable del Área Legal:** Enfocado en la vigilancia, cumplimiento normativo y auditoría.
* **Administrador del Sistema:** Responsable del soporte técnico, configuración global y gestión de usuarios.
* **Miembro de la Junta Directiva:** Rol de consulta estratégica para reportes y rendimiento.

---

## ⚙️ Casos de Uso por Módulos

### 🛒 1. Operaciones y Mercado (Trading)
Funcionalidades dedicadas a la compra, venta y visualización de activos.
* **Generar Orden de Mercado:** Permite solicitar una operación en el sistema.
* **Comprar Acciones:** Flujo de adquisición (extiende de la generación de la orden).
* **Consultar Órdenes de Mercado / Historial:** Seguimiento de las solicitudes de inversión.
* **Consultar Información de Mercado / Mercados:** Acceso a datos financieros (incluye la consulta general de mercados).

### 👤 2. Gestión de Usuario y Cuenta
Operaciones básicas de acceso y personalización para los clientes.
* **Registrarse en el Sistema:** Creación de nuevas cuentas.
* **Iniciar Sesión / Cerrar Sesión:** Gestión de autenticación y seguridad en la plataforma.
* **Consultar Portafolio:** Visualización del estado actual de las inversiones.
* **Gestionar Watchlist:** Configuración de listas de seguimiento de activos favoritos.
* **Configurar Notificaciones:** Gestión de alertas y avisos del sistema.
* **Obtener Suscripción Premium:** Proceso de mejora de cuenta para acceder a mejores características.

### 🛡️ 3. Auditoría y Cumplimiento
Procesos orientados a mantener la plataforma dentro del marco legal y seguro.
* **Recibir Alertas de Cumplimiento:** Notificaciones automáticas ante eventos inusuales.
* **Consultar Registro de Auditoría:** Permite al área legal inspeccionar las acciones del sistema.
* **Filtrar Registros de Auditoría:** Sub-función para acotar búsquedas de control.

### 💻 4. Administración y Reportes
Herramientas exclusivas para la gestión de la plataforma y toma de decisiones.
* **Ver Dashboard Administrativo:** Panel centralizado de métricas e indicadores.
* **Gestionar Usuarios del Sistema:** Alta, baja y modificación de cuentas.
* **Ver Estado de Mercados / Configurar Mercados:** Control operativo de las bolsas y sus parámetros.
* **Configurar Parámetros Globales:** Ajustes técnicos generales de la aplicación.
* **Generar Reportes / Consultar Rendimiento:** Extracción de datos para análisis estratégicos.

---

## 📌 Convenciones del Diagrama
* `<<include>>`: Relación que indica que un caso de uso es obligatorio para la ejecución de otro (ej. Consultar Información requiere Consultar Mercados).
* `<<extend>>`: Relación que indica un flujo opcional o condicional que añade pasos al caso de uso base.
