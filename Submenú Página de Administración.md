# Submenú Página de Administración

Podemos agregar un submenú a la [[Página de Administración]] creando una nueva clase a partir de `WASP_Admin_Sub_Menu_Page`

```php
class My_Class_Admin_Sub_Menu_Page extends WASP_Admin_Sub_Menu_Page
{

	function __construct()
	{
		parent::__construct();
		$this->parent_slug		= 'my_plugin-setting';
		$this->page_title		= __( 'My plugin submenu page', 'wasp' );
		$this->menu_title		= __( 'My plugin submenu page', 'wasp' );
		$this->capability 		= 'manage_options';
		$this->menu_slug		= 'my_plugin-setting-submenu-page';
		$this->position 		= 2;
		$this->dashboard_title	= __( 'My plugin submenu dashboard', 'wasp' );
		$this->option_group		= 'my_plugin_subsetting';
		$this->option_name		= 'my_plugin_suboptions';
	}
}
new My_Class_Admin_Sub_Menu_Page;
```

La propiedad `parent_slug` debe coincidir con `menu_slug` de la clase `WASP_Admin_Page` o una clase hija de esta. Las propiedades `option_group` y `option_name` no deben coincidir con las propiedades de mismo nombre en dicha clase. 

Ver [[Página de Administración]].

Ver [[Setting Fields]] para agregar campos a la **Submenú Página de Administración**.

Referencia [`add_submenu_page()`](https://developer.wordpress.org/reference/functions/add_submenu_page/).

