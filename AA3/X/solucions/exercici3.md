# Ejercicio 3

En primer lugar definimos el archivo Vagrantfile:

```ruby
    Vagrant.configure("2") do |config|
        config.vm.define "vm1" do |vm1|
            vm1.vm.box = "ubuntu/bionicl64"
            vm1.vm.network "private_network", ip: "192.168.100.100"
            vm1.vm.synced_folder "web/web1", "/srv/web"
            vm1.vm.provision :shell do |shell|
                shell.path = "bootstrap.sh"
            end
        end
        config.vm.define "vm2" do |vm2|
            vm2.vm.box = "ubuntu/bionic64"
            vm2.vm.network "private_network", ip: "192.168.100.102"
            vm2.vm.synced_folder "web/web2", "/srv/web"
            vm2.vm.provision :shell do |shell|
                shell.path = "bootstrap.sh"
            end
        end
    end
```

El archivo *bootstrap.sh* sería similar al del ejercicio 2.

```bash
    #!/bin/bash
    sudo apt update
    sudo apt install nginx -y
    sudo ln -fs /srv/web /var/www
```

Los archivos HTML correspondientes a los dos servidores podrían ser:

```html
    <html>
        <head>
            <title>vm1</title>
        <head>
        <body>
            <h1> Servidor VM1 </h1>
            <a href="http://192.168.100.102/web">Ir a VM2</a>
        </body>
    </html>
```

```html
    <html>
        <head>
            <title>vm2</title>
        <head>
        <body>
            <h1> Servidor VM2 </h1>
            <a href="http://192.168.100.100/web">Ir a VM1</a>
        </body>
    </html>
```
