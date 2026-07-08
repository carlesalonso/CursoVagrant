# Primeros pasos con Vagrant

Veremos con un ejemplo cómo desplegar nuestro primer proyecto con Vagrant.

## Nuestro primer proyecto

Para crear nuestro primer proyecto, seguiremos los siguientes pasos. Recordad que habéis creado una carpeta Vagrant, que será donde crearemos todas las carpetas de los proyectos:

```bash
    mkdir primerprojecte
    cd primerprojecte
    vagrant init -m ubuntu/bionic64
```

Para arrancar esta instancia haremos:

```bash
    vagrant up
```

En cuanto a la red, por defecto al trabajar con VirtualBox como proveedor se configura en NAT automáticamente. De este modo, la instancia virtual tendrá conectividad al exterior, pero ya veremos cómo modificarlo para tener opciones de red privada (solo tendría visibilidad en el equipo anfitrión) o una configuración pública (equivalente a la red en puente de VirtualBox).

Ahora bien, un equipo virtual en NAT no tendría conectividad con la máquina anfitriona; para solucionarlo se utiliza el reenvío de puertos, que permite mapear puertos de la instancia virtual a puertos de la máquina física. Por defecto, se mapea el puerto 22 de la instancia virtual al puerto 2222 para permitir la conexión SSH. Si necesitamos mapear otros puertos, basta con editar el archivo Vagrantfile y añadir una línea como esta:

```bash
    config.vm.network "forwarded_port", guest: 80, host: 8080
```

En este caso, se redirige el puerto 80 de la instancia virtual hacia el puerto 8080 de la máquina física. Así, si estamos trabajando con código web, podemos verificar el resultado directamente en el navegador indicando como URI `http://localhost:8080/ruta`.

Podemos conectarnos a la máquina para trabajar dentro de ella. Aquí la opción por defecto es el protocolo SSH (aunque también se pueden configurar conexiones mediante RDP). Para conectarse no hace falta introducir usuario ni contraseña; el usuario con el que se inicia sesión es __vagrant__, aunque podemos elevar privilegios una vez dentro. El comando para conectarnos es:

```bash
    vagrant ssh
```

Para evitar conflictos con el equipo anfitrión o con otras instancias virtuales en ejecución, el protocolo SSH que escucha en el puerto 22 de la máquina virtual se mapea a otro puerto en la máquina física; por defecto, al puerto 2222. Más adelante veremos que puede modificarse y que dispone de un sistema para evitar conflictos entre sistemas.

Una vez dentro de la máquina, si vamos a la carpeta __/vagrant__, veremos que se trata del mapeo de la carpeta del proyecto, en este caso __primerprojecte__. Esta es una característica muy interesante, ya que nos permite trabajar con los datos usando los editores de nuestro equipo (Visual Studio Code, Sublime, Eclipse, etc.), además de asegurar la persistencia de los datos aunque eliminemos la instancia virtual.

Más adelante veremos más información sobre cómo mapear entre máquina física y virtual con protocolos como NFS, SMB o sincronización con rsync, pero de momento utilizaremos el modelo de sincronización más sencillo, que es usar la función de VirtualBox para mapear carpetas.

Para mapear una carpeta adicional a la predeterminada, basta con abrir el archivo Vagrantfile y añadir la siguiente línea indicando la ruta relativa que queréis compartir:

```ruby
    config.vm.synced_folder "html/", "/var/html"
```

También podemos usar rutas absolutas, aunque no tiene mucho sentido si queremos exportar estos proyectos. En el caso de Windows, podemos usar el mismo formato de rutas relativas que en Linux o Mac, lo que nos permite no tener que editar el archivo. Si queremos usar rutas absolutas en Windows, entonces sí habría que usar la "\" como separador, pero teniendo en cuenta que la barra invertida es un carácter de escape, hay que duplicarla para indicar una ruta.

Con algunos boxes podemos encontrarnos con que el mapeo de la carpeta predeterminada no funcione; si eso ocurre:

```ruby
    config.vm.synced_folder ".", "/vagrant"
```

Recargaremos la configuración con:

```bash
    vagrant reload
```

Una vez terminemos de trabajar, tenemos varias opciones para finalizar, como se ha visto en el punto anterior.

[<< Volver al índice AA2](../README.md)

[>> AA2. Configuración del archivo Vagrantfile](../T4)
