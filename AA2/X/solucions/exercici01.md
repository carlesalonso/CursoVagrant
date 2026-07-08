# Solución

Iniciar y levantar la máquina:

> vagrant init -m alpine/alpine64
>
> vagrant up

Vagrantfile:

```ruby
    Vagrant.configure("2") do |config|
        config.vm.box = "alpine/alpine64"
    end
```

Usuario de conexión SSH:

> alpine:~$ id
>
> uid=1000(vagrant) gid=1000(vagrant) groups=10(wheel),1000(vagrant)

Comprobación de la carpeta compartida predeterminada (default synced folder):

> alpine:~$ ls /vagrant/
>
> Vagrantfile

Cerrar la conexión SSH:

> alpine:~$ exit

Comprobar el estado de la máquina:

> vagrant status
>
> default                   running (virtualbox)

Detener la máquina y comprobar que no permite detenerse (observar el error):

> vagrant halt
>
> vagrant status
>
> bash: line 4: shutdown: command not found

Forzar la detención de la máquina:

> vagrant halt -f
