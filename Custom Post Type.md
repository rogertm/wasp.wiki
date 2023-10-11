## `abstract class Custom_Post_Type`

Para crear nuevos *post types* debemos crear una clase extendida de `WASP\Posts\Custom_Post_Type`.

```php
<?php
use WASP\Posts\Custom_Post_Type;

class My_Plugin_Custom_Post_Type extends Custom_Post_Type
{
	function __construct()
	{
		parent::__construct();

		// CPT slug
		$this->post_type = 'my-cpt-slug';

		// CPT labels
		$this->labels = array( ... );

		// CPT arguments
		$this->args = array( ... );
	}
}
new My_Plugin_Custom_Post_Type;
```

La propiedad `labels` hace referencia a `$args['labels']` en la función `register_post_type()`, `args` al resto de los argumentos pasados a esta función.

### Referencias

- Function [`register_post_type()`](https://developer.wordpress.org/reference/functions/register_post_type/).