# Ejercicios resueltos

1. Crear un entorno a partir de un box que tengáis, por ejemplo bionic64. Definiremos una red privada, asignando la IP 192.168.168.100. Una vez levantado el entorno, conéctate por SSH e instala apache2. Comprueba cómo, desde el navegador de vuestro ordenador, al poner la IP anterior aparece la página predeterminada de Apache. [Solución](solucions/exercici1.md)

1. Definir un entorno a partir del box de bionic64 que tengáis, el cual aprovisionaremos con un script llamado *bootstrap.sh* que deberá instalar nginx y crear un enlace simbólico entre la carpeta *web*, donde tendréis un archivo *index.html*, y la carpeta */var/www*. [Solución](solucions/exercici2.md)

1. Crear un entorno con dos máquinas Apache2; el contenido HTML de cada página estará en dos carpetas, web1 y web2. Ambas máquinas usarán red privada (192.168.100.100 y 192.168.100.102) y se aprovisionarán mediante un script que puede basarse en el del ejercicio anterior. Es necesario que el index.html de la primera máquina tenga un hipervínculo para acceder a la página web del segundo servidor. Para poder usar el mismo script en ambas máquinas, mapearemos la carpeta correspondiente al contenido web (web1 y web2) a /srv/web.
[Solución](solucions/exercici3.md)

[<< Volver al índice AA3](../README.md)
