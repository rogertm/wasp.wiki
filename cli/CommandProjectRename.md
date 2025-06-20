## `$ php cli/wasp project:rename`

### Descripción

Cambia el nombre de las cadenas de texto y los archivos en este plugin utilizando la configuración existente

### Uso

```bash
project:rename [options] [--] <project_name>
```

### Argumentos

- `name` Nombre del nuevo plugin (ej: "Wasp Child")

```bash
project_name	Nuevo nombre para este proyecto (ej: "My Awesome Plugin")
```

### Opciones

- `--dry-run` Si se especifica, solo muestra los archivos que se modificarán sin modificar nada.
- `--backup`  Genera una copia de seguridad en `backup/{timestamp}/` antes de renombrar.
- `--config=CONFIG`  Ruta al archivo de configuración JSON (predeterminado: `cli/config.json`) 
- `-h, --help` Muestra la ayuda para este comando.

### Ejemplo

```bash
php cli/wasp project:rename "My Awesome Plugin"
```

Este comando reemplaza todas las cadenas de texto "WASP" por "My Awesome Plugin", asegurándose de convertir los namespaces, nombres de clases, prefijos de funciones, text domains y nombres de archivos dentro del directorio `classes/`.

