# Manual de Usuario
## Sistema de Control de Inventario y Margen de Ganancia
---
## 1. Introducción y Requisitos del Sistema
### Bienvenida
Gracias por adquirir nuestro Sistema de Control de Inventario y Margen de
Ganancia. Esta herramienta ha sido diseñada específicamente para talleres
y comercios pequeños que necesitan gestionar su inventario de manera
sencilla, eficiente y sin complicaciones técnicas.
### Requisitos del Sistema
Para garantizar un funcionamiento óptimo del software, su equipo debe
cumplir con los siguientes requisitos mínimos:
- **Sistema Operativo**: Windows 10 o superior (recomendado Windows 11)
- **Espacio en Disco**: 100 MB libres para la instalación inicial
- **Memoria RAM**: 4 GB como mínimo (8 GB recomendados)
- **Permisos de Usuario**: Derechos de lectura y escritura en la carpeta
de instalación
### Recomendación Importante de Instalación
Para evitar problemas con los permisos de seguridad de Windows,
**recomendamos encarecidamente instalar el software en la raíz de su
unidad C:**
**Ubicación recomendada:**
```
C:\Contable\
```
**¿Por qué esta recomendación?**
- Windows suele restringir permisos en carpetas como "Documentos",
"Escritorio" o "Descargas"
- La carpeta raíz (C:\) permite que el software cree y modifique archivos
sin bloqueos
- Facilita la ubicación y administración de sus bases de datos
**No instale en:**
- C:\Users\[SuNombre]\Desktop\
- C:\Users\[SuNombre]\Documents\
- C:\Program Files\ (requiere permisos de administrador)
---
## 2. Paso 1: Instalación y Primera Ejecución
### Proceso de Instalación
Siga estos pasos sencillos para instalar el software:
1. **Descargar el archivo**
 - Recibirá un archivo comprimido `.zip` por correo electrónico o
enlace de descarga
 - Guárdelo en una ubicación temporal de su computadora
2. **Descomprimir el archivo**
 - Haga clic derecho sobre el archivo `.zip`
 - Seleccione "Extraer todo..." o "Extract All..."
 - En la ventana que aparece, haga clic en "Extracción"
 - Espere a que se complete el proceso
3. **Mover a la carpeta definitiva**
 - Abra la carpeta extraída
 - Copie todo el contenido (el archivo `.exe` y carpetas si las
hubiera)
 - Péguelo en la ubicación definitiva recomendada:
 ```
 C:\Contable\
 ```
