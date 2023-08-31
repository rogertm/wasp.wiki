# Página de Administración

Para habilitar la página de administración hay que establecer como `true` el filtro `wasp_enable_admin_page`

```php
add_filter( 'wasp_enable_admin_page', '__return_true' );
```