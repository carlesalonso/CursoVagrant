# Introducción a Vagrant

Vagrant es una herramienta pensada para simplificar la tarea de crear entornos virtuales de desarrollo. Cuando se programa, es muy importante desarrollar en un entorno con las mismas características que el de producción; por ejemplo, cuando se crean aplicaciones web en PHP, es necesario utilizar la misma versión tanto en desarrollo como en producción para evitar problemas de incompatibilidad, instrucciones que cambian, etc.

![Works in my machine](pics/WorkInMyMachine.png)

El problema es que, si trabajamos con distintos entornos de producción, habría que ir modificando las configuraciones de nuestro ordenador para adaptarlo a cada caso. La solución para evitarlo es la virtualización. Usando máquinas virtuales puedo recrear en mi equipo un sistema que tenga las mismas características: sistema operativo, framework, etc., que la máquina donde finalmente se ejecutará la aplicación.

Configurar entornos virtuales puede ser una tarea compleja y repetitiva, así que nos gustaría disponer de alguna herramienta que nos permitiera desplegar estos entornos virtuales de una forma sencilla y automatizable.

Vagrant es una herramienta que nos permitirá realizar esta automatización de entornos virtuales, situándose en una capa superior a los virtualizadores, de manera que simplifica estas tareas de automatización y despliegue. Permite aprovisionar entornos virtuales sobre VirtualBox, Hyper-V, VMware y Parallels en entornos locales, y sobre entornos remotos como AWS, Azure o Digital Ocean.

Siguiendo la filosofía de definir la infraestructura como código (IaC), Vagrant, desarrollada en Ruby por Mitchell Hashimoto en 2010 como una herramienta de código abierto y multiplataforma, no solo permite gestionar los entornos virtuales mediante un archivo de configuración (Vagrantfile), sino que también permite aprovisionar los entornos creados con herramientas como Ansible, Chef, Puppet y Salt, o directamente mediante scripts.

Para entender el modelo de funcionamiento de Vagrant, este esquema resulta bastante esclarecedor:

![Vagrant map](pics/vagrantMap.png)

Los *providers* son los sistemas donde se ejecutará la aplicación, que como hemos mencionado antes son los virtualizadores más habituales.

Los *boxes* son las plantillas a partir de las cuales se desplegarán las máquinas Vagrant. Podríamos decir que son como los OVA que se han popularizado en el mundo de la virtualización.

Los *provisioners* son las herramientas que nos permitirán personalizar el entorno. Esto es importante porque imaginemos que estamos desarrollando para servidores Ubuntu Server, pero con distintas configuraciones (Apache o Nginx, PHP o Python, etc.). Si tuviéramos que disponer de un box para cada caso, los requisitos de almacenamiento se dispararían. Es mucho más práctico disponer de un box común para todos y personalizarlo en el momento de crear el entorno, pero no queremos hacerlo a mano cada vez; ahí es donde entran los provisioners para automatizar estas acciones.

El archivo *Vagrantfile* será donde tendremos la definición concreta del entorno. Es un archivo en formato Ruby.

Por último, Vagrant nos proporciona un conjunto de comandos para gestionar el proceso, de manera que también se puede automatizar mediante scripts.

Uno de los aspectos más potentes de Vagrant es la flexibilidad a la hora de utilizar boxes. Podemos crearlos nosotros, pero HashiCorp, la compañía que da soporte a Vagrant, ofrece una nube desde la que podremos descargar y publicar boxes. Tiene distintos planes, desde el gratuito para publicar boxes públicos hasta planes de pago para mantener nuestros boxes de forma privada.

![Vagrant Cloud](pics/vagrantCloud.png)

De todos modos, podemos descargar un box simplemente indicando la URL, sin necesidad de que esté alojado en Vagrant Cloud.

[<< Volver al índice principal](../README.md)

[>> AA2. Uso básico de Vagrant](../AA2/)
