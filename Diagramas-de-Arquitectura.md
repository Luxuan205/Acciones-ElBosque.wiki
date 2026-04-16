# 📚 Documentación de Arquitectura y Modelado

Bienvenido a la sección de arquitectura de nuestro proyecto. Aquí encontrarás la representación visual del sistema utilizando el estándar **UML** para el diseño detallado y el modelo **C4** para la arquitectura de software.

---

## 🏗️ Modelo C4 (Arquitectura del Sistema)
El modelo C4 nos permite abstraer la arquitectura en diferentes niveles de detalle, ideal tanto para negocio como para desarrolladores.

### Nivel 1: Diagrama de Contexto
Muestra el sistema en su totalidad y cómo interactúa con los usuarios y otros sistemas externos.
* 🔗 [Ver Página Detallada del Contexto](https://github.com/user-attachments/files/26491129/Diagrama.de.contexto.-.Page.1.pdf)


### Nivel 2: Diagrama de Contenedores
Desglosa el sistema en contenedores (aplicaciones web, móviles, bases de datos, etc.).
* 🔗 [Ver Página Detallada de Contenedores]
### Nivel 3: Diagrama de Componentes
Muestra las partes internas de los contenedores y cómo interactúan entre sí.
* 🔗 [Ver Página Detallada de Componentes]

---

## 📊 Diagramas UML
Modelado estándar para especificar, visualizar y documentar los artefactos del sistema.

### ❒ Diagrama de Despliegue
Representación de arquitectura física de un sistema de software.
* 🔗 [Ver Diagrama de Despliegue](https://github.com/user-attachments/files/26772380/Diagrama.en.blanco.-.Pagina.1.3.pdf)


#### Rendimiento
*Introduce Concurrency (Vista de Concurrencia)*
<img alt="Diagrama en blanco - Página 1 (30)" src="https://github.com/user-attachments/assets/8d7174b3-52af-4d0e-a2e7-acc7cd5e22cb" />

*Maintain Multiple Copies of Data*
<img alt="Diagrama en blanco - Página 1 (44)" src="https://github.com/user-attachments/assets/52367ed3-3d3d-47fd-9886-1b1cee6d0668" />

#### Disponibilidad

*Active Redundancy*
<img alt="Diagrama en blanco - Página 1 (36)" src="https://github.com/user-attachments/assets/7fa26bd8-12da-4cf1-ace3-acc2ed8b8cfd" />



### 🔌Diagrama de Componentes UML
Representación de los componentes de un sistema y la lógica de interacción entre estos.
* 🔗 [Ver Diagrama de Componentes](https://github.com/user-attachments/files/26772401/Diagrama.en.blanco.-.Pagina.1.4.pdf)


#### Rendimiento

*Bound Execution Time con Circuit Breaker*
<img alt="Diagrama en blanco - Página 1 (28)" src="https://github.com/user-attachments/assets/4caee896-7e5e-449d-8b16-25f640b32b16" />


*Schedule Resources (FIFO de mercado)*
<img alt="Diagrama en blanco - Página 1 (32)" src="https://github.com/user-attachments/assets/64b42e51-2722-40cf-a7ab-1eafdee54c39" />

#### Disponibilidad

*Heartbeat*
<img alt="Diagrama en blanco - Página 1 (33)" src="https://github.com/user-attachments/assets/2ede12cf-585b-4720-904a-26a0462f1983" />

*Condition Monitoring con Monitoreo de Logs*
<img alt="Diagrama en blanco - Página 1 (35)" src="https://github.com/user-attachments/assets/4d402b81-5afd-4c77-8a90-344446ae21af" />


#### Seguridad

*Encrypt Data*
<img alt="Diagrama en blanco - Página 1 (37)" src="https://github.com/user-attachments/assets/1abde9d1-74dd-4efe-adb6-41a07d872ade" />

*Detect Intrusion & Audit Trail*
<img alt="Diagrama en blanco - Página 1 (39)" src="https://github.com/user-attachments/assets/796c513a-328c-491d-8628-ce7515c3c852" />

#### Mantenibilidad

*Use An Intermediary*
<img alt="Diagrama en blanco - Página 1 (41)" src="https://github.com/user-attachments/assets/4266e66c-76f7-4966-b196-39a5bf1523bf" />

#### Interoperabilidad

*Discover Service & Tailor Interface*

<img  alt="Diagrama en blanco - Página 1 (43)" src="https://github.com/user-attachments/assets/4e511d8d-6fb5-4069-9983-0b79047d2ab6" />



### 👤 Diagramas de Casos de Uso
Representación de las funciones del sistema y los actores que interactúan con él.
* 🔗 [Ver Casos de Uso](https://github.com/Luxuan205/Acciones-ElBosque/wiki/Diagrama-de-Casos-de-Uso)

### 🧩 Diagrama de Clases
Estructura estática del sistema mostrando las clases, sus atributos, métodos y las relaciones entre ellas.
* 🔗 [Ver Diagrama de Clases]

### 🔄 Diagrama de Secuencia
Muestra la interacción entre objetos en un orden secuencial de tiempo.
* 🔗 [Ver Diagrama de Secuencia]

---
## 🗄️ Modelos de Datos
Muestran la manera en la cual se organizan y relacionan los datos en las bases de datos.

### MER
Modela las entidades de un sistema y sus relaciones.
* 🔗 [Ver Modelo Entidad Relacion]

### MR
Modela las tablas de una base de datos y las relaciones existentes entre estas.
* 🔗 [Ver Modelo Relacional]
