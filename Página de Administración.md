# Página de Administración

## `abstract class WASP_Admin_Page`

Para crear una **Página de Administración** debemos crear una clase hija de `WASP_Admin_Page`.

```php
class My_Plugin_Admin_Page extends WASP_Admin_Page
{

	function __construct()
	{
		parent::__construct();
		$this->page_title 	= __( 'My Plugin Admin Page', 'text-domain' );
		$this->menu_title 	= __( 'My Plugin', 'text-domain' );
		$this->page_heading	= __( 'My Plugin Dashboard', 'text-domain' );
		$this->capability 	= 'manage_options';
		$this->menu_slug	= 'my_plugin-setting';
		$this->option_group	= 'my_plugin_setting';
		$this->option_name 	= 'my_plugin_options';
		$this->icon_url 	= 'dashicons-chart-pie';
		$this->position 	= 2;
	}
}
new My_Plugin_Admin_Page;
```

### Referencias

- Ver [[Setting Fields]] para agregar campos a la **Página de Administración**
- Function [`add_menu_page()`](https://developer.wordpress.org/reference/functions/add_menu_page/) .
