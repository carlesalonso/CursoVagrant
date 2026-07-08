# Configurando el archivo Vagrantfile

En este punto nos centraremos en el archivo Vagrantfile, su estructura y la sintaxis correcta para su configuración.

El archivo Vagrantfile se crea en el momento de inicializar el proyecto con *vagrant init*; en función de si hemos elegido la opción mínima o no, este archivo se creará sin comentarios o con ellos.

Vagrant se ha desarrollado utilizando Ruby, de modo que el archivo Vagrantfile no es más que un archivo en lenguaje Ruby. La configuración se encuentra dentro del bloque *configure*, que finaliza con un *end* e indica la versión de Vagrant para la que se ha definido el archivo. Dentro de este bloque de configuración es donde definiremos todos los aspectos de la máquina: box, red, sistema de archivos, aprovisionamiento, etc.

```ruby
    Vagrant.configure("2") do |config|

    end
```

## Configuración de la máquina Vagrant (config.vm)

Utilizando el espacio de nombres *config.vm*, se especificarán las configuraciones de la máquina Vagrant. Las configuraciones más importantes son:

* *config.vm.boot_timeout*: especifica el tiempo (en segundos) que Vagrant espera después de indicárselo al virtualizador (*provider*) para utilizarla. Si pasado ese tiempo no es capaz de comunicarse con ella, aparecerá un mensaje de *time out*. Por defecto, el valor es de 300 segundos.

* *config.vm.box*: sirve para indicar qué box se utilizará. Este box puede estar ya instalado o buscarse en Vagrant Cloud.

* *config.vm.box_check_update*: si se pone en true, cada vez que iniciemos la máquina comprobará si el box está actualizado y, si no lo está, descargará un box nuevo. No todos los boxes se pueden actualizar automáticamente, pero conviene tenerlo en cuenta para no tener que esperar cuando se quiere levantar un entorno de trabajo.

* *config.vm.box_url*: en este caso, en lugar de indicar el nombre del box y que por tanto solo pueda buscarlo en el equipo o en la nube de Vagrant, le pasamos una URL.

* *config.vm.box_version*: cuando tenemos varias versiones de un box, podemos elegir cuál utilizar. Puede ser útil para hacer pruebas de compatibilidad.

* *config.vm.box_check_update*: permite definir si queremos que Vagrant compruebe si el box se ha actualizado cada vez que arrancamos la instancia. Aunque por un lado esto es interesante porque nos asegura tener el box actualizado, tiene dos inconvenientes: los boxes se van descargando pero no se sobrescriben y, en segundo lugar, puede hacer que el arranque sea muy lento.

* *config.vm.communicator*: configura cuál será el mecanismo que utilizará para permitir iniciar sesión en la máquina Vagrant. Por defecto es el protocolo SSH, pero también se puede usar *winrm* para máquinas Windows.

* *config.vm.guest*: permite indicar qué sistema operativo tendrá la máquina Vagrant. Normalmente, Vagrant ya es capaz de detectar automáticamente el sistema.

* *config.vm.network*: sirve para configurar la red. Por defecto, si usamos VirtualBox se autoconfigura en modo NAT y con reenvío del puerto 22 al 2222, pero más adelante veremos cómo podemos definir redes privadas, públicas y reenviar otros puertos. En el punto anterior hemos visto un ejemplo sencillo de reenvío de puertos para exponer el puerto 80 de la máquina Vagrant.

* *config.vm.synced_folder*: permite definir las carpetas compartidas entre la instancia virtual y la máquina física. Por defecto, la carpeta del proyecto se mapea como */vagrant* dentro de la instancia. Este aspecto también lo trataremos con más detalle más adelante, pero en el punto anterior ya se ha visto cómo mapear otra carpeta.

* *config.vm.provider*: este bloque sirve para definir las especificaciones del *provider* (virtualizador). Cada *provider* admite distintos valores y configuraciones. Por ejemplo, en el popular VirtualBox se puede especificar la cantidad de RAM (*memory*), el número de núcleos (*cpus*) y si queremos que se abra la interfaz gráfica de VirtualBox (*gui*).

## Configuración SSH (config.ssh)

En este bloque se definen los parámetros de la conexión SSH, por ejemplo, la definición del certificado para realizar la conexión, la opción de conexión mediante usuario y contraseña, el puerto, etc. Normalmente no tendremos que preocuparnos de modificar este bloque del archivo.

La parte final de la configuración corresponde a los provisionadores, que también veremos con más detalle, pero que ahora, para dar una pequeña pincelada, permiten configurar la máquina creada. Esto nos permite no tener distintos boxes de Ubuntu según lo que queramos instalar, sino un único box (con el ahorro de espacio que ello implica) y definir las configuraciones internas mediante este aprovisionamiento.

Haciendo clic en el enlace podéis ver un ejemplo básico de archivo [Vagrantfile](Vagrantfile).

Una vez editado el archivo *Vagrantfile*, si queréis comprobar que no tiene errores sintácticos podéis usar el comando:

```bash
    vagrant validate
```

Si el archivo no tiene errores devolverá el siguiente mensaje:

```bash
    Vagrantfile validated successfully.
```

En caso contrario, mostrará un mensaje de error y el lugar donde encuentra el problema; cuidado, porque puede que el error esté antes:

```bash
    Vagrant failed to initialize at a very early stage:

    There is a syntax error in the following Vagrantfile. The syntax error message is reproduced below for convenience:

    /Users/cam/Documents/Vagrant/examen/Vagrantfile:9: syntax error, unexpected tIDENTIFIER, expecting keyword_end
    config.vm.provision "shell", inline: <<-SHELL
                               ^
    /Users/cam/Documents/Vagrant/examen/Vagrantfile:9: unterminated string meets end of file
```

[Volver al índice AA2](../README.md)

[Actividades para practicar](../X)
