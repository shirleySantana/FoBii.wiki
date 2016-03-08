***
# ![](https://github.com/dagonca/ProyectFoVi/blob/master/fobilogosplash.png)

# **FoBi**
## Introducción

FoBi es un proyecto integrador desarrollado por alumnos de 2º de DAM de la Universidad Europea de Madrid, que está basado en una aplicación de envió y recepción de archivos multimedia para compartir con amigos. La característica principal es que estos archivos pueden ser visualizados por un tiempo limitado de 10 segundos, después de los cuáles son eliminados de la aplicación.

## Requisitos

Sistema Operativo: Android
* SDK Minima: API 21, Android 5.0.x (Lollipop)
* Compilación con JDK 1.8.0_45
* Dispositivos: Smartphones y Tablet

## Permisos

* Identidad
* Acceso completo a red
* Ver conexiones de red
* Escribir/Leer en memoria
* Usar cuentas del dispositivo
* Crear cuentas y establecer contraseñas

## Virtualización y Pruebas

Para llevar a cabo las pruebas y poder testear la aplicación se han usado varios dispositivos.

### Físicos

Moviles: Samsumg Galaxy S4

### Virtuales

Moviles: Google Nexus 5

## Diseño
### Fuente

Se ha utilizado la fuente Sensei-Medium.

### Paleta

Se ha usado la siguiente paleta de colores. Cabe destacar que de dichos colores se usan diferentes tonalidades para representar sombreados. ![](https://github.com/dagonca/ProyectFoVi/blob/master/palette.png)
### Mock Ups

* Pantalla de Log in.

![](https://github.com/dagonca/ProyectFoVi/blob/master/login.PNG)
* Pantalla de Sing up.

![](https://github.com/dagonca/ProyectFoVi/blob/master/singup.PNG)
* Pantalla de archivos.

![](https://github.com/dagonca/ProyectFoVi/blob/master/archivos.PNG)
* Pantalla de Amigos.

![](https://github.com/dagonca/ProyectFoVi/blob/master/amigos.PNG)
* Pantalla de Visor de Imagenes.

![](https://github.com/dagonca/ProyectFoVi/blob/master/destruirarchivo.PNG)
* Pantalla de Agregar Amigos.

![](https://github.com/dagonca/ProyectFoVi/blob/master/buscaramigos.PNG)
* Pantalla de Opciones.

![](https://github.com/dagonca/ProyectFoVi/blob/master/elegirmedio.PNG)
* Pantalla de Captura foto.

![](https://github.com/dagonca/ProyectFoVi/blob/master/hacerfoto.PNG)
* Pantalla de Captura Vídeo.

![](https://github.com/dagonca/ProyectFoVi/blob/master/hacervideo.PNG)
* Pantalla Galeria.

![](https://github.com/dagonca/ProyectFoVi/blob/master/galeria.PNG)


# Mecánica de la aplicación.

Con esta aplicación, el usuario puede agregar amigos que se hayan registrados previamente en la misma. A través de la cámara del dispositivo, se pueden realizar capturas de foto y vídeo, que pueden ser enviadas directamente a los amigos seleccionados.También se pueden enviar archivos almacenados en la galería de imágenes del dispositivo. A través de la pantalla de recepción de mensajes, el usuario podrá comprobar los archivos pendientes junto con el nombre de la persona que los envió y la fecha en que fueron recibidos. Una vez que se ha seleccionado un archivo, este será eliminado de la aplicación transcurridos 10 segundos desde el inicio de la visualización.