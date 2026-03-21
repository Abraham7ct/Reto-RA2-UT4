# EJERCICIO 1. Creación del entorno virtual e instalación de Windows.

En esta primera parte del proyecto, vamos instalar el Sistema Operativo Windows 11 en una máquina virtual VirtualBox (hipervisor tipo 2), para ello, seguiremos los siguientes pasos:

**1.- Descargar una imagen de disco (archivo ISO) de Windows 11**

En este primer paso vamos a descargar desde la pagina oficial de windows (https://www.microsoft.com/es-es/software-download/windows11) la imagen de disco (ISO) de windows 11 para dispositivos x64 

![paso1](../img/Paso1.png)

Hacemos clic en descargar ahora, seleccionamos nuestro idioma y pulsamos el boton de "64 bit Descargar" y listo.

**2.- Añadir la imagen ISO a VirtualBox y configurar la máquina virtual**


Una vez descargado, abrimos VirtualBox y hacemos clic en "Nueva" para añadir la ISO que acabamos de descargar y configurar los recursos asignados a la maquina:

![paso2](../img/Paso2.png)

En este caso vamos a asignarle a la MaquinaVirtual los siguientes recursos: 

Primero, en el apartado "Specify virtual hardware" asignaremos RAM y CPU:

**-RAM:** Aunque el mínimo funcional para Win 11 es 4GB, asignaremos 8 GB para una buena fluidez multitarea.

**-CPU:** 2 núcleos (Para evitar cuellos de botella en procesos de fondo). También marcaremos la opción de Use EFI.

![paso3](../img/Paso3.png)

En "Specify virtual Hard Disk", seleccionamos la opcion Create New Virtual Hard Disk

**-Disco:** Entre 64-80GB. Yo usaré 80GB.

Hacemos click en siguiente y esperamos a que se cree la maquina virtual. 

Abrimos la maquina Windows 11 FHW  y procedemos con la instalación del SO.

**3.- Instalación del SO**

Inicia la máquina y pulsa cualquier tecla cuando pida "Press any key to boot from CD/DVD".

Idioma y Región: Selecciona Español (España).

Clave de producto: Haz clic en "No tengo clave de producto".

Elegiremos windows 11 pro, que es la version mas optima para empresa

![paso4](../img/Paso4.png)

Después seleccionamos el espacio sin asignar de 80 GB y clic en Siguiente. Comenzará la instalación del SO.

![paso5](../img/Paso5.png)


**4.- Configuración de usuarios (1Admin y 1Usuario estándar)**

1. Crear el Usuario Administrador (Durante la instalación)

Por defecto, el primer usuario creado en la instalación siempre es Administrador.

![paso6](../img/Paso6.png)

2. Crear el Usuario Estándar (Desde Windows ya instalado)
   
Una vez dentro del escritorio:

Haz clic en Inicio y busca "Otros usuarios" (en Configuración > Cuentas).

Haz clic en Agregar cuenta.

Selecciona "No tengo los datos de inicio de sesión de esta persona" y luego "Agregar un usuario sin cuenta Microsoft".

Nombre: Empleado.

Contraseña: Empresa2024* (o similar).

Verificación de tipo de cuenta: Por defecto, Windows crea los nuevos usuarios como Usuario Estándar.

![paso7](../img/Paso7.png)

# EJERCICIO 2. Preparación de software de trabajo.

En este apartado se detalla el software seleccionado para convertir la maquina de Windows 11 en una estación de trabajo funcional para un entorno corporativo.

La instalación de los programa será gestionada desde la web https://www.ninite.com , donde seleccionaremos los siguientes programas e instalaremos todos en un solo archivo de instalación. Para este caso he elegido el siguiente software: 

**1.-Selección de Software y obtencion de nuestro ninite:**

Seleccionaremos el siguiente software:

Web Browsers: Chrome.

Documents: LibreOffice.

Messaging: Teams (o la que la empresa requiera).

Online storage: Google Drive for Desktop.

Compression: 7-Zip.

Antivirus: Malwarebytes 

Utilities: TeamViewer 15 (compartir pantalla, por ejemplo, con el servicio de IT en caso de algun fallo)

(opcional añadir alguna herramienta de desarrollo, yo usaré VSC)

Tras esto, haremos clic en "Get Your Ninite" y comenzará la descarga.

![paso8](../img/Paso8.png)

Una vez descargado, solo tendremos que lanzar el ejecutable descargado y comenzará la instalación del software seleccionado anteriormente.

Se irá instalando cada programa en segundo plano, sin preguntarte nada (sin clics de "Siguiente", sin publicidad y sin barras de herramientas basura).

Una vez finalizado, verás el mensaje "Finished". 

![paso9](../img/Paso9.png)

**Justificación Técnica sobre la eleccion de ninite para automatizar la instalacion de software:**

**Eficiencia:** Reduce el tiempo de configuración de 30 minutos a solo 5 minutos.

**Seguridad:** Ninite descarga siempre la versión más reciente desde los sitios oficiales de los desarrolladores y verifica las firmas digitales.

**Limpieza:** El instalador rechaza automáticamente cualquier "bloatware" (software basura o barras de búsqueda) que suelen traer los instaladores manuales.

**Estandarización:** Asegura que todos los equipos de la oficina tengan exactamente las mismas versiones de software.

# EJERCICIO 3. Seguridad, mantenimiento, diagnóstico y validación final.

Aquí realizaremos una revisión técnica básica para demostrar que el equipo está listo para ser entregado.

**1.-Análisis básico de seguridad con Malwarebytes:**

Se ha seleccionado Malwarebytes como capa de seguridad para complementar a Microsoft Defender, aprovechando la prueba gratis de 15 dias que ofrece,  realizando un escaneo inicial de integridad

Para ello abrimos el programa y hacemos clic en Analizar, si todo está bien el resultado será algo como esto: 

![paso10](../img/Paso10.png)

**2.-Diagnóstico del sistema con herramientas nativas**

Para revisar el hardware o estado del sistema sin instalar nada extra, usaremos una herramienta nativa: Monitor de Rendimiento y la herramienta Información del Sistema.

Monitor de rendimiento: 

Para ejecutarlo, presionamos Win + R y escribimos "perfmon /report". Esto abrirá la ventana del monitor de rendimiento y recursos, que durante 60 segundos analizara el rendimiento del equipo y ewlaborará un informe sobre el mismo.

![paso11](../img/Paso11.png)

Administrador de tareas (rendimiento): 

Si abrimos el administrador de tareas y en el desplegable de la izquierda seleccionamos "rendimiento" podemos ver un informe en tiempo real del funcionamiento de nuestro equipo: 

![paso12](../img/Paso12.png)

**3.-Verificar que Windows está actualizado.**

Ve a Configuración > Windows Update > Buscar actualizaciones.

Si todo está correcto nos devolverá el mensaje "Todo está actualizado"

![paso13](../img/Paso13.png)

**4.-Comprobación de funcionalidades**

-Iniciar sesion en Google: 

![paso14](../img/Paso14.png)

-Se puede crear o abrir un documento en Google Docs:

![paso15](../img/Paso15.png)

- Se puede abrir un archivo PDF.

![paso16](../img/Paso16.png)

- Se puede comprimir o descomprimir un archivo.

Comprimir:
![paso17](../img/Paso17.png)

Descomprimir:
![paso18](../img/Paso18.png)
