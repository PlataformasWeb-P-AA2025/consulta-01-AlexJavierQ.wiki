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
