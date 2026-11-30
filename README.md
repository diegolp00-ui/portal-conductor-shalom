# Portal Conductor - Shalom Distribución 🚛

Portal de asistencia operativa, directorio y herramientas para conductores en ruta de Shalom.

Este proyecto ha sido recuperado y reconstruido de manera íntegra (100% del código fuente, vistas, estilos, lógica y bases de datos).

---

## 🚀 Cómo Ejecutar en Local

Al ser una aplicación web estática autónoma, **no requiere instalación previa de Node.js ni compilación**:

1. **Abrir directamente:**
   - Haz doble clic en `index.html` en tu explorador de archivos para abrirlo en Chrome, Edge o cualquier navegador.
2. **Con un servidor local (opcional):**
   ```bash
   # Con npx (Node.js)
   npx serve .

   # O con Python
   python -m http.server 8080
   ```
   Luego abre `http://localhost:8080` (o el puerto indicado) en tu navegador o celular.

---

## 🌐 Cómo Volver a Desplegar en Vercel

1. **Desde la terminal con Vercel CLI:**
   ```bash
   npm i -g vercel
   vercel
   ```
2. **Desde GitHub:**
   - Sube esta carpeta a un nuevo repositorio de GitHub.
   - Entra a [vercel.com](https://vercel.com) -> *Add New Project* -> Importa tu repositorio.
   - Vercel detectará automáticamente el archivo `index.html` y lo desplegará en segundos con tu nuevo dominio.

---

## 🛠️ Estructura y Puntos de Configuración

Todo el sistema está centralizado en `index.html` para máxima portabilidad:

### 1. Directorio en Vivo (Google Sheets)
En el bloque `<script>`, las líneas de configuración del directorio dinámico son:
```javascript
const SHEET_ID = '1__yg5spp0z994i6oi7OYbqb_s6gsln5D03TGsB7DZ0o';
const SHEET_NAME = 'Contactos';
```
Para cambiar la hoja de cálculo o apuntar a tu propio Excel en Google Drive:
- Asegúrate de que tu hoja esté configurada como **"Cualquier persona con el enlace puede ver"**.
- Reemplaza el `SHEET_ID` por el ID de tu nuevo documento.

### 2. Base de Datos de Agencias Lima
Dentro de `index.html`, la variable:
```javascript
const agenciasLima = [ ... ];
```
Contiene las 175 agencias registradas con su zona, dirección, referencia, tamaño y query para Google Maps.

### 3. Módulos Operativos Incluidos
* **Inicio (`vista-inicio`):** Menú rápido, reloj en vivo sincronizado y botón de emergencia mecánica.
* **Manual del Conductor (`vista-manual`):** Protocolos de salida, estiba, 4 marcaciones de RRHH y enlace al Drive.
* **Directorio (`vista-directorio`):** Sincronización en tiempo real con Google Sheets, filtros por área (Rutas, Monitoreo, Supervisión, Taller) y llamadas / WhatsApp directos.
* **Agencias Lima (`vista-agencias`):** 175 agencias divididas en 6 zonas con GPS directo a Google Maps y teléfono central.
* **CD Talleres (`vista-talleres`):** Horarios, cronograma de lavado, recordatorio de llaves y pasos para Orden de Trabajo (OT).
* **App Choferes (`vista-app-choferes`):** Guía de uso, simulador interactivo de marcaciones de ruta y videos tutoriales.
* **Combustible (`vista-combustible`):** Guía de registro de demoras obligatorias y conversor de GNV/GNL (M³ o Kg) a galones ($\div 3.785$).
* **Cierre de Caja (`vista-cuadre`):** Calculadora de gastos de ruta (peajes, combustible, cochera, varios) con generación de mensaje preformateado a WhatsApp.
