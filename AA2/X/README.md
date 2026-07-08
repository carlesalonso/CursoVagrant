# Actividades para practicar

## Enunciados

1. Crea un proyecto llamado ejercicio01. Inicialízalo con el box **alpine/alpine64** en modo mínimo y levanta la máquina. Abre el archivo *Vagrantfile* y fíjate en la estructura de la configuración. Conéctate ahora por SSH y comprueba con qué usuario se realiza la conexión. Comprueba la existencia de la carpeta compartida predeterminada. Cierra la conexión SSH y, a continuación, mira el estado (*status*) de la instancia Vagrant. Ahora, indica a Vagrant que detenga la máquina, observa el error que aparece y comprueba si la máquina se ha detenido. Fuerza la detención de la máquina. [Solución](solucions/exercici01.md)

2. Abre la máquina Alpine o crea una nueva mediante el box **alpine/alpine64**. Conéctate por SSH e instala *apache2*; puedes seguir la siguiente guía <https://wiki.alpinelinux.org/wiki/Apache>. Configura el archivo *Vagrantfile* para poder conectarte a este servidor utilizando el navegador de tu ordenador. Comprueba que funciona. [Solución](solucions/exercici02.md)

3. Crea un proyecto llamado ejercicio03 usando la inicialización mínima de **generic/ubuntu1804**. Edita el archivo Vagrantfile para que tenga las siguientes configuraciones:

    * Mapea en la máquina virtual, en la carpeta /home/vagrant, una carpeta de *Documentos* que llamarás *ejercicio03*.
    * Redirige el puerto 443 de la máquina al puerto 4300 de la máquina física.

    * Desactiva la actualización automática del box.

[Solución](solucions/exercici03.md)
