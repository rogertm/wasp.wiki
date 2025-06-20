## `abstract class Admin_Page`

Para crear una **Página de Administración** debemos crear una clase hija de `WASP\Admin\Admin_Page`.

### Wasp Cli

- [create:admin_page](cli/CommandCreateAdminPage.md)

```bash
php cli/wasp create:admin_page "WASP Dashboard"
```

### `wasp/classes/admin-page/class-wasp-admin-page-wasp-dashboard.php`

```php
<?php
namespace WASP\Admin;

use WASP\Admin\Admin_Page;

class Admin_Page_Wasp_Dashboard extends Admin_Page
{
    public function __construct()
    {
        parent::__construct();

        $this->page_title   = __( 'WASP Dashboard Admin Page', 'wasp' );
        $this->menu_title   = __( 'WASP Dashboard', 'wasp' );
        $this->page_heading = __( 'WASP Dashboard Admin Page', 'wasp' );
        $this->capability   = 'manage_options';
        $this->menu_slug    = 'wasp-wasp-dashboard-setting';
        $this->option_group = 'wasp_setting';
        $this->option_name  = 'wasp_options';
        $this->position     = 2;
    }
}
```

### Referencias

- Ver [[Setting Fields]] para agregar campos a la **Página de Administración**
- Function [`add_menu_page()`](https://developer.wordpress.org/reference/functions/add_menu_page/) .
