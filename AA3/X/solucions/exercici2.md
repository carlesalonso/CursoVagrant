# Ejercicio 2

En primer lugar, el archivo Vagrantfile:

```ruby
    Vagrant.configure("2") do |config|
        config.vm.box = "ubuntu/ubuntu1804"
        config.vm.box_check_update = false
        config.vm.provision "shell", path: "bootstrap.sh"
    end
```

Y el archivo correspondiente al script:

```bash
    #!/bin/bash
    sudo apt update
    sudo apt install nginx -y
    sudo ln -fs /vagrant/web /var/www
```
