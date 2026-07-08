# Aprovisionadores

Ya hemos visto anteriormente cómo aprovisionar un entorno Vagrant, en este caso Linux, utilizando comandos de bash inline o scripts, pero es habitual usar herramientas de gestión para realizar estas tareas, sobre todo en entornos más complejos.

Existen varias herramientas de este tipo que no solo sirven para Vagrant, sino que pueden utilizarse en otros entornos. La ventaja de usar estas herramientas es que son multiplataforma y modulares, de manera que los esquemas de aprovisionamiento son altamente reutilizables. Las más populares son:

* Ansible
* Chef
* Salt
* Puppet

Algunas de estas herramientas, como Chef o Puppet, requieren que la máquina cliente tenga un agente instalado; por eso, habitualmente hay que utilizar boxes que ya vengan configurados para el provisionador específico. Otras, como Ansible (quizá la más popular hoy en día), no necesitan estos agentes, ya que configuran la instancia vía SSH.

La mayor parte de estas herramientas está pensada para trabajar desde ordenadores Linux o Mac. Por suerte, ahora con Windows 10 podemos utilizar WSL para trabajar en las mismas condiciones.

Cabe destacar que no son herramientas específicas de Vagrant: son herramientas para automatizar los despliegues de sistemas, permitiendo utilizar código para implementar infraestructuras complejas, tanto en servidores on-premise como en la nube (AWS, Azure o Google Cloud).

[<< Volver al índice AA3](../README.md)

[>> AA3. Plugins](../T7)
