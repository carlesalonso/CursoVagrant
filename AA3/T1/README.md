# Redes

Aquí veremos las distintas opciones de red que ofrece Vagrant. Cuando usamos VirtualBox o VMware como virtualizadores, el modo de red predeterminado es NAT, lo que significa que la instancia virtual puede salir a Internet a través de la máquina física, pero sin que ambas puedan comunicarse entre sí. Es el modo más sencillo porque el virtualizador proporciona configuración de red automática a los equipos cliente.

## Reenvío de puertos

Como hemos dicho, en el modo predeterminado la instancia virtual es invisible tanto para el equipo anfitrión como, por supuesto, para el resto de la red. Si queremos conectarnos a la máquina virtual porque estamos implementando un servidor web, LDAP o lo que sea, necesitamos hacer visibles puertos concretos de la máquina Vagrant. Para ello usaremos el reenvío de puertos. El procedimiento es bastante sencillo: editaremos el archivo Vagrantfile y añadiremos la siguiente línea a la configuración:

```ruby
    config.vm.network "forwarded_port", guest: 80, host: 8000
```

Aquí estamos diciendo que redirigimos el puerto 80 de la máquina Vagrant al puerto 8000 de la máquina física, de manera que, si queremos ver el servicio web de la instancia virtual, podremos utilizar el navegador de la máquina física accediendo a [*http://localhost:8000*](xarxes.md).

Un problema que puede darse si trabajamos con varios entornos Vagrant a la vez es que intenten usar el mismo puerto de la máquina física. Si queremos evitar colisiones, se puede añadir el parámetro *auto_correct*, que comprobará los conflictos al arrancar la máquina y nos avisará del nuevo puerto asignado.

```ruby
    config.vm.network "forwarded_port", guest: 80, host: 8000, auto_correct: true
```

## Redes privadas

El modelo de red privada se corresponde con el modo "host-only" de VirtualBox. Las redes privadas sirven para definir una red interna que permitirá que dos o más máquinas Vagrant puedan comunicarse; por ejemplo, podríamos tener una haciendo el papel de servidor web y la otra de servidor de base de datos.

Cuando definimos una red privada, tendremos dos interfaces en la máquina Vagrant: la correspondiente a la configuración NAT, que es la que permite comunicarse con Internet, y una red privada. Esta red privada la podremos definir con servidor DHCP, de manera que no tendremos que preocuparnos de asignar direcciones, o veremos que también podemos hacer asignaciones estáticas.

Aquí vemos un ejemplo de archivo Vagrantfile para definir una red privada:

```ruby
    Vagrant.configure("2") do |config|
    config.vm.box = "generic/ubuntu1804"
    config.vm.network "private_network", type: "dhcp"
    end
```

Una vez iniciada la máquina, si nos conectamos por SSH y miramos la configuración de red, veremos algo similar a esto:

![private network](pics/privateNetwork1.png)

Donde eth0 corresponde a la interfaz configurada con NAT y eth1 a la red privada.

Con una red privada no hace falta redirigir puertos, ya que la máquina Vagrant y la máquina física comparten red; de esta manera, si quisiéramos conectarnos al servicio web de la máquina Vagrant, simplemente podríamos acceder a [*http://172.28.128.3*](xarxes.md)

Del mismo modo, podemos definir la configuración de forma estática:

```ruby
    Vagrant.configure("2") do |config|
    config.vm.box = "generic/ubuntu1804"
    config.vm.network "private_network", ip: "10.10.10.10"
    end
```

## Redes públicas

Es el modelo que corresponde al *adaptador puente* de VirtualBox; esto significa que la máquina Vagrant tendrá una dirección IP de la red local en la que estemos. Esta configuración es útil si necesitamos que sea visible desde fuera de la máquina física. Del mismo modo que en la configuración anterior, podremos tener dos opciones: utilizar DHCP (siempre que la red disponga de un servidor de configuración de red) o configuración estática.

Si tenemos más de un adaptador de red, en el momento del arranque nos preguntará cuál de los disponibles queremos asignar, o también se puede hacer por código:

```ruby
    Vagrant.configure("2") do |config|
    config.vm.box = "ubuntu/bionic64"
    config.vm.network "public_network", type: "dhcp", bridge: "en0: Wi-Fi (AirPort)"
```

También se puede configurar de forma estática, pero hay parámetros que hay que aprovisionar en la configuración de la máquina.

[<< Volver al índice AA3](../README.md)

[>> AA3. Aprovisionamiento por scripts](../T2)
