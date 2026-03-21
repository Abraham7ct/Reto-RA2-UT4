# EJERCICIO 1. Creación del entorno virtual e instalación de Windows.

En esta primera parte del proyecto, vamos instalar el Sistema Operativo Windows 11 en una máquina virtual VirtualBox (hipervisor tipo 2), para ello, seguiremos los siguientes pasos:

**1.- Descargar una imagen de disco (archivo ISO) de Windows 11**

En este primer paso vamos a descargar desde la pagina oficial de windows (https://www.microsoft.com/es-es/software-download/windows11) la imagen de disco (ISO) de windows 11 para dispositivos x64 

(img Paso1)

Hacemos clic en descargar ahora, seleccionamos nuestro idioma y pulsamos el boton de "64 bit Descargar" y listo.

**2.- Añadir la imagen ISO a VirtualBox y configurar la máquina virtual**


Una vez descargado, abrimos VirtualBox y hacemos clic en "Nueva" para añadir la ISO que acabamos de descargar y configurar los recursos asignados a la maquina:

(img Paso2)

En este caso vamos a asignarle a la MaquinaVirtual los siguientes recursos: 

Primero, en el apartado "Specify virtual hardware" asignaremos RAM y CPU:

**-RAM:** Aunque el mínimo funcional para Win 11 es 4GB, asignaremos 8 GB para una buena fluidez multitarea.

**-CPU:** 2 núcleos (Para evitar cuellos de botella en procesos de fondo). También marcaremos la opción de Use EFI.

(img Paso3)

En "Specify virtual Hard Disk", seleccionamos la opcion Create New Virtual Hard Disk

**-Disco:** Entre 64-80GB. Yo usaré 80GB.

Hacemos click en siguiente y esperamos a que se cree la maquina virtual. 

Abrimos la maquina Windows 11 FHW  y procedemos con la instalación del SO.

**3.- Instalación del SO**

Inicia la máquina y pulsa cualquier tecla cuando pida "Press any key to boot from CD/DVD".

Idioma y Región: Selecciona Español (España).

Clave de producto: Haz clic en "No tengo clave de producto".

Elegiremos windows 11 pro, que es la version mas optima para empresa

(img Paso4)

Después seleccionamos el espacio sin asignar de 80 GB y clic en Siguiente. Comenzará la instalación del SO.

(img Paso5)

**4.- Configuración de usuarios (1Admin y 1Usuario estándar)**

1. Crear el Usuario Administrador (Durante la instalación)
Cuando Windows te pregunte "¿Quién va a usar este equipo?", crea el primero:

Nombre: Admin_Sistema.

Contraseña: Pon una segura y rellena las preguntas de seguridad.

Nota: Por defecto, el primer usuario creado en la instalación siempre es Administrador.

2. Crear el Usuario Estándar (Desde Windows ya instalado)
   
Una vez dentro del escritorio:

Haz clic en Inicio y busca "Otros usuarios" (en Configuración > Cuentas).

Haz clic en Agregar cuenta.

Selecciona "No tengo los datos de inicio de sesión de esta persona" y luego "Agregar un usuario sin cuenta Microsoft".

Nombre: Empleado_Ventas (por ejemplo).

Contraseña: Empresa2024* (o similar).

Verificación de tipo de cuenta: Por defecto, Windows crea los nuevos usuarios como Usuario Estándar.




