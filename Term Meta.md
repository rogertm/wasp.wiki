## `abstract class WASP_Term_Meta`

Para agregar _custom fields_ a las [[taxonomías|Taxonomy]] debemos crear una clase hija de `WASP\Taxonomy\Term_Meta`.

```php
<?php
use WASP\Taxonomy\Term_Meta;

class My_Plugin_Term_Meta extends Term_Meta
{

	function __construct()
	{
		parent::__construct();
		$this->taxonomy = 'my-custom-taxonomy-slug';
	}

	function fields()
	{
		$fields = array(
			'field_name'	=> array(
				'label'		=> __( 'Title', 'text-domain' ),
				'meta'		=> 'field_name'
			),
			/** more fields here */
		);

		return $fields;
	}
}
new My_Plugin_Term_Meta;
```

### Referencias

- Hook [`{$taxonomy}_add_form_fields`](https://developer.wordpress.org/reference/hooks/taxonomy_add_form_fields/).
- Hook [`{$taxonomy}_edit_form_fields`](https://developer.wordpress.org/reference/hooks/taxonomy_edit_form_fields/).
