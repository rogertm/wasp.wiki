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

- [project:new](cli/CommandProjectNew.md)
- [project:rename]((cli/CommandProjectRename.md))

#### `create:`

- [create:admin_page](cli/CommandCreateAdminPage.md)
- [create:admin_subpage](cli/CommandCreateAdminSubPage.md)
- [create:setting_fields](cli/CommandCreateSettingFie)
- [create:post_type](cli/CommandCreatePostType.md)
- [create:meta_box](cli/CommandCreateMetaBox.md)
- [create:taxonomy](cli/CommandCreateTaxonomy.md)
- [create:term_meta](cli/CommandCreateTermMeta.md)
- [create:user_meta](cli/CommandCreateUserMeta.md)

### Nota

Los archivos de clases generados por **Wasp Cli** tendrán una estructura básica que luego puede ser editada según las necesidades de desarrollo para cada proyecto
