## `$ php cli/wasp project:new`

### Descripción

Crea un nuevo "*child plugin*" que hereda todas las funcionalidades de **WASP**.

### Uso

```bash
project:new [options] [--] <name>
```

### Argumentos

- `name` Nombre del nuevo plugin (ej: "Wasp Child")

### Opciones

- `--dry-run`  Si se especifica, solo simula la creación sin escribir archivos.
- `-h, --help` Muestra la ayuda para este comando.

### Ejemplo

```bash
php cli/wasp project:new "WASP Child"
```

Crea un nuevo plugin que hereda todas las funcionalidades de **WASP**, el nuevo plugin tiene la estructura de directorios requeridos y compatibles con **WASP**.

```
wasp-child/
├── wasp-child.php
├── autoloader.php
├── classes/
│   ├── admin-page/
│   ├── meta-box/
│   ├── post-type/
│   ├── setting-fields/
│   ├── taxonomy/
│   ├── term-meta/
│   └── user-meta/
└── inc/
    ├── classes.php
    └── index.php
```

