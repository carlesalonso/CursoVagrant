# T1. Instalación

## Paso previo

Es necesario que tengáis instalado VirtualBox en vuestro ordenador, preferiblemente actualizado. Aunque Vagrant está preparado para funcionar con otros virtualizadores como Hyper-V, su propio enfoque impone una serie de limitaciones que hacen mucho más sencillo trabajar con VirtualBox.

## Instalación

Instalar Vagrant es muy sencillo; solo tenéis que ir a la página (<https://www.vagrantup.com/downloads.html)> y descargar la versión adecuada para vuestro sistema. Los usuarios de Windows deben asegurarse de descargar la versión de 64 bits.

Una vez finalizado el proceso de instalación y reiniciado el equipo, comprobáis que Vagrant funciona correctamente. Para hacerlo, abrid un terminal: cmd, PowerShell o la terminal de Mac, y mirad qué versión de Vagrant se ha instalado:

Si todo ha funcionado correctamente, ya tenemos Vagrant disponible en nuestro equipo. Ahora crearemos el espacio de trabajo; para ello, cread una carpeta llamada vagrant en la raíz de vuestra carpeta personal. Como consejo, no creéis nunca este tipo de carpetas en el escritorio de Windows.

Como primer paso, vamos a descargar un box, pero de una forma algo distinta a como se hizo en clase en la presentación y a como lo haremos habitualmente al levantar la instancia con vagrant up. En esta ocasión descargaremos el box directamente para dejarlo almacenado en el ordenador hasta aprovisionar la instancia en clase.

El procedimiento será el siguiente:

```bash
    vagrant box add ubuntu/bionic64
```

Antes de descargarlo, tendréis que elegir el proveedor (*provider*) que queráis utilizar (VirtualBox o Parallels). Una vez hecho esto, el box se descargará. Si os preguntáis dónde se guarda, la respuesta es que se crea una carpeta .Vagrant en vuestro sistema.

Podemos comprobar que la descarga se ha realizado correctamente listando los boxes descargados en vuestra máquina:

```bash
    vagrant box list
```

Con este comando se nos muestran los boxes que tenemos descargados en nuestro sistema. Más adelante veremos cómo podemos gestionar estos boxes.

[<< Volver al índice AA2](../README.md)

[>> AA2. Comandos](../T2)
