
# 📘 Wiki: Instalación de MongoDB

## 🔍 ¿Qué es MongoDB?

MongoDB es una base de datos NoSQL orientada a documentos. A diferencia de las bases de datos relacionales tradicionales (como MySQL o PostgreSQL), MongoDB almacena los datos en documentos en formato BSON (una versión binaria de JSON). Esto permite mayor flexibilidad al manejar datos semiestructurados y escalar fácilmente aplicaciones modernas.

Entre sus principales características se encuentran:

- Alta escalabilidad horizontal.
- Modelado de datos flexible.
- Consultas poderosas similares a JSON.
- Soporte para agregaciones, índices y replicación.

---

## ⚙️ Instalación de MongoDB en Windows

### ✅ Requisitos

- Sistema operativo Windows 10 o superior.
- Acceso de administrador para la instalación.
- Conexión a Internet para descarga.

### 🔽 Pasos para la instalación

1. **Ir al sitio oficial de MongoDB:**

   👉 [https://www.mongodb.com/try/download/community](https://www.mongodb.com/try/download/community)

2. **Seleccionar versión y sistema operativo:**

   - Version: *MongoDB Community Server*
   - OS: *Windows*
   - Package: *MSI*

3. **Ejecutar el instalador descargado.**

   - Seleccionar tipo de instalación: `Complete`
   - Activar la opción: `Install MongoDB as a Service`
   - También puedes instalar MongoDB Compass (interfaz visual) si lo deseas.

4. **Finalizar la instalación** y reiniciar el equipo si se solicita.

5. **Verificar la instalación**:

   Abre la terminal o PowerShell y escribe:

   ```bash
   mongod --version
   ```

   Si ves la versión de MongoDB, todo está correcto.

---

## 🖼️ Imágenes de Apoyo

> Puedes subir estas imágenes a tu repositorio en una carpeta `img/` y actualizar las rutas.

- ![Paso 1: Selección de versión](img/seleccion-version.png)
- ![Paso 2: Instalador - Complete](img/instalador-complete.png)
- ![Paso 3: Servicio](img/instalar-como-servicio.png)
- ![Paso 4: Verificación](img/verificacion-version.png)

---

## 🛠️ MongoDB Shell y Compass

Después de la instalación tendrás disponibles:

- **mongosh**: Consola interactiva para conectarte y trabajar con tu base de datos.
- **MongoDB Compass** (opcional): Interfaz visual para manejar bases de datos, colecciones y realizar consultas sin usar comandos.

---

## 📚 Bibliografía

- MongoDB Manual: [https://www.mongodb.com/docs/manual/](https://www.mongodb.com/docs/manual/)
- Documentación oficial de instalación: [https://www.mongodb.com/docs/manual/installation/](https://www.mongodb.com/docs/manual/installation/)
- Video tutorial en español: [https://www.youtube.com/watch?v=ZEmKIOdFYuQ](https://www.youtube.com/watch?v=ZEmKIOdFYuQ)
- Blog oficial MongoDB: [https://www.mongodb.com/blog](https://www.mongodb.com/blog)

---

> ✍️ Autor: Alex Quishpe 