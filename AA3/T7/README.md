# Plugins

Vagrant dispone de toda una serie de plugins para ampliar sus capacidades. Al ser una herramienta abierta, tanto empresas como desarrolladores individuales pueden crear extensiones para que Vagrant incorpore las funcionalidades que necesiten.

Una de las características de las extensiones de Vagrant es que se desarrollan en Ruby, el lenguaje en el que se ha programado Vagrant. Los programas que contienen el código, la documentación y las especificaciones tienen la extensión *.gem* y se llaman *gems*. Por tanto, una extensión de Vagrant será un archivo .gem.

Normalmente, para gestionar un programa y sus dependencias se usan herramientas; en el caso de Ruby, esta herramienta se llama *bundler*.

Lo primero que podemos hacer es ver la lista de extensiones o plugins que tenemos instalados en nuestro Vagrant:

![pluginlist](pics/pluginlist.png)

## Instalación de extensiones

Básicamente, para instalar extensiones tendremos dos métodos: usar un archivo local o instalarlas desde el repositorio RubyGems.

Para instalar una extensión local, es tan sencillo como indicar el nombre del archivo .gem (si no se encuentra en la carpeta desde la que estamos ejecutando, hay que indicarlo):

```bash
    vagrant plugin install pluginfile.gem
```

La segunda opción es instalar la extensión directamente desde RubyGems, el repositorio más popular de archivos .gem en Internet.

```bash
    vagrant plugin install nom-plugin
```

## Comandos básicos

Con el comando *vagrant plugin help* tenéis una lista de las distintas opciones, pero algunas de las más interesantes son:

* *vagrant plugin install*: instala una extensión.
* *vagrant plugin expunge*: elimina todas las extensiones instaladas.
* *vagrant plugin list*: muestra los plugins instalados.
* *vagrant plugin uninstall*: sirve para desinstalar una extensión.
* *vagrant plugin update*: permite actualizar una extensión.

## Buscando extensiones

Ya hemos dicho que podemos instalarlas directamente desde RubyGems (<https://rubygems.org/>) pero también podemos encontrar extensiones en GitHub, Bitbucket, etc. En el caso de GitHub, en el repositorio oficial de Vagrant se mantiene una lista de extensiones con sus repositorios [repositori plugins](https://github.com/hashicorp/vagrant/wiki/Available-Vagrant-Plugins).

## Ejemplo: instalando una extensión

Como ejemplo, instalaremos una extensión que mejora la gestión de las instancias Alpine. Consultando la lista de extensiones, vemos que se llama *vagrant-alpine*.

```bash
    vagrant plugin install vagrant-alpine
```

![PluginInstall](pics/pluginInstalled.png)

Podemos comprobar que se ha instalado correctamente con el comando *vagrant plugin list*:

![PluginAlpineInstalled](pics/pluginAlpine.png)

Si ahora abrimos un proyecto Alpine y lo cerramos, podemos comprobar que ahora sí se mapea correctamente la carpeta del proyecto hacia la carpeta */vagrant* de la máquina virtual. Asimismo, si hacemos *vagrant halt*, la máquina se apaga correctamente sin necesidad de forzarla.

[<< Volver al índice AA3](../README.md)

[>> AA3. Ejercicios resueltos](../X)