4. **Primera Ejecución**
 - Abra la carpeta `C:\Contable\`
 - Haga doble clic en el archivo ejecutable:
 ```
 ControlDeInventario.exe
 ```
 - La primera vez, Windows puede mostrar una alerta de seguridad. Esto
es normal para software nuevo.
 - Haga clic en "Más información" y luego en "Ejecutar de todas formas"
### Lo que sucede al ejecutar por primera vez
Al iniciar el software por primera vez, se crearán automáticamente las
siguientes carpetas y archivos junto al ejecutable:
```
C:\Contable\
├── ControlDeInventario.exe ← El programa principal
├── empresas/ ← Carpeta para bases de datos (se crea
automáticamente)
├── respaldos/ ← Carpeta para copias de seguridad (se
crea automáticamente)
├── config_empresa.json ← Archivo de configuración (se crea
automáticamente)
└── licencia.lic ← Archivo de licencia (se crea después de
la activación)
```
**No elimine ni modifique estas carpetas y archivos.** Son esenciales
para el funcionamiento del sistema.
---
## 3. Paso 2: Activación de Licencia por HWID
### ¿Qué es el HWID?
El **HWID** (Hardware ID) es un código único generado a partir de los
componentes de hardware de su computadora. Este código sirve como
identificador exclusivo de su máquina y permite que la licencia del
software esté vinculada únicamente a su equipo.
### Proceso de Activación
#### Paso 2.1: Obtener su HWID
1. Al ejecutar el software por primera vez, verá una ventana de
**"Activación de Licencia"**
2. En el campo titulado **"Identificador de Hardware (HWID)"**, aparecerá
un código alfanumérico de 16 caracteres
3. Haga clic en el botón **"Copiar HWID"** para copiar el código al
portapapeles
**Ejemplo de HWID:**
```
A3F7B2C9D4E1F8H6
```
#### Paso 2.2: Enviar su HWID para Generación de Licencia
1. Envíe su HWID copiado a través de:
 - Correo electrónico: [su-correo@ejemplo.com]
 - WhatsApp: [su número]
 - O el medio de contacto que le hayamos proporcionado
2. Incluya la siguiente información en su mensaje:
 - Su HWID copiado
 - Nombre de su empresa o negocio
 - Tipo de licencia adquirida (anual, perpetua, etc.)
3. Recibirá su **clave de licencia** en un plazo máximo de 24 horas
hábiles
#### Paso 2.3: Ingresar la Clave de Licencia
Una vez recibida su clave de licencia, tiene dos opciones para activar el
software:
**Opción A: Cargar archivo de licencia**
1. Si recibió un archivo `.lic` por correo
2. Haga clic en el botón **"Cargar archivo de licencia"**
3. Seleccione el archivo `.lic` recibido
4. Haga clic en **"Activar"**
**Opción B: Pegar la clave manualmente**
1. Copie la clave de licencia recibida
2. Péguela en el campo de texto **"O pega la clave:"**
3. Haga clic en el botón **"Activar"**
#### Paso 2.4: Confirmación de Activación
Si la licencia es válida:
- La ventana de activación se cerrará automáticamente
- El software se iniciará normalmente
- No volverá a pedir activación mientras la licencia esté vigente
Si la licencia no es válida:
- Verá un mensaje de error explicativo
- Verifique que haya copiado correctamente la clave
- Contacte a soporte técnico si el problema persiste
### Vigencia de la Licencia
- **Licencia Anual**: Vence 365 días después de la fecha de emisión
- **Licencia Perpetua**: No tiene fecha de vencimiento
Cuando la licencia esté próxima a vencer, el sistema le mostrará una
notificación. Contacte a soporte para renovación.
### Cambio de Equipo
Si necesita cambiar de computadora:
- La licencia está vinculada al HWID de su equipo actual
- Deberá solicitar una nueva licencia para el nuevo equipo
- Puede haber costos asociados según su contrato de licencia
---
## 4. Paso 3: Primeros Pasos y Uso Diario
### Interfaz Principal
Al iniciar el software, verá una ventana principal con las siguientes
pestañas:
- **Panel**: Vista general de su inventario, ventas y márgenes de
ganancia
- **Productos**: Gestión de su catálogo de productos
- **Entradas**: Registro de compras y entrada de mercadería
- **Ventas**: Registro de ventas rápidas
- **Movimientos**: Historial completo de todas las transacciones
- **Proveedores**: Gestión de sus proveedores
- **Sin movimiento**: Productos que no han tenido ventas en los últimos
30 días
- **Kardex**: Historial detallado de movimientos por producto
### Crear su Primera Empresa
1. Al iniciar por primera vez, el sistema le pedirá crear una empresa
2. Complete los siguientes campos:
 - **Nombre**: Nombre de su negocio (ej. "Taller Mecánico López")
 - **Razón Social**: Nombre legal (opcional)
 - **Tipo de Contribuyente**: RIMPE, RÉGIMEN GENERAL, etc.
 - **Dirección**: Dirección física de su negocio
 - **Moneda**: Seleccione su moneda local (USD, EUR, MXN, COP, etc.)
3. Haga clic en **"Crear Empresa"**
### Registrar Productos
1. Vaya a la pestaña **"Productos"**
2. Complete el formulario con la información del producto:
 - **Código**: Código único del producto (ej. "PROD-001")
 - **Nombre**: Nombre descriptivo del producto
 - **Categoría**: Categoría para organización (opcional)
 - **Stock Mínimo**: Nivel mínimo de stock para alertas
 - **Precio de Venta**: Precio al que venderá el producto
3. Haga clic en **"Guardar"**
### Registrar Entradas (Compras)
1. Vaya a la pestaña **"Entradas"**
2. Seleccione el producto desde el listado
3. Ingrese:
 - **Cantidad**: Cantidad de mercadería recibida
 - **Costo Unitario**: Precio de compra por unidad
 - **Nota**: Observaciones opcionales
 - **Proveedor**: Seleccione o cree un proveedor
4. Haga clic en **"Registrar Entrada"**
El sistema actualizará automáticamente:
- El stock disponible
- El costo promedio ponderado del producto
### Registrar Ventas
1. Vaya a la pestaña **"Ventas"**
2. Seleccione el producto desde el listado
3. Ingrese:
 - **Cantidad**: Cantidad vendida
 - **Precio Unitario**: Precio de venta (se sugiere el precio
configurado)
 - **Nota**: Observaciones opcionales
4. Haga clic en **"Registrar Venta"**
El sistema descontará automáticamente el stock y registrará la
transacción.
### Generar Reportes
**Reporte de Rentabilidad:**
1. Vaya a la pestaña **"Panel"**
2. Verá en tiempo real:
 - Valor total del inventario
 - Total de ventas (ingresos)
 - Margen bruto en dinero y porcentaje
 - Alertas de stock bajo
3. Haga clic en **"Exportar rentabilidad CSV"** para descargar el reporte
en Excel
**Exportar a Excel:**
- La mayoría de las pestañas tienen botones para exportar datos
- Los archivos se generan en formato `.xlsx` compatible con Microsoft
Excel
- Puede elegir la ubicación donde guardar el archivo
### Uso Diario Recomendado
**Al inicio del día:**
- Revise el Panel para ver el estado actual del inventario
- Verifique las alertas de stock bajo
**Durante el día:**
- Registre cada entrada de mercadería inmediatamente
- Registre cada venta al momento de realizarla
**Al final del día:**
- Revise el Panel para ver el margen de ganancia del día
- Exporte reportes si necesita llevar contabilidad externa
**Semanalmente:**
- Revise la pestaña "Sin movimiento" para identificar productos
estancados
- Verifique la pestaña "Kardex" de productos clave para auditar
movimientos
---
## 5. Aviso de Respaldo Importante
### ADVERTENCIA CRÍTICA
**Nunca elimine, mueva o modifique manualmente los archivos de base de
datos sin antes realizar una copia de seguridad.**
### Archivos que NUNCA debe eliminar
```
C:\Contable\empresas\ ← Carpeta con bases de datos
C:\Contable\config_empresa.json ← Archivo de configuración
C:\Contable\licencia.lic ← Archivo de licencia
```
### Sistema de Respaldo Automático
El software incluye un sistema de respaldo automático que:
- **Frecuencia**: Crea una copia de seguridad cada vez que cierra el
programa
- **Ubicación**: Carpeta `C:\Contable\respaldos\`
- **Cantidad**: Mantiene las últimas 10 copias de seguridad
- **Formato**: Archivos con nombre `{empresa_id}_YYYYMMDD_HHMMSS.db`
### Cómo Realizar una Copia de Seguridad Manual
1. **Cierre completamente el software**
2. Abra la carpeta `C:\Contable\empresas\`
3. Copie el archivo `.db` correspondiente a su empresa
4. Péguelo en una ubicación segura:
 - Unidad USB externa
 - Carpeta en la nube (Google Drive, Dropbox, OneDrive)
 - Otro disco duro
### Recuperación ante Desastres
Si accidentalmente elimina la base de datos:
1. Abra la carpeta `C:\Contable\respaldos\`
2. Busque el archivo de respaldo más reciente
3. Cópielo y péguelo en `C:\Contable\empresas\`
4. Cambie el nombre para que coincida con el ID de su empresa
5. Reinicie el software
### Recomendaciones de Seguridad
- **Realice respaldos semanales** en un dispositivo externo
- **Guarde una copia** de su archivo de licencia (`licencia.lic`) en
lugar seguro
- **Documente** la ubicación de sus archivos importantes
- **No comparta** su archivo de licencia con terceros
### Soporte Técnico
Si necesita ayuda con:
- Recuperación de datos perdidos
- Migración a un nuevo equipo
- Problemas con la licencia
- Errores del sistema
**Contacte a soporte técnico:**
- Correo: [su-correo@ejemplo.com]
- WhatsApp: [su número]
- Horario: Lunes a Viernes, 9:00 AM - 6:00 PM
---
## Apéndice: Preguntas Frecuentes
**¿Puedo instalar el software en más de una computadora?**
No. Cada licencia está vinculada a un HWID único. Para instalar en otro
equipo, necesitará una licencia adicional.
**¿Qué pasa si formateo mi computadora?**
Deberá solicitar una nueva licencia, ya que el HWID cambiará. Asegúrese
de hacer respaldos de sus bases de datos antes de formatear.
**¿El software requiere conexión a internet?**
No. El software funciona completamente offline. Solo requiere internet
para la activación inicial de la licencia.
**¿Puedo usar el software en Mac o Linux?**
Actualmente, el software está diseñado exclusivamente para Windows.
**¿Cómo sé cuándo vence mi licencia?**
El sistema le mostrará una notificación 30 días antes del vencimiento.
También puede verificar el estado en el menú "Empresa" > "Información de
licencia".
---
**Versión del Manual:** 1.0
**Fecha de Actualización:** Diciembre 2026
**Software:** Control de Inventario y Margen de Ganancia v1.0
