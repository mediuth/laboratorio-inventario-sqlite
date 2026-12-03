
# Laboratorio App con base de datos local SQLite

## Datos del estudiante

- **Estudiante:** John Henry Mebius Quintanilla
- **Asignatura:** Técnicas de Calidad de Software
- **Actividad:** E5_A1 Laboratorio App con base de datos local
- **Modalidad:** Individual
- **Aplicación:** Inventario

## Objetivo del proyecto

Desarrollar una aplicación móvil utilizando Flutter y SQLite que permita administrar un inventario de productos mediante operaciones CRUD, aplicando buenas prácticas de programación, validación de datos, organización del código y pruebas funcionales.

## Descripción de la aplicación

Inventario es una aplicación móvil que permite registrar, consultar, modificar y eliminar productos.

Cada producto contiene un identificador único, nombre, descripción, precio y cantidad disponible.

La información se almacena localmente mediante SQLite, por lo que no se necesita una conexión a Internet para utilizar la aplicación. Los datos permanecen almacenados incluso después de cerrar y volver a abrir la aplicación.

## Tecnologías utilizadas

| Tecnología | Versión | Uso dentro del proyecto |
|---|---|---|
| Flutter | 3.50.1 (Stable) | Desarrollo de la aplicación móvil. |
| Dart | 3.14.0 | Lenguaje de programación. |
| SQLite | - | Almacenamiento local de los productos. |
| sqflite | 2.4.6 | Conexión y operaciones con SQLite. |
| path | 1.9.1 | Construcción de la ruta de la base de datos. |
| material_ui | 1.11.1 | Componentes de la interfaz gráfica. |
| Visual Studio Code | - | Editor de código. |
| Android SDK | 36.1.0 | Compilación y ejecución en Android. |
| Android NDK | 28.2.13676358 | Herramientas de compilación nativa. |
| Git | 2.55.0 | Control de versiones. |
| GitHub | - | Publicación del código y documentación. |

## Requisitos para ejecutar el proyecto

- Flutter SDK en su versión estable.
- Dart SDK incluido con Flutter.
- Android SDK correctamente configurado.
- Android NDK 28.2.13676358 para el entorno de compilación utilizado.
- Visual Studio Code o Android Studio.
- Git.
- Dispositivo Android con depuración USB habilitada o emulador Android.

La aplicación fue desarrollada desde Windows y probada en un dispositivo físico Samsung Galaxy A32.

