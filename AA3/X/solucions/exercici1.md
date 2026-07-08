# Soluciones

## Ejercicio 1

En primer lugar vemos cómo quedaría el archivo Vagrantfile:

```ruby
    Vagrant.configure("2") do |config|
        config.vm.box = "generic/ubuntu1804"
        config.vm.box_check_update = false
        config.vm.network "private_network", ip: "192.168.168.100"
        config.vm.synced_folder ".", "/vagrant"
    end
```

Una vez configurado, entramos con ```vagrant ssh``` y, una vez dentro, instalamos Apache2:

```bash
    sudo apt update
    sudo apt install apache2 -y
```

Una vez instalado, comprobamos con el navegador que podemos conectarnos directamente a la IP asignada.

![Conexión a página](pics/exercici1.png)
