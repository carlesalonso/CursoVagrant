# Ejercicio 02

Si no se había configurado previamente:

> vagrant init -m /alpine/alpine64

Arrancar la máquina y conectarse:

> vagrant up
>
> vagrant ssh

Instalar Apache:

>alpine:~$ sudo apk update
>
>alpine:~$ sudo apk add apache2
>
>alpine:~$ sudo rc-service apache2 start

Editar el archivo Vagrantfile:

```ruby
     Vagrant.configure("2") do |config|
        config.vm.box = "alpine/alpine64"
        config.vm.network "forwarded_port", guest: 80, host: 8080
    end
```

> vagrant reload

Podemos comprobar que funciona escribiendo la siguiente URL en el navegador: localhost:8080
