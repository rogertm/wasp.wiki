## `abstract class User_Meta`

Podemos agregar _custom fields_ a la página de edición de cada usuario creando una nueva clase hija de `WASP\Users\User_Meta`.

### Wasp Cli

- [create:user_meta](cli/CommandCreateUserMeta.md)

```bash
php cli/wasp create:user_meta "Address"
```

### `wasp/classes/user-meta/class-wasp-user-meta-address.php`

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
Los campos personalizados definidos en el método `fields()` aparecerán en la pantalla de creación y edición de cada usuario.

Para recuperar el valor de cada campo se debe usar la función `get_user_meta()`.

```php
get_user_meta( $user_id, 'field_name', true );
```

### Referencias

- Hook [`show_user_profile`](https://developer.wordpress.org/reference/hooks/show_user_profile/).
- Hook [`edit_user_profile`](https://developer.wordpress.org/reference/hooks/edit_user_profile/).
- Hook [`user_new_form`](https://developer.wordpress.org/reference/hooks/user_new_form/).
- Hook [`personal_options_update`](https://developer.wordpress.org/reference/hooks/personal_options_update/).
- Hook [`edit_user_profile_update`](https://developer.wordpress.org/reference/hooks/edit_user_profile_update/).
- Hook [`user_register`](https://developer.wordpress.org/reference/hooks/user_register/).
- Function [`get_user_meta()`](https://developer.wordpress.org/reference/functions/get_user_meta/).
