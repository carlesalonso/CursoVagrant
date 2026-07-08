# Entornos multimáquina

## Creación del entorno

Podemos utilizar Vagrant para definir entornos con más de una máquina. Esto nos permite desplegar, desde un solo archivo Vagrantfile, un entorno de desarrollo que, igual que el de producción, tenga por ejemplo un servidor con la función de servidor de aplicaciones y un segundo servidor de base de datos.

El archivo Vagrantfile tiene un bloque *config* que engloba todas las configuraciones. Dentro de él tendremos un bloque para cada una de las máquinas virtuales que queramos definir. Es importante definir un nombre para cada máquina, para poder identificarlas posteriormente en acciones como el aprovisionamiento o la conexión por SSH. Por ejemplo:

```ruby
    Vagrant.configure("2") do |config|
        # Configure first machine
        config.vm.define "vm1" do |vm1|
        end
        # Configure second web machine
        config.vm.define "vm2" do |vm2|
        end
        # Configure third machine
        config.vm.define "vm3" do |vm3|
        end
    end
 ```

## Conexión SSH

Si necesitamos conectarnos a las máquinas de este entorno múltiple, habrá que especificar a cuál de ellas queremos hacerlo; de hecho, si simplemente escribimos *vagrant ssh*, nos preguntará a cuál de las máquinas específicas se debe realizar la conexión.

Por tanto, la forma habitual de conectarnos será:

```bash
    vagrant ssh vm1
```

## Comunicación entre máquinas

Normalmente, definiremos una red privada para que las máquinas se comuniquen utilizando direcciones estáticas, tal como se hará posteriormente en el entorno de producción. También lo podemos hacer con direcciones públicas (bridged).

Un ejemplo sería algo como esto:

```ruby
    Vagrant.configure("2") do |config|
        config.vm.define "vm1" do |vm1|
            vm1.vm.box = "ubuntu/bionic64"
            vm1.vm.network "private_network", ip: "10.0.0.11"
        end
        config.vm.define "vm2" do |vm2|
            vm2.vm.box = "ubuntu/bionic64"
            vm2.vm.network "private_network", ip: "10.0.0.12"
        end
    end
```

**Fijaos en que ahora, dentro del bloque de cada instancia, se empieza con el nombre de la máquina virtual.**

## Control de las distintas máquinas

Si hacemos *vagrant up* se levantarán todos los entornos simultáneamente, aunque es posible invocar únicamente una sola máquina con *vagrant up nombre*.

Si editamos el archivo Vagrantfile para modificar las características de una sola máquina, no hará falta recargar todas las instancias del entorno, sino únicamente la afectada, con *vagrant reload nombre*.

Otros comandos como *vagrant status* también se pueden aplicar únicamente a una de las máquinas.

Para finalizar, *vagrant halt* detendrá todo el entorno, del mismo modo que *vagrant destroy* eliminará todas las máquinas creadas por el archivo Vagrantfile. Aunque también podremos aplicar los comandos a una sola de ellas.

Como curiosidad, no solo podemos especificar el nombre de la instancia virtual a la que queramos aplicar un comando; también podemos usar el comando refiriéndonos a varias máquinas, por ejemplo:

```bash
    vagrant reload web1 web2 web3
```

E incluso, utilizando expresiones regulares, en este caso el comando anterior quedaría así:

```bash
    vagrant reload /web\d/
```

## Aprovisionamiento

En lo que respecta al aprovisionamiento de las distintas máquinas, utilizaremos scripts que permitirán desplegar los entornos específicos, tal como se puede ver en el siguiente ejemplo:

```ruby
    Vagrant.configure("2") do |config|
        # Configurar primera VM
        config.vm.define "vm1" do |vm1|
            vm1.vm.box = "ubuntu/bionic64"
            vm1.vm.network "private_network", ip: "10.0.0.10"
            vm1.vm.provision :shell do |shell|
                shell.path = "vm1Provision.sh"
            end
        end
        # Configurar segunda VM
        config.vm.define "vm2" do |vm2|
            vm2.vm.box = "ubuntu/bionic64"
            vm2.vm.network "private_network", ip: "10.0.0.11"
            vm2.vm.provision :shell do |shell|
                shell.path = "vm2Provision.sh"
            end
        end
    end
```

[<< Volver al índice AA3](../README.md)

[>> AA3. Gestión de boxes](../T4)
