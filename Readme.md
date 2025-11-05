# PrimeraActividad

Aplicación Android nativa desarrollada en Kotlin utilizando Android Studio y layouts XML.

---

## Descripción general

Esta aplicación está compuesta por tres pantallas que permiten navegar entre sí mediante Intents explícitos.  
El objetivo es mostrar información personal simulada y permitir el envío de un formulario de contacto con validaciones.

---

## Estructura de la aplicación

### 1. MainActivity
- Muestra el título de la app y un logo.
- Contiene un botón que lleva a la pantalla de presentación.
- Layout: activity_main.xml

### 2. PresentacionActivity
- Muestra datos personales simulados:
    - Nombre
    - Edad
    - Breve descripción
- Contiene un botón para ir al formulario de contacto.
- Layout: activity_presentacion.xml

### 3. FormularioActivity
- Contiene campos de entrada (EditText) para:
    - Nombre
    - Correo electrónico
    - Mensaje
- Incluye un botón Enviar que:
    - Valida los datos.
    - Muestra los resultados en un TextView y un Toast.
- Layout: activity_formulario.xml

---

## Navegación entre pantallas

- Se utilizan Intents explícitos para pasar de una pantalla a otra:
    - MainActivity → PresentacionActivity
    - PresentacionActivity → FormularioActivity

---

## Validaciones implementadas

- No se permite enviar si algún campo está vacío.
- Se valida el formato del correo electrónico con Patterns.EMAIL_ADDRESS.
- Si hay un error, se muestra un Toast indicando el problema.
- Si todo está correcto, se muestra un mensaje de confirmación con los datos introducidos.

---

## Diseño y estilo

- Uso de ConstraintLayout en todas las pantallas.
- Archivo styles.xml con colores y tipografía definida (sans-serif).
- Icono de app personalizado (creado desde Image Asset Studio).
- Diseño sencillo, limpio y centrado en la funcionalidad.

---

## Tecnologías utilizadas

- Lenguaje: Kotlin
- Entorno: Android Studio
- Versión mínima de SDK: API 24 (Android 7.0)
- Layout: XML
- Compatibilidad: modo claro y oscuro automático

---

## Pasos para ejecutar el proyecto

1. Clonar o descargar el repositorio.
2. Abrir el proyecto en Android Studio.
3. Esperar a que gradle termine de sincronizarse.
4. Ejecutar con el botón ▶️ en un emulador o dispositivo físico.

---

## Capturas de pantalla

Añadir aquí las capturas de las tres pantallas principales después de ejecutar la app:

1. Pantalla principal (MainActivity)
2. Pantalla de presentación (PresentacionActivity)
3. Pantalla de formulario (FormularioActivity)

---

## Autor

- Nombre: [Tu nombre aquí]
- Curso: [Por ejemplo: 1º DAM / Desarrollo de Aplicaciones Multiplataforma]
- Fecha: Octubre 2025
