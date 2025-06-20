## Wasp Cli

Puedes usar **WASP** desde la línea de comandos para generar tus clases, incluso crear un nuevo plugin que herede todas las funcionalidades de WASP. Para ello debes instalar **Wasp Cli**  usando **Composer**.

```bash
$ cd /path/to/your/wordpress-site/wp-content/plugins/wasp
$ composer install
```

Una vez instaladas las dependencias puedes usar **Wasp Cli** desde la línea de comandos:

```bash
php cli/wasp create:post_type "Book"
```

### Lista de comandos

#### `project:`

- [[project:new|CommandProjectNew]]
- [[project:rename|CommandProjectRename]]

#### `create:`

- [[create:admin_page|CommandCreateAdminPage]]
- [[create:admin_subpage|CommandCreateAdminSubPage]]
- [[create:setting_fields|CommandCreateSettingFields]]
- [[create:post_type|CommandCreatePostType]]
- [[create:meta_box|CommandCreateMetaBox]]
- [[create:taxonomy|CommandCreateTaxonomy]]
- [[create:term_meta|CommandCreateTermMeta]]
- [[create:user_meta|CommandCreateUserMeta]]

### Nota

Los archivos de clases generados por **Wasp Cli** tendrán una estructura básica que luego puede ser editada según las necesidades de desarrollo para cada proyecto
