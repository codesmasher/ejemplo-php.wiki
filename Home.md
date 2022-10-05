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