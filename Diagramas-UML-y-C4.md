# 📚 Documentación de Arquitectura y Modelado

Bienvenido a la sección de arquitectura de nuestro proyecto. Aquí encontrarás la representación visual del sistema utilizando el estándar **UML** para el diseño detallado y el modelo **C4** para la arquitectura de software.

---

## 🏗️ Modelo C4 (Arquitectura del Sistema)
El modelo C4 nos permite abstraer la arquitectura en diferentes niveles de detalle, ideal tanto para negocio como para desarrolladores.

### Nivel 1: Diagrama de Contexto
Muestra el sistema en su totalidad y cómo interactúa con los usuarios y otros sistemas externos.
* 🔗 [Ver Página Detallada del Contexto](./C4-Contexto)

### Nivel 2: Diagrama de Contenedores
Desglosa el sistema en contenedores (aplicaciones web, móviles, bases de datos, etc.).
* 🔗 [Ver Página Detallada de Contenedores](./C4-Contenedores)

### Nivel 3: Diagrama de Componentes
Muestra las partes internas de los contenedores y cómo interactúan entre sí.
* 🔗 [Ver Página Detallada de Componentes](./C4-Componentes)

---

## 📊 Diagramas UML (Diseño Detallado)
Modelado estándar para especificar, visualizar y documentar los artefactos del sistema.

### 👤 Diagramas de Casos de Uso
Representación de las funciones del sistema y los actores que interactúan con él.
* 🔗 [Ver Casos de Uso](./UML-Casos-De-Uso)

### 🧩 Diagrama de Clases
Estructura estática del sistema mostrando las clases, sus atributos, métodos y las relaciones entre ellas.
* 🔗 [Ver Diagrama de Clases](./UML-Clases)

### 🔄 Diagrama de Secuencia
Muestra la interacción entre objetos en un orden secuencial de tiempo.
* 🔗 [Ver Diagrama de Secuencia](./UML-Secuencia)

---

## 🛠️ Ejemplos de Renderizado (Mermaid.js)
*Tip: Puedes usar el siguiente código directamente en tus páginas de la Wiki para que GitHub dibuje los diagramas automáticamente.*

### Ejemplo de C4 (Contexto simplificado)
```mermaid
graph TD
    User([Usuario/Cliente]) -->|Usa| System[Nuestro Sistema de Software]
    System -->|Envía notificaciones| EmailSys[Sistema de Correo Externo]
    
    style System fill:#1168bd,stroke:#0b4884,color:#fff
    style EmailSys fill:#666,stroke:#333,color:#fff