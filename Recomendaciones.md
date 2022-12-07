# Recomendaciones PHP-FIG

Este documento resume varias de las recomendaciones del [PHP Framework Interop Group](https://www.php-fig.org/) para el desarrollo en PHP.

## PSR-1: Estándar Básico de Código

### Archivos PHP

El código PHP debe usar siempre las etiquetas `<?php ?>` o `<?= ?>` y ninguna otra variación.

Los archivos deben usar la codificación **_UTF-8_** sin **_BOM_**.

Se debe manejar archivos independientes entre la lógica del programa contra la declaración de _funciones_, _constantes_, _clases_ entre otros. Para identificar los tipos de archivos se utiliza el concepto de _"side effects"_ es decir aquellas operaciones en las que: se genera una salida, se utiliza `require` o `include`, se crea una conexión a servicios externos, modifica el archivo **_ini_**, lanzar lanzar mensajes de error o excepciones, modifica variables globales y/o estáticas, leer desde un archivo, etc.

### Nombres para `class` y `namespace`

Se recomienda el uso de `namespace` y de un archivo de tipo _autoloading_ (revisar la recomendación PSR-4). Recordar que cada clase es un archivo en si mismo y único dentro del `namespace` al que pertenece.

Los nombres de la clases debe ser declaradas en `StudlyCaps`. Ejemplo:

```
<?php
// A partir de PHP 5.3
class Vendor\Model;

class MyClass
{
    // ...
}
```

### Constantes de clase, propiedades y métodos

* Las constantes deben ser declaradas en _UPPER_CASE_ (mayúsculas), usar guion bajo como separador entre palabras.
* Los métodos deben ser declarados usando `camelCase()`.
* Las propiedades quedan a consideración del programador, siendo la forma `$under_score` la recomendación.
