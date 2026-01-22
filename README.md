# 📡 Consumo de APIs en JavaScript

## 📌 Introducción
El consumo de APIs es una práctica fundamental en el desarrollo web moderno. Permite que una aplicación obtenga datos dinámicos desde servicios externos, como información del clima, usuarios, imágenes o animaciones.  

En JavaScript, este proceso se realiza comúnmente de forma **asíncrona**, ya que las peticiones a servidores externos toman tiempo y no deben bloquear la ejecución del programa.

En este documento se explican los conceptos clave para consumir una API en JavaScript y se presenta un proyecto sencillo como ejemplo práctico.

---

## 🔁 Funciones síncronas (sync)
Las funciones síncronas se ejecutan **en orden**, una después de la otra.  
Cada instrucción debe terminar antes de que la siguiente comience.

### Características principales
- Bloquean la ejecución del programa.
- Son simples de entender.
- No son adecuadas para operaciones lentas como peticiones a servidores.

### Ejemplos de uso
- Cálculos matemáticos
- Manipulación de variables
- Validaciones simples

---

## ⏳ Funciones asíncronas (async)
Las funciones asíncronas permiten ejecutar tareas que toman tiempo **sin detener el resto del programa**.  

En JavaScript, se utilizan principalmente para:
- Consumir APIs
- Leer archivos
- Trabajar con temporizadores

Una función asíncrona se declara usando la palabra clave `async`.

### Ventajas
- No bloquean la interfaz del usuario.
- Mejoran la experiencia de uso.
- Son ideales para peticiones HTTP.

---

## ⏸️ `await`
`await` se usa **dentro de funciones async** y permite “esperar” el resultado de una operación asíncrona antes de continuar.

Aunque internamente sigue siendo asíncrono, el código se lee como si fuera síncrono, lo que mejora la claridad.

### Beneficios
- Código más legible
- Menos anidaciones
- Flujo del programa más claro

---

## 🔑 API Key
Una **API Key** es una clave única que identifica a quien consume una API.

### ¿Para qué sirve?
- Controlar el acceso a la API
- Medir el uso del servicio
- Evitar abusos

En muchas APIs, la API Key se envía como parte de la URL o en los headers de la petición.

⚠️ **Nota:**  
En proyectos reales, la API Key **no debe exponerse en el frontend**. En este proyecto se utiliza de forma visible solo con fines educativos.

---

## 🌐 `fetch` (método GET)
`fetch` es una función nativa de JavaScript que permite realizar peticiones HTTP.

En este proyecto se utiliza únicamente el método **GET**, que sirve para obtener información desde un servidor.

### Características de `fetch`
- Retorna una promesa
- Funciona muy bien con `async/await`
- Permite consumir APIs de forma sencilla

### Flujo general
1. Se realiza la petición con `fetch`
2. Se recibe la respuesta
3. Se convierte a formato JSON
4. Se utilizan los datos obtenidos

---

## 🧪 Proyecto: Buscador de GIFs con GIPHY

### 🎯 Objetivo
Crear un sitio web simple que consuma la API de GIPHY y muestre un GIF relacionado con una palabra ingresada por el usuario.

---

### 🧱 Estructura del sitio
El proyecto contiene únicamente:
- Un **input** para escribir una palabra
- Un **botón** para realizar la búsqueda
- Un **div** donde se muestra la imagen obtenida

---

### 🔗 API utilizada
Se utiliza el endpoint **Translate** de GIPHY: 
https://api.giphy.com/v1/gifs/translate


Este endpoint devuelve un GIF relacionado con el texto enviado.

---

### ⚙️ Funcionamiento
1. El usuario escribe una palabra en el input.
2. Al hacer clic en el botón:
   - Se ejecuta una función `async`.
   - Se realiza una petición `fetch` con método GET.
   - Se envía la palabra y la API Key en la URL.
3. Se espera la respuesta usando `await`.
4. Se extrae la URL del GIF.
5. Se actualiza dinámicamente el contenido del `div` con la nueva imagen.

---

## ✅ Beneficios del enfoque
- Uso real de una API pública
- Aplicación práctica de `async` y `await`
- Separación clara entre lógica y presentación
- Proyecto simple pero representativo del consumo de APIs

---

## 🧾 Conclusión
El consumo de APIs en JavaScript es una habilidad esencial para cualquier desarrollador web.  

Gracias al uso de funciones asíncronas, `await` y `fetch`, es posible crear aplicaciones dinámicas, interactivas y eficientes.

Este proyecto demuestra cómo, con pocos elementos y conceptos bien aplicados, se puede construir una aplicación funcional que interactúe con servicios externos del mundo real.


links importantes:
obtener key: https://developers.giphy.com/dashboard/
