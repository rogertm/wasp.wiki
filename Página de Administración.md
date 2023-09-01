# Página de Administración

La **Página de Administración** es generada a través de la clase [`WASP_Admin_Page`](https://github.com/themingisprose/wasp/blob/main/classes/admin/class.wasp-admin-page.php) 

De igual manera se puede crear una nueva clase y sobre escribir los valores predeterminados de las propiedades de `WASP_Admin_Page`:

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
```

Ver [[Setting Fiields]] para agregar campos a la **Página de Administración**
