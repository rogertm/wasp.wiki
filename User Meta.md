# User Meta

## `abstract class WASP_User_Meta`

Podemos agregar _custom fields_ a la página de edición de cada usuario creando una nueva clase hija de `WASP_User_Meta`

```php
<?php
class My_Plugin_User_Meta extends WASP_User_Meta
{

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
new My_Plugin_User_Meta;
```

- Referencias:
    - Hook [`show_user_profile`](https://developer.wordpress.org/reference/hooks/show_user_profile/).
    - Hook [`edit_user_profile`](https://developer.wordpress.org/reference/hooks/edit_user_profile/).
    - Hook [`user_new_form`](https://developer.wordpress.org/reference/hooks/user_new_form/).
    - Hook [`personal_options_update`](https://developer.wordpress.org/reference/hooks/personal_options_update/).
    - Hook [`edit_user_profile_update`](https://developer.wordpress.org/reference/hooks/edit_user_profile_update/).
    - Hook [`user_register`](https://developer.wordpress.org/reference/hooks/user_register/).
