# Comandos básicos

La documentación oficial está disponible en:

[docs.vagrantup.com](http://docs.vagrantup.com)

Ahora veremos los primeros comandos de Vagrant que necesitaremos para empezar a trabajar; otros los iremos viendo en los temas posteriores.

## Help

Vagrant funciona desde la terminal y tiene toda una serie de comandos y argumentos. Para ver las opciones disponibles, resulta muy útil consultar la ayuda:

```bash
vagrant -h

Usage: vagrant [options] <command> [<args>]

    -v, --version                    Print the version and exit.
    -h, --help                       Print this help.

Common commands:
  Common commands:
     box             manages boxes: installation, removal, etc.
     cloud           manages everything related to Vagrant Cloud
     destroy         stops and deletes all traces of the vagrant machine
     global-status   outputs status Vagrant environments for this user
     halt            stops the vagrant machine
     help            shows the help for a subcommand
     init            initializes a new Vagrant environment by creating a Vagrantfile
     login           
     package         packages a running vagrant environment into a box
     plugin          manages plugins: install, uninstall, update, etc.
     port            displays information about guest port mappings
     powershell      connects to machine via powershell remoting
     provision       provisions the vagrant machine
     push            deploys code in this environment to a configured destination
     rdp             connects to machine via RDP
     reload          restarts vagrant machine, loads new Vagrantfile configuration
     resume          resume a suspended vagrant machine
     snapshot        manages snapshots: saving, restoring, etc.
     ssh             connects to machine via SSH
     ssh-config      outputs OpenSSH valid configuration to connect to the machine
     status          outputs status of the vagrant machine
     suspend         suspends the machine
     up              starts and provisions the vagrant environment
     upload          upload to machine via communicator
     validate        validates the Vagrantfile
     version         prints current and latest Vagrant version
     winrm           executes commands on a machine via WinRM
     winrm-config    outputs WinRM configuration to connect to the machine


For help on any individual command run `vagrant COMMAND -h`

Additional subcommands are available, but are either more advanced
or not commonly used. To see all subcommands, run the command
`vagrant list-commands`.
```

Para los distintos comandos podemos obtener la ayuda disponible añadiendo "-h" al final. Por ejemplo, si queremos conocer con más detalle las opciones de gestión de los boxes, haríamos:

```bash
    vagrant box -h
    vagrant help box
```

También podemos buscar ayuda específica para un comando, por ejemplo:

```bash
    vagrant box add -h
```

## version

Este comando sirve para conocer la versión de Vagrant que habéis instalado e informa de si es la última versión disponible.

```bash
    $vagrant version
        Installed Version: 2.2.4
        Latest Version: 2.2.4
```

## box

El comando *box* permite gestionar los distintos boxes en nuestro sistema. Se pueden instalar, actualizar, borrar y eliminar versiones antiguas. Aunque más adelante lo veremos con más detalle, ahora explicaremos las opciones más habituales.

* *vagrant box add* nom_del_box: descarga el box en nuestro equipo para poder utilizarlo.

* *vagrant box list*: lista todos los boxes que tenemos descargados en el equipo.

* *vagrant box outdated*: permite comprobar si el box está desactualizado.

* *vagrant box prune*: borra las versiones antiguas de los boxes instalados. Es importante tener claro que, cuando se descargan actualizaciones, no se eliminan por defecto los boxes anteriores. Por tanto, conviene hacer esta acción para liberar espacio en disco.

* *vagrant box remove* nom_del_box: borra el box indicado.

## init

Sirve para inicializar el archivo Vagrantfile, que será la base del proyecto. Existen varias formas de realizar esta inicialización:

```bash
    vagrant init
```

Esto genera un archivo esqueleto sin definir qué box utilizaremos; resulta útil para ver todas las opciones que contiene un archivo Vagrantfile, que no es más que un programa en Ruby.

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version (we support older styles for
# backwards compatibility). Please don't change it unless you know what
# you're doing.
Vagrant.configure("2") do |config|
  # The most common configuration options are documented and commented below.
  # For a complete reference, please see the online documentation at
  # https://docs.vagrantup.com.

  # Every Vagrant development environment requires a box. You can search for
  # boxes at https://vagrantcloud.com/search.
  config.vm.box = "base"

  # Disable automatic box update checking. If you disable this, then
  # boxes will only be checked for updates when the user runs
  # `vagrant box outdated`. This is not recommended.
  # config.vm.box_check_update = false

  # Create a forwarded port mapping which allows access to a specific port
  # within the machine from a port on the host machine. In the example below,
  # accessing "localhost:8080" will access port 80 on the guest machine.
  # NOTE: This will enable public access to the opened port
  # config.vm.network "forwarded_port", guest: 80, host: 8080

  # Create a forwarded port mapping which allows access to a specific port
  # within the machine from a port on the host machine and only allow access
  # via 127.0.0.1 to disable public access
  # config.vm.network "forwarded_port", guest: 80, host: 8080, host_ip: "127.0.0.1"

  # Create a private network, which allows host-only access to the machine
  # using a specific IP.
  # config.vm.network "private_network", ip: "192.168.33.10"

  # Create a public network, which generally matched to bridged network.
  # Bridged networks make the machine appear as another physical device on
  # your network.
  # config.vm.network "public_network"

  # Share an additional folder to the guest VM. The first argument is
  # the path on the host to the actual folder. The second argument is
  # the path on the guest to mount the folder. And the optional third
  # argument is a set of non-required options.
  # config.vm.synced_folder "../data", "/vagrant_data"

  # Provider-specific configuration so you can fine-tune various
  # backing providers for Vagrant. These expose provider-specific options.
  # Example for VirtualBox:
  #
  # config.vm.provider "virtualbox" do |vb|
  #   # Display the VirtualBox GUI when booting the machine
  #   vb.gui = true
  #
  #   # Customize the amount of memory on the VM:
  #   vb.memory = "1024"
  # end
  #
  # View the documentation for the provider you are using for more
  # information on available options.

  # Enable provisioning with a shell script. Additional provisioners such as
  # Puppet, Chef, Ansible, Salt, and Docker are also available. Please see the
  # documentation for more information about their specific syntax and use.
  # config.vm.provision "shell", inline: <<-SHELL
  #   apt-get update
  #   apt-get install -y apache2
  # SHELL
end
```

Normalmente iniciaremos el proyecto eligiendo un box concreto; para hacerlo, habrá que ejecutar:

```bash
    vagrant init nom_del_box
    vagrant init generic/alpine39
```

La diferencia es que ahora, en la línea correspondiente al box, ya se define cuál se utilizará.

 ```ruby
     config.vm.box = "generic/alpine39"
```

Sin embargo, a menudo no necesitamos todas las opciones del archivo, sino que simplemente queremos configurar nosotros mismos lo que necesitamos. Para conseguirlo, utilizaremos el argumento *"-m"*:

```bash
    vagrant init -m generic/alpine39
```

## status y global-status

Sirve para conocer el estado de la máquina Vagrant, de forma que nos dirá si está en funcionamiento (*running*), apagada (*poweroff*) o suspendida (*halted*).

En el caso de global-status, obtenemos el estado de todas las máquinas Vagrant que tengamos en nuestro equipo.

## up

Con este comando arrancaremos un entorno Vagrant. Este proceso puede implicar descargar el box si no se encuentra o si no está actualizado. Una vez hecho esto, desplegará el entorno con las opciones definidas en el archivo Vagrantfile y finalmente aprovisionará la máquina.

Dispone de varios argumentos, pero para el funcionamiento básico no los utilizaremos, así que los comentaremos más adelante.

## halt

Detiene la máquina, del mismo modo que podemos detener una máquina virtual desde el virtualizador. Cuando una máquina no se detiene, por ejemplo porque un proceso no lo permite, tenemos la opción de forzar la detención, pero debemos tener claro que se pueden perder datos (equivale a desconectar la alimentación de un ordenador).

```bash
    vagrant halt
    vagrant halt --force
```

## suspend

A diferencia del comando *halt*, aquí se guarda el estado de la máquina, de manera que cuando se vuelva a iniciar estará exactamente en el mismo estado en que se dejó. Equivale a pausar la máquina en el virtualizador.

## resume

Servirá para recuperar una máquina que ha sido suspendida.

## destroy

Detiene y elimina la máquina Vagrant. Esto suele hacerse periódicamente porque veremos que no guardaremos datos persistentes dentro de la máquina y así liberamos espacio, además de asegurarnos de trabajar sobre una instancia limpia.

## reload

Con frecuencia modificaremos el archivo Vagrantfile con la instancia Vagrant en ejecución. Si queremos aplicar los cambios utilizaremos este comando, que básicamente hace un *halt* y un *up* para aplicar los cambios. Al recargar podemos elegir aplicar o no el aprovisionamiento; esto se hace por si no queremos volver a ejecutar un script de aprovisionamiento porque ya se ha ejecutado antes.

```bash
    vagrant reload --provision
    vagrant reload --no-provision
```

### ssh

Si necesitamos entrar en la máquina Vagrant, el método por defecto será mediante el protocolo SSH. Además, se genera el par de claves pública/privada, por lo que no hará falta autenticarse con usuario y contraseña. El usuario dentro de la instancia se llama **vagrant**.

[<< Volver al índice AA2](../README.md)

[>> Primeros pasos](../T3)
