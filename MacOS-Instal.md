# Instalación de un servidor web en Mac OS (Intel)

Esta guía describe los pasos que he utilizado para hacer la instalación de las herramientas de desarrollo web que utilizo diariamente, si te es de utilidad puedes realizar los mismos pasos para configurar tu ambiente de desarrollo en tu Mac.

## Primeros pasos

Es necesario que se instale tanto _**Xcode Command Line Tools**_ como _**Homebrew**_, el primero se hace mediante el comando:
```
% xcode-select --install
```

El segundo se instala con el comando:
```
% /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

_**Homebrew**_ es un repositorio para Mac basado en git, una vez que se ha terminado la instalación puedes comprobar la versión usando el comando:
```
% brew --version
```

El resultado será como el siguiente:
```
Homebrew 3.6.4-33-gc49f2e8
Homebrew/homebrew-core (git revision eed30226216; last commit 2022-10-05)
```

En caso contrario es necesario ejecutar el comando `brew doctor` y seguir los pasos sugeridos para corregir cualquier error durante la instalación.

Este documento se ha creado siguiendo el manual de [aqui](https://getgrav.org/blog/macos-monterey-apache-multiple-php-versions) está página esta en construcción
