# Term Meta

Para agregar _custom fields_ a las [[taxonomías|Taxonomy]] debemos crear una clase hija de `WASP_Term_Meta`.

```php
<?php
class My_Plugin_Term_Meta extends WASP_Term_Meta
{

	function __construct()
	{
		parent::__construct();
		$this->taxonomy = 'my-custom-taxonomy-slug';
	}

	function fields()
	{
		$fields = array(
			'my_custom_field'	=> array(
				'label'	=> __( 'My custom field', 'text-domain' ),
				'meta'	=> 'my_custom_field'
			),
			'another_custom_field'	=> array(
				'label'	=> __( 'Another custom field', 'text-domain' ),
				'meta'	=> 'another_custom_field'
			)
		);

		return $fields;
	}
}
new My_Plugin_Term_Meta;
```

Referencias [`{$taxonomy}_add_form_fields`](https://developer.wordpress.org/reference/hooks/taxonomy_add_form_fields/) y  [`{$taxonomy}_edit_form_fields`](https://developer.wordpress.org/reference/hooks/taxonomy_edit_form_fields/).
