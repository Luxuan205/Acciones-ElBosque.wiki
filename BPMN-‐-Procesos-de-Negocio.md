# 📊 Diagramas de Procesos de Negocio (BPMN)

Bienvenido a la sección de procesos de negocio. Aquí se documentan todos los flujos que rigen las operaciones de la plataforma, divididos por su dominio de negocio.

---

## 🚀 1. Ciclo de Vida del Usuario y Acceso
*Procesos relacionados con la entrada de usuarios al sistema, validaciones y configuración de su cuenta.*

| Proceso | Descripción | Recurso |
| :--- | :--- | :---: |
| **👤 Registro de Usuarios** | Flujo inicial para la creación de credenciales y validación básica de identidad. | [📄 Ver PDF](https://github.com/user-attachments/files/26129165/Registro.de.Usuarios.pdf) |
| **🏁 Registro Onboarding** | Proceso detallado de bienvenida, configuración inicial y tutoriales para nuevos usuarios. | [📄 Ver PDF](https://github.com/user-attachments/files/26129161/Registro.Onboarding.pdf) |
| **⚙️ Gestión de Perfil** | Flujos para la actualización de datos personales, seguridad y preferencias del usuario. | [📄 Ver PDF](https://github.com/user-attachments/files/26129145/Gestión.De.Perfil.pdf) |

---

## 📈 2. Operaciones Core y Trading
*Flujos principales que representan el núcleo transaccional y operativo del negocio.*

| Proceso | Descripción | Recurso |
| :--- | :--- | :---: |
| **🛒 Market Order** | Flujo completo de ejecución de órdenes de mercado, desde la solicitud hasta la confirmación de la orden. | [📄 Ver PDF](https://github.com/user-attachments/files/26129140/Market.Order.pdf) |
| **💼 Gestión de Portafolio** | Administración de activos, cálculo de rendimientos y visualización de posiciones del usuario. | [📄 Ver PDF](https://github.com/user-attachments/files/26129141/Gestión.Portafolio.pdf) |
| **🕒 Administración de Horarios** | Control y lógica de las ventanas de tiempo operativas para el mercado y las transacciones. | [📄 Ver PDF](https://github.com/user-attachments/files/26129144/Administración.De.Horarios.pdf) |

---

## 🛡️ 3. Control, Cumplimiento y Monitoreo
*Procesos de soporte orientados a la seguridad, regulación y vigilancia del mercado.*

| Proceso | Descripción | Recurso |
| :--- | :--- | :---: |
| **⚖️ Cumplimiento Normativo** | Validaciones legales, políticas KYC/AML y auditoría de las operaciones de los usuarios. | [📄 Ver PDF](https://github.com/user-attachments/files/26129167/Cumplimiento.Normativo.pdf) |
| **🖥️ Monitoreo de Bolsa** | Vigilancia activa de los movimientos del mercado, alertas y sincronización de datos en tiempo real. | [📄 Ver PDF](https://github.com/user-attachments/files/26129175/Monitoreo.de.Bolsa.pdf) |

---

## 💡 ¿Cómo leer estos diagramas?
1. Los diagramas están modelados bajo el estándar **BPMN 2.0**.
2. Los carriles (*lanes*) representan los roles o sistemas involucrados en cada paso.
3. Para proponer cambios en alguno de estos flujos, por favor abre un *Issue* con la etiqueta `refactor-proceso` detallando el diagrama afectado.
