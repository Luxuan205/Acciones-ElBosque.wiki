# Mockups del Sistema - Acciones ElBosque (AEB)

Bienvenido a la sección de maquetación y diseño de interfaces del sistema de Day Trading. Aquí encontrarás la distribución de las vistas principales agrupadas por sus respectivos módulos y los roles de usuario que interactúan con la plataforma.

## 📌 Roles Soportados en el Sistema
La plataforma cuenta con interfaces dedicadas para los siguientes perfiles identificados en el diseño:
* **Inversionista:** Acceso a portafolio, compra/venta de acciones y tableros de control.
* **Comisionista:** Gestión de operaciones asignadas y comisiones.
* **Administrador:** Control del sistema, usuarios y logs.
* **Representante Legal:** Auditoría de operaciones y cumplimiento.
* **Junta Directiva:** Reportes de alto nivel y analíticas agregadas.

---

## 🏗️ Módulo Principal: Gestión de Operaciones y Trading
Este apartado contiene los mockups base que componen las actividades transaccionales de la plataforma de cara al cliente final.

### 🔐 1. Registro, Login y Autenticación MFA
* **Descripción:** Interfaz simplificada para el registro de nuevos usuarios en un asistente de varios pasos. Se incorpora un cuadro de diálogo para la verificación forzada de 6 dígitos mediante factores de doble autenticación por correo y celular (Ref: RF-02).
* **Enlace al archivo:** [Ver HTML completo](https://github.com/user-attachments/files/26449756/acciones_elbosque_v2_completo.html)


### 📈 2. Dashboard del Inversionista
* **Descripción:** Vista principal para el rol `Inversionista`. Presenta tarjetas con el resumen de saldos extraídos de la plataforma Alpaca, el valor actual del portafolio del cliente y el listado de acciones en seguimiento en las bolsas NYSE y NASDAQ.
* **Características clave:**
    * Filtros dinámicos por sectores económicos.
    * Paneles para compra directa y rápida de acciones en mercado.

---

## 🧩 Módulos Adicionales y Flujos Faltantes
Este apartado reúne las pantallas y componentes enfocados en la seguridad operativa, planes comerciales y el ciclo de vida de las peticiones que se integran en el resto de los módulos.

* **Enlace al archivo:** [Ver HTML completo](https://github.com/user-attachments/files/26449740/aeb_modulos_faltantes.html)

### 🚦 1. Estados de Órdenes
Muestra de forma gráfica la lista de todas las órdenes registradas, representadas mediante etiquetas de colores específicos para que el operador logre diferenciar una transacción en cola, ejecutada, rechazada o en revisión.

### 🕒 2. Trazabilidad de Peticiones

Mockup basado en una línea de tiempo (*Timeline*) que devela el historial completo por el que atraviesa una orden. Permite auditar desde que el usuario genera la solicitud de compra o venta hasta el momento del asentamiento contable.

### 🛡️ 3. Autorización Doble (Flujos Críticos)
Interfaz de control y seguridad. Cuando se detectan movimientos inusuales, retiros de montos altos o cambios de estrategia no habituales, el sistema exige ingresar un PIN de seguridad extra de 4 dígitos para autorizar el paso del proceso.

### 💎 4. Suscripción Premium
Maquetación de la pasarela de venta de planes. Se reflejan cards de selección entre un plan Gratuito y un plan Premium con modalidades de cobro mensual o anual que desbloquean funciones avanzadas de Trading en la cuenta.

### 🚪 5. Cierre de Sesión Seguro
Caja de diálogo emergente orientada a la confirmación de la salida del sistema con borrado de cookies e instancias almacenadas en el navegador por seguridad.

---

## 🛠️ Instrucciones para Visualizar los Mockups
1. Puedes descargar los archivos `.html` adjuntos en este repositorio.
2. Ábrelos directamente en cualquier navegador moderno (Chrome, Firefox, Edge, Safari) para interactuar con las pestañas y la navegación simulada.