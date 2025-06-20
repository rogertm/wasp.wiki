## `$ php cli/wasp create:user_meta`

### Descripción

Crea una nueva clase de *User Meta* utilizando stubs y la configuración del proyecto.


### Uso

```bash
create:user_meta [options] [--] <name> [<project>]
```

### Argumentos

- `name` Nombre del campo *User Meta* (ej: "My Custom Field")
- `project`  Slug del proyecto donde se debe crear el campo *User Meta* (ej: `wasp-child`). El valor predeterminado es `wasp`.


### Opciones

- `--dry-run`  Si se especifica, solo simula la creación sin escribir archivos.
- `-h, --help` Muestra la ayuda para este comando.

### Ejemplo

```bash
php cli/wasp create:user_meta "Address"
```

Crea un archivo en `wasp/classes/user-meta/class-wasp-term-meta-address.php` con la siguiente estructura:

```php
<?php
namespace WASP\Users;

use WASP\Users\User_Meta;

class User_Meta_Address extends User_Meta
{
    public function fields()
    {
        $fields = array(
            // Define your custom fields here...
        );

        return apply_filters('wasp_address_user_meta_fields', $fields);
    }
}
```

Se escribe una linea de inicialización de la clase en `wasp/inc/classes.php`:

```php
new WASP\Users\User_Meta_Address;
```