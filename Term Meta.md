## `abstract class Term_Meta`

Para agregar _custom fields_ a las [[taxonomías|Taxonomy]] debemos crear una clase hija de `WASP\Terms\Term_Meta`.

### Wasp Cli

- [create:term_meta](cli/CommandCreateTermMeta.md)

```bash
php cli/wasp create:term_meta "Specs" wasp-genre
```

### `wasp/classes/term-meta/class-wasp-term-meta-specs.php`

```php
<?php
namespace WASP\Terms;

use WASP\Terms\Term_Meta;

class Term_Meta_Specs extends Term_Meta
{
    public function __construct()
    {
        parent::__construct();

        $this->taxonomy = 'wasp-genre';
    }

    public function fields()
    {
        $fields = array(
            // Define your custom fields here...
        );

        return apply_filters('wasp_specs_term_meta_fields', $fields);
    }
}
```
Los campos personalizados definidos en el método `fields()` aparecerán en la pantalla de creación y edición de cada _term_ perteneciente a la taxonomía definida en la propiedad `$taxonomy`.

Para recuperar el valor de cada campo se debe usar la función `get_term_meta()`.

```php
get_term_meta( $term_id, 'field_name', true );
```

### Referencias

- Hook [`{$taxonomy}_add_form_fields`](https://developer.wordpress.org/reference/hooks/taxonomy_add_form_fields/).
- Hook [`{$taxonomy}_edit_form_fields`](https://developer.wordpress.org/reference/hooks/taxonomy_edit_form_fields/).
- Function [`get_term_meta()`](https://developer.wordpress.org/reference/functions/get_term_meta/).
