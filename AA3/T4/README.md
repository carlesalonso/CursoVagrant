# Gestión de los boxes

Un box de Vagrant es un paquete específico que contiene un entorno y que se identifica con la extensión .box. Un box se utiliza para crear instancias concretas y será específico para el provider que se quiera utilizar. Esto significa que un box creado para VirtualBox no se puede utilizar con Hyper-V o al revés. El box contiene información en distintos formatos como ZIP, TAR, etc. Vagrant realmente no utiliza esa información, sino que la envía al provider en el momento de invocarlo.

La información de un box (metadatos) se puede consultar mediante el comando *vagrant box list --box-info*; esta información es la que se encuentra en un archivo JSON llamado *info.json*.

## Versionado de boxes

Los boxes de Vagrant tienen la característica de estar versionados, lo que significa que podremos tener varias versiones de un mismo box conviviendo en el mismo ordenador. Esto implica que, cuando hacemos un *vagrant up* y Vagrant comprueba si hay actualizaciones, si encuentra alguna la descarga como un box nuevo, sin modificar los que ya están descargados.

## Descarga de un box Vagrant

Ya hemos visto cómo descargar un box de forma básica, indicando su nombre para que se descargue desde Vagrant Cloud. Esto se puede hacer dentro del archivo Vagrantfile, al inicializar el archivo con *vagrant init*, o bien con el comando *vagrant box add* que vimos al principio al trabajar con esta herramienta.

Si utilizamos este método, podemos indicar el nombre (*shortcut*), pero también tenemos la opción de indicar una ruta de descarga. Esto será muy útil cuando haga falta descargar un box que no esté disponible en la plataforma de HashiCorp. Por tanto, podremos hacer:

```bash
    vagrant box add debian/jessie64
```

o bien usando una URL; en este caso hay que poner un nombre al box para identificarlo en los pasos posteriores:

```bash
    vagrant box add --name "elmeubox" http://example.com/boxaname.box
```

En el caso de los boxes que se encuentran en Vagrant Cloud, podemos ver las distintas versiones existentes de un mismo box y elegir cuál descargar; si no se especifica, se descargará la más nueva.

**Un tema importante desde el punto de vista de la seguridad es usar preferentemente boxes de origen confiable. Evitad descargar archivos .box de origen desconocido.**

![Vagrant Box Versions](pics/versions.png)

Por tanto, si queremos descargar la versión 3.6 en lugar de la más nueva 3.7, usaremos el comando pero indicando la versión *vagrant box add alpine/alpine64 --box-version 3.6.0*.

## Instalar un box desde un archivo local

Si hemos descargado el box directamente desde el navegador o cualquier otro sistema, por ejemplo con un pendrive, también podremos añadirlo a nuestro sistema. Una vez nos situemos en la carpeta donde se encuentra el archivo .box que queremos añadir, haremos el siguiente comando *vagrant box add --name nom_del_box nomdelfitxerdelbox.box*. Por ejemplo:

```bash
    vagrant box add --name ubuntu/bionic64 ubuntu18.bionic64.box
```

Alternativamente, se puede hacer usando el siguiente comando (suponiendo que el archivo se encuentra en el disco D: y en la carpeta VagrantBoxes):

```bash
   vagrant box add ubuntu/bionic64 file:///D:/VagrantBoxes/ubuntu18.bionic64.box
```

## Eliminar un box

Aunque disponer de distintas versiones de un box puede ser útil para comprobar posibles incompatibilidades, al final podemos encontrarnos con el problema de tener el disco lleno de versiones obsoletas del box en cuestión, por lo que a menudo es necesario eliminar versiones antiguas.

Lo primero que necesitaremos será saber si tenemos versiones obsoletas de los boxes; para ello, el comando será *vagrant box prune --dry-run*.

Si queremos eliminar los boxes obsoletos de nuestro sistema, escribiremos *vagrant box prune*. También puede pasar que solo queramos borrar una versión concreta; en ese caso habrá que especificar, como antes, la versión exacta *vagrant box remove alpine/alpine64 --box-version 3.6.0*.

¿Y qué pasa cuando queremos eliminar un box, es decir, eliminar todas las versiones que tengamos descargadas? Pues que simplemente haremos *vagrant box remove alpine/alpine64*; si además añadimos el parámetro --force, lo hará sin pedir confirmación.

## Vagrant Cloud

HashiCorp, la compañía detrás de Vagrant, ofrece un repositorio de boxes llamado Vagrant Cloud (antiguamente se llamaba Atlas). Para visitarlo iremos al enlace <https://app.vagrantup.com.> Desde ahí podremos descargar sin ningún tipo de limitación los boxes públicos, pero obviamente también permite la subida, de modo que pueda utilizarse como repositorio de estos archivos. Este servicio dispone de tres niveles de uso para adaptarse a las distintas necesidades:

* **Free** permite la subida ilimitada de boxes públicos.
* **Personal**: además de disponer de boxes públicos sin límite, podremos subir boxes privados por $5 al mes por box.
* **Organizations** incorpora la posibilidad de compartir los boxes privados entre equipos y tiene un coste de 25$ al mes por box.

Ahora veremos cómo podemos subir un box a la nube. En primer lugar nos registramos; usaremos una cuenta gratuita <https://app.vagrantup.com/account/new>

![Vagrant signout](pics/signout.png)

Una vez hecho, recibiremos un correo para confirmar la cuenta y ya estaremos registrados (easy, easy).

Ahora que ya estamos registrados podemos subir nuestros boxes, teniendo claro que con la cuenta free serán públicos y cualquiera podrá descargarlos.

En este caso, crearé una instancia nueva a partir de la de Alpine e instalaré nginx:

```bash
    mkdir nginx
    cd nginx/
    vagrant init -m alpine/alpine64
```

A continuación nos conectaremos e instalaremos nginx:

```bash
    vagrant up
    vagrant ssh
    alpine:~$ sudo apk update
    alpine:~$ sudo apk add nginx
    alpine:~$  sudo rc-update add nginx default
    alpine:~$ exit
    vagrant halt -f
```

Ahora, en Vagrant Cloud, iremos a la opción de crear un nuevo box.

![Vagrant Create Box](pics/newbox.png)

A continuación habrá que darle un nombre al box, especificar su visibilidad y añadir una descripción, muy útil por si alguien quiere descargarlo.

![Vagrant NewBox](pics/newboxdescription.png)

A continuación indicaremos el versionado, **esto es muy importante**, porque permitirá que vayamos actualizando nuestro box y que quien se lo haya descargado pueda mantener siempre actualizado su box descargado.

![Vagrant NewBox Version](pics/newboxversion.png)

Finalmente, tendremos que indicar el provider que se debe utilizar; en nuestro caso, VirtualBox.

![Vagrant NewBox provider](pics/newboxprovider1.png)

Ya solo queda subir el box, pero primero tendremos que crear el box a partir de la instancia que tenemos. Para ello, hay que usar el comando *vagrant package --output alpinengix.box* (el paquete se crea en la misma carpeta del proyecto) y subirlo al servidor.

![Vagrant NewBox](pics/newboxupload.png)

Una vez hecho, podremos ver cómo aparece nuestro box.

![Vagrant NewBox](pics/boxupdated.png)

Existen servicios como [Artifactory](https://jfrog.com/artifactory/) que, aunque no son específicos para gestionar boxes de Vagrant, pueden ser una alternativa a Vagrant Cloud.

[<< Volver al índice AA3](../README.md)

[>> AA3. Carpetas compartidas](../T5)
