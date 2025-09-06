# 🕒 Hora 1 – Introducción a Flutter y primeros pasos

> **Meta de la hora**: al finalizar, podrás explicar qué es Flutter, qué son los widgets, reconocer la estructura de un proyecto, diferenciar `StatelessWidget` vs `StatefulWidget`, y construir una pantalla básica con un botón flotante.

## 0. Requisitos y setup rápido

[![Instalación Flutter](https://markdown-videos-api.jorgenkh.no/youtube/EtzmMIc3RuQ?width=640&height=360)](https://youtu.be/EtzmMIc3RuQ)

- **Software**: Flutter SDK, Android Studio o VS Code, un emulador Android/iOS o dispositivo físico.
- **Verificación**:

    ```terminal
    flutter doctor
    ```

    Corrige lo que aparezca en rojo (falta de SDKs, licencias, etc.).

- **Comandos clave**:

    ```terminal
    flutter create rickmorty_app
    cd rickmorty_app
    flutter run
    ```

    > **Tip**: usa **hot reload** (rayo) para ver cambios de UI al instante. Si cambias código de estado inicial, usa **hot restart** (círculo).

## 1. ¿Qué es Flutter? (visión clara y corta)

- **Framework UI de Google** para crear apps **móviles, web y escritorio** con un solo código.
- UI **declarativa y reactiva**: describes _qué_ debe_ mostrar según el estado; Flutter **reconstruye** la UI cuando el estado cambia.
- Incluye componentes nativos: **Material** (Android) y **Cupertino** (iOS).

**Palabras clave**:

- **Widget tree**: árbol jerárquico que describe la UI.
- **Render pipeline**: Widgets → Elementos → RenderObjects.
- **JIT/AOT**: compilación rápida en desarrollo vs compilación nativa optimizada para producción.

**Errores comunes**:

- Querer “modificar” un widget en lugar de **reconstruirlo** con un nuevo estado.
- Hacer trabajo pesado dentro de `build()` (evítalo; usa `initState` o servicios aparte).

## 2. ¿Qué es un widget?

Un **widget** es la **unidad básica de construcción** de una interfaz en Flutter. **Todo en Flutter es un widget**: desde un texto simple, hasta una pantalla completa.

- Un widget describe cómo **debe verse y comportarse** una parte de la interfaz.
- Los widgets forman un **árbol de widgets** (widget tree), donde cada widget puede contener otros.

### Ejemplo visual mental

- `Scaffold` (estructura de la pantalla)
  - `AppBar` (barra superior)
  - `Body` (cuerpo de la pantalla)
    - `Column` (apila elementos verticalmente)
      - `Text` ("Rick")
      - `Text` ("Morty")

👉 Así es como Flutter entiende tu aplicación: un árbol de widgets que se construyen unos dentro de otros.

### Tipos de widgets

- **Presentacionales**: muestran algo (ej. `Text`, `Icon`).
- **De layout**: organizan (ej. `Column`, `Row`).
- **Interactivos**: responden a eventos (ej. `ElevatedButton`, `FloatingActionButton`).

> **Regla clave**: en Flutter **no modificas widgets directamente**. En lugar de eso, actualizas el **estado**, y Flutter vuelve a dibujar los widgets necesarios.

## 3. Estructura de proyecto y `pubspec.yaml`

Al crear el proyecto:

```text
rickmorty_app/
  lib/
    main.dart      # punto de entrada de la app
  pubspec.yaml     # dependencias, assets, fonts, versión
  android/ ios/ web/ macos/ windows/ linux/  # plataformas
  test/            # pruebas unitarias/widget
```

### `pubspec.yaml` (lo esencial de esta hora)

- `name`, `description`, `version`
- `environment`: versión de Dart/Flutter compatible
- `dependencies`: paquetes que usa tu app (p. ej., `http` en la Hora 2)
- `flutter`: → `assets:` y `fonts:` si agregas imágenes o tipografías

> **Regla de oro**: cada vez que cambias `pubspec.yaml`, ejecuta o guarda para que Flutter **actualice** dependencias.

## 4. Archivo principal `main.dart`: entrada y _app shell_

### Código base

```dart
import 'package:flutter/material.dart';

void main() {
  // Punto de entrada de la app
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Rick and Morty Explorer',
      debugShowCheckedModeBanner: false, // oculta la cinta DEBUG
      theme: ThemeData(
        primarySwatch: Colors.blue,
      ),
      home: Scaffold(  // primera pantalla
        body: Center(
          child: Text('Hello World!'),
        ),
      ),
    );
  }
}
```

### Conceptos clave

- `main()` → función donde arranca tu programa en Dart.
- `runApp(widgetRaíz)` → inyecta el widget raíz en pantalla.
- `MaterialApp` → provee navegación, temas, localización y estilo Material.
- `home` → widget inicial que se muestra.

## 5. Widgets base de la pantalla: `Scaffold`, `AppBar`, `Body`, `FloatingActionButton`

![Scaffold](https://drek4537l1klr.cloudfront.net/windmill/Figures/04fig02.jpg)

Para entender cómo se construye una pantalla típica en Flutter, imagina que armamos un esqueleto con piezas principales:

### 📌 Scaffold

Es el “esqueleto” de una pantalla Material: barra superior, cuerpo, botón flotante, cajón lateral, etc.

```dart
class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Rick and Morty Explorer'),
        centerTitle: true,
      ),
      body: const Center(
        child: Text('Hola Flutter'),
      ),
    );
  }
}
```

### 📌 AppBar

- Es la **barra superior** de la aplicación.
- Puede tener título, botones de acción, íconos de menú, colores personalizados.
- En apps de Android, se comporta como el **ActionBar** tradicional.

```dart
appBar: AppBar(
  title: const Text('Rick and Morty Explorer'),
  actions: [
    IconButton(
      icon: const Icon(Icons.search),
      onPressed: () {},
    ),
  ],
)
```

### 📌 Body

- Es la parte central y más grande de la pantalla.
- Aquí colocas la UI principal (texto, imágenes, listas, formularios).

```dart
body: Center(
  child: Column(
    mainAxisAlignment: MainAxisAlignment.center,
    children: const [
      Text('Rick'),
      Text('Morty'),
    ],
  ),
)
```

### 📌 FloatingActionButton

- Es un botón flotante circular, muy usado en aplicaciones con Material Design.
- Se coloca normalmente en la esquina inferior derecha.
- Tiene un ícono (comúnmente `Icons.add`) y una acción (onPressed).

```dart
floatingActionButton: FloatingActionButton(
  onPressed: () {
    print('Presionaste el botón flotante');
  },
  child: const Icon(Icons.add),
)
```

### Puntos didácticos

- `const` delante de widgets **inmutables** → micro-optimización: menos trabajo de reconstrucción.
- `Center` centra su `child` dentro del espacio disponible.
- `AppBar` administra título, acciones (iconos), y elevación.
- `FloatingActionButton` debe usarse para acciones principales de la pantalla.

**Errores comunes**:

- Poner demasiada lógica en la misma clase; separa en widgets pequeños.
- Olvidar `const` (no rompe nada, pero pierde performance y claridad).
- Usar más de un `FloatingActionButton` en el mismo `Scaffold` (no está pensado para eso).

## 6. Layouts con `Column` y `Row`

- `Column` apila verticalmente.
- `Row` alinea horizontalmente.
- Tienen dos ejes:
  - **principal** (mainAxis) → dirección de la fila/columna.
  - **cruzado** (crossAxis) → perpendicular.

![Row y Column](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*3fFhf0jp9KfulswqM4HbRA.png)

```dart
body: Column(
  mainAxisAlignment: MainAxisAlignment.center, // distribuye en el eje vertical
  crossAxisAlignment: CrossAxisAlignment.center, // alinea en el eje horizontal
  children: const [
    Text('Rick'),
    SizedBox(height: 8),
    Text('Morty'),
    SizedBox(height: 8),
    Text('Summer'),
  ],
)
```

### Widgets útiles de layout

- **SizedBox** (espacio fijo)
  ![SizedBox](https://cdn.hashnode.com/res/hashnode/image/upload/v1707885002634/de8415a6-6d6f-4b61-a71f-bd22dd64c654.png?auto=compress,format&format=webp)
- **Spacer** (espacio flexible)
  ![Spacer](https://miro.medium.com/v2/resize:fit:1100/format:webp/0*pYupxmBY7SC-J5SP)
- **Expanded** (expande hijo para ocupar resto).
  ![Expanded](https://husam-hammad.com//storage/articles/May2023/expanded-explain2.jpg)

**Errores comunes**:

- Esperar que `Column` haga scroll: no lo hace. Para listas largas usa `ListView`.
- Olvidar padding/márgenes: añade `Padding`, `SizedBox` o contenedores con `EdgeInsets`.

## 7. Widgets de Contenido

### 📌 Text

Uno de los widgets más básicos y usados en Flutter es `Text`, que permite mostrar texto en pantalla.

```dart
Text('Hola Mundo')
```

#### Personalización con TextStyle

Podemos cambiar la apariencia del texto con la propiedad `style`:

```dart
Text(
  'Hola Flutter',
  style: TextStyle(
    fontSize: 24,
    fontWeight: FontWeight.bold,
    color: Colors.blue,
  ),
)
```

Podemos alinear el texto usando el widget `TextAlign`:

```dart
Text(
  'Texto centrado',
  textAlign: TextAlign.center,
)
```

👉 Con esto ya puedes mostrar títulos, subtítulos y descripciones dentro de tu app.

### 📌 Container

El widget `Container` es un "cajón de sastre" rectangular que combina funcionalidades de pintado, posicionamiento y tamaño. Es uno de los widgets más versátiles y usados.

Piensa en él como una caja a la que puedes darle color, un tamaño específico, bordes, sombras y márgenes.

#### Propiedades principales

- `child`: El widget que va dentro del contenedor.
- `color`: Pinta el fondo del contenedor con un color sólido.
- `decoration`: Para estilos más complejos como gradientes, bordes redondeados, sombras o imágenes de fondo. **Importante**: no puedes usar `color` y `decoration` a la vez. `color` es un atajo para `decoration: BoxDecoration(color: ...)`.
- `width` y `height`: Definen el tamaño del contenedor.
- `padding`: Espacio _interior_, entre el borde del contenedor y su `child`.
- `margin`: Espacio _exterior_, alrededor del contenedor, que lo separa de otros widgets.
- `alignment`: Alinea el `child` dentro del contenedor (ej. `Alignment.center`, `Alignment.topLeft`).

#### Ejemplo completo

Este `Container` tiene un fondo azul, esquinas redondeadas, una sombra, un padding interno y un tamaño fijo.

```dart
Container(
  width: 200,
  height: 100,
  padding: const EdgeInsets.all(16.0),
  margin: const EdgeInsets.symmetric(horizontal: 20.0),
  alignment: Alignment.center,
  decoration: BoxDecoration(
    color: Colors.blue,
    borderRadius: BorderRadius.circular(12),
    boxShadow: [
      BoxShadow(
        color: Colors.black.withOpacity(0.2),
        spreadRadius: 2,
        blurRadius: 5,
        offset: const Offset(0, 3), // changes position of shadow
      ),
    ],
  ),
  child: const Text(
    'Soy un Container',
    style: TextStyle(color: Colors.white),
  ),
)
```

**Regla útil**: Un `Container` sin `child` y sin restricciones de tamaño intentará ser lo más grande posible. Si no tiene nada que lo restrinja (por ejemplo, está dentro de un `Row` sin `Expanded`), colapsará a tamaño cero, ¡lo que puede ser confuso!

## 8. Widgets Stateless vs Stateful (cuándo usar cada uno)

### `StatelessWidget`

- No guarda estado interno que cambie en tiempo de ejecución.
- Ideal para UI **estática** o que depende de **parámetros**.

```dart
class MyTextWidget extends StatelessWidget {
  final String text;
  const MyTextWidget({super.key, required this.text});

  @override
  Widget build(BuildContext context) {
    return Text(text);
  }
}
```

### `StatefulWidget`

- Mantiene **estado mutable** (datos que cambian: contadores, toggles, inputs).
- Tiene un objeto `State` con ciclo de vida:
  - `initState()` (una vez)
  - `build()` (muchas veces)
  - `dispose()` (limpieza).
- Cambios visibles llaman a `setState(() { ... })` para reconstruir.

```dart
class CounterPage extends StatefulWidget {
  const CounterPage({super.key});
  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  int counter = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Contador')),
      body: Center(child: Text('Contador: $counter')),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          setState(() { // notifica cambio de estado
            counter++;
          });
        },
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

### Anti‑patrones

- Llamar `setState` en build().
- Guardar `BuildContext` en campos para usarlo más tarde (puede volverse inválido).

## 9. 📝 Ejercicio práctico

Crea una app con:

1. Una `AppBar` con el título **Rick and Morty Explorer**.
2. En el `body`, un `Column` con 3 nombres de personajes (estáticos): `Rick`, `Morty`, `Summer`.
3. Un botón flotante (`FloatingActionButton`) que, al presionarlo, imprima en la consola:

```dart
print('Hola Flutter');
```

**Dónde pegar el código**: en `lib/main.dart`
**Cómo ejecutar el código**: `flutter run` (mira la consola del IDE o terminal para el print).

### Checklist de verificación

- ¿Ves la `AppBar` con el título correcto?
- ¿Se muestran los 3 nombres centrados?
- ¿Aparece el botón flotante con el ícono “+”?
- Al tocarlo, ¿aparece Hola Flutter en la consola?

### Solución

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Rick and Morty Explorer',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(primarySwatch: Colors.blue),
      home: HomePage(),
    );
  }
}

class HomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Rick and Morty Explorer')),
      body: const Padding(
        padding: EdgeInsets.all(16.0),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          crossAxisAlignment: CrossAxisAlignment.center,
          children: [
            Text('Rick'),
            SizedBox(height: 8),
            Text('Morty'),
            SizedBox(height: 8),
            Text('Summer'),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          print('Hola Flutter');
        },
        child: const Icon(Icons.add),
      ),
    );
  }
}
```
