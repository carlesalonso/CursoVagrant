# Aprovisionamiento por scripts

Cuando hablamos de aprovisionar, lo que planteamos es configurar la máquina en el momento de levantarla con *vagrant up*. El objetivo del aprovisionamiento es poder personalizar la máquina Vagrant a partir de un box más genérico, lo que nos ahorra tener muchos boxes instalados.

Cuando se aprovisiona, algunas de las acciones que realizaremos serán: instalar software, modificar configuraciones o realizar cambios en el sistema operativo.

Más adelante veremos que existen herramientas específicas de aprovisionamiento que no son exclusivas de Vagrant, sino que se utilizan para la configuración de sistemas. Algunas de estas herramientas son Ansible, Chef, Puppet o Salt.

De todos modos, una primera forma de aprovisionar nuestros entornos será usar el lenguaje de scripts del sistema operativo específico; en nuestros ejemplos, como trabajamos con entornos Linux, será shell.

Para definir el bloque de aprovisionamiento se utiliza la siguiente definición:

```ruby
    config.vm.provision "shell"
```

A partir de aquí se pueden definir configuraciones *inline*:

```ruby
    config.vm.provision "shell", inline: "sudo apt update -y"
```

O utilizar una configuración en bloque:

```ruby
    config.vm.provision "shell", inline: <<-SHELL
        sudo yum install python  -y -q
        sudo hostnamectl set-hostname python
        sudo timedatectl set-timezone Europe/Madrid
        SHELL
```

Este modelo en bloque es más legible, pero para configuraciones más complejas sería mucho más cómodo utilizar scripts. Para ello, el formato es como el del siguiente ejemplo, donde usamos un script inline dentro del Vagrantfile.

```ruby
    $installscript = <<-SCRIPT
    sudo apt update -y
    sudo apt install -y nginx
    SCRIPT

    config.vm.provision "shell", inline: $installscript
```

Pero uno de los principios del desarrollo es el DRY (don't repeat yourself) y, con los scripts inline, me veo obligado a repetir las mismas líneas en varios Vagrantfile. Sería mucho más práctico escribir los scripts en archivos y lanzarlos durante el aprovisionamiento:

```ruby
    config.vm.provision :shell do |shell|
      shell.path = "install.sh"
    end
```

En este caso, el script se encuentra en la carpeta de configuración del proyecto. Si estuviera en un servidor externo, deberíamos especificar su ruta, por ejemplo *example.com/scripts/install.sh*.

Si hay que pasar argumentos, se pueden pasar de la siguiente manera:

```ruby
    config.vm.provision :shell do |shell|
      shell.inline = "echo $1"
    shell.args =["hola mundo"]
    end
```

El aprovisionamiento se realiza por defecto la primera vez que se crea la instancia con *vagrant up*. Esto significa que con los reload o si hacemos *vagrant halt* y después *vagrant up*, por defecto no se vuelve a aprovisionar, salvo que forcemos el aprovisionamiento con el argumento --provision. Si tenemos la máquina encendida y solo queremos volver a lanzar el aprovisionamiento porque, por ejemplo, hemos cambiado algo, haremos:

```bash
    vagrant provision
```

[Aquí](https://github.com/carlesalonso/vagrant-demo-web) podéis ver un repositorio que contiene un proyecto Vagrant con aprovisionamiento por script.

[<< Volver al índice AA3](../README.md)

[>> AA3. Entornos multimáquina](../T3)
