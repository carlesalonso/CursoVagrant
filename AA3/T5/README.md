# Sincronización de carpetas

La sincronización de carpetas (*synced folders*) es el mecanismo con el que compartimos archivos entre el ordenador y la máquina Vagrant. De este modo podemos editar los archivos en nuestro ordenador, tenerlos almacenados, versionarlos, etc., pero probar su funcionamiento directamente en la instancia virtual sin tener que copiarlos.

Ya hemos visto al crear nuestros primeros entornos que la forma de compartir una carpeta es introduciendo la siguiente configuración en el archivo Vagrantfile:

```ruby
    Vagrant.configure(2) do |config|
        config.vm.box = "ubuntu/bionic64"
        config.vm.synced_folder "/web", "/var/www"
    end
```

Recordemos que normalmente los boxes ya traen configurada la compartición de la carpeta raíz del proyecto, que se mapea dentro de la instancia virtual con la ruta **/vagrant**. En caso de que un box concreto no lo haga y haya que mapear esta carpeta, simplemente hay que añadir la siguiente línea a la configuración:

```ruby
    config.vm.synced_folder ".", "vagrant"
```

Aquí conviene hacer un par de comentarios. El primero es que debéis recordar las rutas relativas y las absolutas. El "." representa el inicio de la ruta relativa (la carpeta del proyecto). Para acceder a carpetas que estén dentro de la carpeta del proyecto usaremos rutas relativas. En general, en un Vagrantfile **nunca usaremos rutas absolutas para las carpetas de nuestro ordenador** porque eso hará que solo funcione en nuestro equipo y, por tanto, es una mala práctica al compartir entornos de trabajo. Respecto a la carpeta creada en la instancia virtual, aquí sí es conveniente trabajar con rutas absolutas por comodidad.

Otra precaución a tener es no mapear nunca contra la carpeta **/home/vagrant**, que es la carpeta de usuario que se crea con la máquina. Si lo hacemos, nos encontraremos con que no podremos conectarnos por SSH. El motivo es que esa carpeta contiene el perfil de usuario de conexión y, al mapearla, perderíamos esos datos.

La sincronización de carpetas se puede hacer utilizando distintas opciones:

* Sincronización básica
* NFS
* SMB
* RSync

## Sincronización básica

Es una sincronización bidireccional que gestiona el provider (virtualizador). Su principal ventaja es la sencillez de configuración, pero tiene dos inconvenientes serios: por un lado, no todos los providers soportan este tipo de compartición (a nivel de hipervisor local, Hyper-V no lo hace) y, además, su rendimiento es mucho más lento que el de las demás alternativas.

## NFS

El protocolo NFS (Network File System) es uno de los métodos clásicos para la compartición de carpetas y archivos en entornos derivados de Unix, aunque también se puede utilizar en sistemas Windows. La ventaja de usar NFS es un incremento importante en velocidad respecto a la sincronización básica y, además, el hecho de que puede utilizarse entre sistemas, especialmente útil si trabajamos desplegando contra un servidor fuera de nuestra máquina de desarrollo.

Desde el punto de vista de la configuración, lo único que cambia a tener en cuenta es añadir el tipo nfs:

```ruby
config.vm.synced_folder ".", "/home/vagrant/files", type: "nfs"
```

Obviamente, es necesario que tanto la máquina virtual como el ordenador soporten NFS. En el caso de la máquina de desarrollo, debe ser el servidor. En ordenadores Windows, por defecto no funciona este tipo de sincronización e ignorará la directiva.

Un detalle importante es que, para usar NFS con VirtualBox, hay que definir una red privada o pública, ya que por NAT no se ven las dos máquinas.

Se pueden especificar más detalles de la compartición, como podéis ver en la documentación oficial [enlace a la documentación](https://www.vagrantup.com/docs/synced-folders/nfs.html)

## SMB

El protocolo SMB (Server Message Block) es el protocolo de compartición que utilizan los sistemas Windows, aunque también se ha popularizado en otros sistemas con el servicio Samba. Si utilizamos Hyper-V, será la forma de sincronizar carpetas entre el ordenador y la instancia Vagrant. También resulta más eficiente que la compartición básica.

La forma básica de compartir una carpeta mediante SMB es la siguiente:

```ruby
  config.vm.box = "ubuntu/bionic64"
  config.vm.synced_folder ".", "/vagrant", type: "smb"
end
```

**Para utilizar SMB en Windows es necesario tener privilegios de administración**. Una lista completa de las distintas opciones la podéis encontrar en [la documentación](https://www.vagrantup.com/docs/synced-folders/smb.html).

## RSync

El protocolo RSync es algo diferente y se utiliza cuando no se puede compartir una carpeta entre las dos máquinas con los métodos anteriores. La principal característica es que se trata de una sincronización en un solo sentido, del ordenador hacia la máquina virtual, y que no es permanente. Esto significa que sincroniza o bien al principio o cuando haya un cambio (si se configura así), pero no tenemos un mapeo permanente.

Para empezar a usar RSync, nuestro Vagrantfile solo necesita un parámetro adicional en la opción config.vm.synced_folder:

```ruby
config.vm.synced_folder ".", "/home/vagrant/files", type: "rsync"
```

Una característica es que permite excluir archivos o carpetas de la sincronización mediante la directiva *exclude*

```ruby
    Vagrant.configure("2") do |config|
        config.vm.synced_folder ".", "/vagrant", type: "rsync", rsync__exclude: ".git/"
    end
```

Del mismo modo que en los dos métodos anteriores, en la guía oficial de Vagrant encontraréis una explicación más detallada de los distintos argumentos [enlace a la documentación](https://www.vagrantup.com/docs/synced-folders/rsync.html).

[<< Volver al índice AA3](../README.md)

[>> AA3. Provisionadores](../T6)
