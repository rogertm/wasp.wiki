## `$ php cli/wasp create:setting_fields`

### Descripción

Crea una clase de **Setting Fields** para una página o subpágina de administración.

### Uso

```bash
create:setting_fields [options] [--] <section> <page_slug> [<project>]
```

### Argumentos

- `section` Nombre de la sección (ej: `"Tracking Codes"`).
- `page_slug` Slug de la página de ajustes (ej: `wasp-dashboard-setting`).
- `project` Slug del proyecto destino (ej: `wasp-child`). Si se omite, usa `wasp`.

### Opciones

- `--subpage` Indica que pertenece a una subpágina (ajusta `option_group` y `option_name`).
- `--dry-run` Simula la creación.
- `-h, --help` Muestra la ayuda.

### Ejemplos

```bash
php cli/wasp create:setting_fields "Tracking Codes" "wasp-dashboard-setting"
php cli/wasp create:setting_fields "Tracking Codes" "wasp-dashboard-setting" --subpage
php cli/wasp create:setting_fields "Tracking Codes" "wasp-dashboard-setting" "wasp-child"
```

### Resultado esperado

- Crea `classes/setting-fields/class-{project}-setting-fields-tracking-codes.php`.
  - Ejemplo en WASP: `wasp/classes/setting-fields/class-wasp-setting-fields-tracking-codes.php`
- Registra en `inc/classes.php`:

```php
new {Namespace}\Setting_Fields\Setting_Fields_Tracking_Codes;
```

### Fragmento de clase generada

```php
class Setting_Fields_Tracking_Codes extends Setting_Fields
{
    public function __construct()
    {
        $this->slug = 'wasp-dashboard-setting';
    }
}
```
