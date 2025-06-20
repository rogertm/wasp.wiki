## `abstract class Admin_Sub_Menu_Page`

Podemos agregar un submenú a la [[Página de Administración]] creando una nueva clase hija de `WASP\Admin\Admin_Sub_Menu_Page`.

### Wasp Cli

- [create:admin_subpage](cli/CommandCreateAdminSubPage.md)

```bash
php cli/wasp create:admin_subpage "WASP Config" wasp-wasp-dashboard-setting
```

### `wasp/classes/admin-page/class-wasp-admin-page-wasp-config.php`
```php
<?php
namespace WASP\Admin;

use WASP\Admin\Admin_Sub_Menu_Page;

class Admin_Page_Wasp_Config extends Admin_Sub_Menu_Page
{
    public function __construct()
    {
        parent::__construct();

        $this->parent_slug   = 'wasp-wasp-dashboard-setting';
        $this->page_title    = __( 'WASP Config Admin Page', 'wasp' );
        $this->menu_title    = __( 'WASP Config', 'wasp' );
        $this->page_heading  = __( 'WASP Config Submenu Dashboard', 'wasp' );
        $this->capability    = 'manage_options';
        $this->menu_slug     = 'wasp-wasp-config-subsetting';
        $this->option_group  = 'wasp_subsetting';
        $this->option_name   = 'wasp_options';
    }
}

```

La propiedad `parent_slug` debe coincidir con `menu_slug` de la clase hija de `WASP\Admin\Admin_Page`. 

Las propiedad `option_group` no debe coincidir con la propiedad de mismo nombre en la clase hija de `WASP\Admin\Admin_Page`. 

### Referencias

- Ver [[Página de Administración]].
- Ver [[Setting Fields]] para agregar campos a la **Submenú Página de Administración**.
- Function [`add_submenu_page()`](https://developer.wordpress.org/reference/functions/add_submenu_page/).

