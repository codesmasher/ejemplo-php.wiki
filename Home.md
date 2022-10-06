## Instalar una versión distinta de PHP en Linux Mint

Antes de comenzar se debe agregar el repositorio de _Ondřej Surý PPA_ a la lista
```
$ sudo add-apt-repository ppa:ondrej/php
```

Actualizar el repositorio de programas
```
$ sudo apt update
```

Instalar las dependencias de Linux para la versión de `PHP`:
```
$ sudo apt install software-properties-common
```

Instalar la versión de `PHP`:
```
$ sudo apt install php8.1
```

Agregar `PHP` como modulo de _Apache2_
```
$ sudo apt install php8.0 libapache2-mod-php8.0
```

Reiniciar _Apache2_:
```
$ sudo systemctl restart apache2
```

### Instalar extensiones de `PHP`

Si deseas agregar una extensión que no se encuentra disponible por defecto en `PHP` puedes hacerlo siguiendo estos pasos:

Revisar la lista de modulos disponibles:
```
$ sudo apt-cache search php | grep php-
```

Una vez que se ha identificado el modulo deseado se debe hacer la instalación como en el ejemplo:
```
$ sudo apt install php8.1-pgsql
```
### Eliminar una versión de `PHP`

Para desinstalar una versión de `PHP` solo debe ejecutar el comando:
```
$ sudo apt remove --autoremove php8.1
```

## Cambiar entre versiones de PHP en Linux Ubuntu (Mint)

Es posible tener más de una versión de `PHP` instaladas en la computadora, con esto se puede hacer upgrades o downgrades al sistema sin necesidad de des instalar y reinstalar nuevamente el sistema. A continuación se describe los pasos para lograrlo:

1. Indentificar la versión que actualmente está en operación
```
$ php -v
```

2. Deshabilitar la versión que usa apache
```
$ sudo a2dismod php7.2
```

3. Habilitar la nueva versión
```
$ sudo a2enmod php7.0
```

4. Actualizar la versión del cli de `PHP`
```
$ sudo update-alternatives --set php /usr/bin/php7.0
```

Puedes revisar otras versiones de `PHP` instaladas en la computadora usando el comando
```
update-alternatives --config php
```

5. Si existen extensiones de `PHP` instaladas deben ser indicado para que puedan ser utilizadas
```
$ sudo update-alternatives --set phar /usr/bin/phar7.0
```

6. Por ultimo se debe reiniciar el servidor de apache2
```
$ sudo systemctl restart apache2
```

Puedes repetir el primer paso para verificar que los cambios fueron realizados.


***

Más contenido está por venir