## Instrucciones de instalación

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/mediuth/laboratorio-inventario-sqlite.git
   ```

2. Ingresar a la carpeta del proyecto:

   ```bash
   cd laboratorio-inventario-sqlite
   ```

3. Descargar las dependencias:

   ```bash
   flutter pub get
   ```

4. Verificar la configuración del entorno:

   ```bash
   flutter doctor
   ```

## Instrucciones de ejecución

1. Conectar un dispositivo Android o iniciar un emulador.

2. Verificar que Flutter reconozca el dispositivo:

   ```bash
   flutter devices
   ```

3. Realizar el análisis estático del código:

   ```bash
   flutter analyze
   ```

4. Ejecutar la aplicación:

   ```bash
   flutter run
   ```

La base de datos se crea automáticamente durante el primer inicio de la aplicación.

## Estructura del proyecto

```text
laboratorio-inventario-sqlite/
├── android/
├── ios/
├── lib/
│   ├── main.dart
│   ├── models/
│   │   └── producto.dart
│   ├── database/
│   │   └── database_helper.dart
│   ├── screens/
│   │   ├── lista_productos_screen.dart
│   │   └── formulario_producto_screen.dart
│   └── widgets/
│       └── producto_card.dart
├── docs/
│   ├── evidencias/
│   └── matriz_pruebas.md
├── .gitignore
├── pubspec.yaml
├── pubspec.lock
└── README.md
```

### Responsabilidad de los archivos

| Archivo | Responsabilidad |
|---|---|
| main.dart | Configuración e inicio de la aplicación. |
| producto.dart | Modelo de datos y métodos de conversión. |
| database_helper.dart | Creación de la base de datos y operaciones CRUD. |
| lista_productos_screen.dart | Visualización y administración del inventario. |
| formulario_producto_screen.dart | Registro, edición y validación de productos. |
| producto_card.dart | Componente reutilizable para mostrar cada producto. |

## Base de datos

La aplicación utiliza una base de datos local llamada `inventario.db`, que contiene la tabla `productos`.

La estructura de la tabla es la siguiente:

```sql
CREATE TABLE productos (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nombre TEXT NOT NULL,
    descripcion TEXT,
    precio REAL NOT NULL CHECK (precio >= 0),
    cantidad INTEGER NOT NULL CHECK (cantidad >= 0)
);
```

Para administrar la conexión se utilizó el patrón Singleton, que permite acceder a una instancia compartida del administrador de la base de datos.

## Operaciones CRUD

| Operación | Método | Descripción |
|---|---|---|
| CREATE | insertarProducto() | Registra un nuevo producto. |
| READ | obtenerProductos() | Consulta los productos y los ordena por nombre. |
| UPDATE | actualizarProducto() | Modifica un producto existente mediante su ID. |
| DELETE | eliminarProducto() | Elimina un producto mediante su ID. |

Las operaciones de actualización y eliminación utilizan consultas parametrizadas mediante `whereArgs`.

Después de realizar una operación exitosa, la aplicación actualiza el listado y muestra un mensaje de confirmación.

## Validaciones implementadas

- El nombre del producto es obligatorio.
- El precio debe ser numérico.
- El precio no puede ser negativo.
- La cantidad debe ser un número entero.
- La cantidad no puede ser negativa.
- La descripción es opcional.
- La eliminación de productos requiere confirmación.

Cuando no se ingresa una descripción, la aplicación muestra el texto "Sin descripción".

También se implementó el manejo de errores mediante bloques `try/catch` para informar al usuario cuando ocurre un problema durante una operación.

## Pruebas funcionales

Se realizaron las 16 pruebas funcionales establecidas en las instrucciones del laboratorio utilizando un dispositivo Android físico.

| Resultado | Cantidad |
|---|---:|
| Pruebas ejecutadas | 16 |
| Pruebas aprobadas | 16 |
| Pruebas fallidas | 0 |
| Porcentaje de aprobación | 100 % |

Las pruebas permitieron comprobar las operaciones CRUD, las validaciones y la persistencia de los datos.

Los resultados detallados se encuentran en el siguiente archivo:

[Consultar matriz de pruebas](docs/matriz_pruebas.md)

## Evidencias

Durante el desarrollo y las pruebas de la aplicación recopilé capturas de pantalla para demostrar el cumplimiento de los requisitos solicitados.

| Código | Evidencia |
|---|---|
| E1 | Creación e inicialización de la base de datos. |
| E2 | Registro de productos. |
| E3 | Consulta de productos. |
| E4 | Actualización de productos. |
| E5 | Eliminación de productos. |
| E6 | Validaciones del formulario. |
| E7 | Persistencia de los datos. |
| E8 | Matriz de pruebas funcionales. |

[Consultar todas las evidencias](docs/evidencias/)

### Capturas de la aplicación

#### Registro y actualización de productos

![Formulario de registro](docs/evidencias/E2_registro_formulario.png)

#### Listado de productos

![Listado de productos](docs/evidencias/E3_consulta.png)

## Control de versiones

Durante el desarrollo se utilizó Git para registrar los avances del proyecto a través de commits descriptivos.

Esto me permitió mantener un historial de los cambios realizados desde la creación del proyecto hasta la documentación de las pruebas funcionales.

## Conclusiones

Mediante este laboratorio pude comprender cómo integrar una base de datos SQLite en una aplicación móvil desarrollada con Flutter.

Aprendí a implementar las operaciones CRUD, organizar el código separando sus responsabilidades y validar la información antes de almacenarla en la base de datos.

También pude comprobar la importancia de realizar pruebas funcionales, ya que estas permiten verificar que la aplicación cumple con los requisitos establecidos y que los datos se conservan correctamente.

El uso de Git y GitHub me permitió registrar los avances del desarrollo de forma ordenada y mantener el código, la documentación y las evidencias dentro de un mismo repositorio.
