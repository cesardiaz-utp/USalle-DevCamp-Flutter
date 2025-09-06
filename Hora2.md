# 🕒 Hora 2 – Consumiendo la API de Rick and Morty

> **Meta de la hora**: al finalizar, podrás explicar qué es una API REST, cómo hacer peticiones HTTP en Flutter con el paquete `http`, entender el concepto de `Future` y ` y usar `FutureBuilder` para mostrar datos dinámicos en tu aplicación.

## 1. ¿Qué es una API REST?

- **API (Application Programming Interface)**: conjunto de reglas que permite a dos sistemas comunicarse.
- **REST**: estilo de arquitectura para APIs basado en **recursos** (ej. personajes, episodios, ubicaciones) que se consultan con **URLs** y métodos HTTP (`GET`, `POST`, `PUT`, `DELETE`).

👉 La API de Rick and Morty es **abierta** y se consulta con peticiones `GET`.

**Ejemplo**: `GET https://rickandmortyapi.com/api/character`
Este endpoint devuelve un JSON con personajes.

## 2. Paquete `http` en Flutter

Para hacer peticiones necesitamos agregar el paquete `http`.

```terminal
flutter pub add http
```

En `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  http: ^1.5.0
```

Luego corre:

```terminal
flutter pub get
```

Importar en el código:

```dart
import 'package:http/http.dart' as http;
```

## 3. ¿Qué es un `Future`?

Un `Future` en Dart representa una operación asíncrona que se completará **en el futuro**.

Ejemplos de operaciones asíncronas:

- Consultar una API.
- Leer un archivo.
- Esperar un temporizador.

```dart
Future<String> getName() async {
  await Future.delayed(Duration(seconds: 2));
  return "Rick";
}
```

👉 async indica que la función es asíncrona.  
👉 await espera el resultado antes de continuar.

## 4. Conectando a la API de Rick and Morty

Vamos a crear una función para obtener personajes:

```dart
import 'dart:convert'; // para jsonDecode

Future<List<dynamic>> fetchCharacters() async {
  final response = await http.get(
    Uri.parse('https://rickandmortyapi.com/api/character'),
  );

  if (response.statusCode == 200) {
    final data = jsonDecode(response.body);
    return data['results']; // lista de personajes
  } else {
    throw Exception('Error al cargar personajes');
  }
}
```

## 5. Widgets `CircularProgressIndicator`, `ListView`, `ListTile`

### 📌 `CircularProgressIndicator`

Un widget que muestra un **indicador circular de carga**, útil para cuando esperas que una operación termine (ej. cargar datos de la API).

```dart
Center(child: CircularProgressIndicator())
```

### 📌 `ListView`

Un widget que muestra **listas desplazables** de elementos. Es ideal para cuando tenemos muchos datos (ej. lista de personajes).

```dart
ListView(
  children: [
    Text("Elemento 1"),
    Text("Elemento 2"),
  ],
)
```

#### `ListView.builder`

Variante de `ListView` que **construye los elementos bajo demanda**, útil para listas largas.

```dart
ListView.builder(
  itemCount: 10,
  itemBuilder: (context, index) => Text('Item $index'),
)
```

### 📌 `ListTile`

Un widget ya preparado para mostrar una fila típica de lista, con:

- `leading`: ícono o imagen a la izquierda.
- `title`: texto principal.
- `subtitle`: texto secundario.

```dart
ListTile(
  leading: Icon(Icons.person),
  title: Text('Rick Sanchez'),
  subtitle: Text('Alive'),
)
```

## 6. Usando `FutureBuilder`

`FutureBuilder` es un widget que **construye la UI según el estado del Future**:

- `connectionState.waiting` → aún cargando.
- `hasError` → ocurrió un error.
- `hasData` → datos listos para mostrar.

Ejemplo:

```dart
class CharactersPage extends StatelessWidget {
  const CharactersPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Personajes')), 
      body: FutureBuilder<List<dynamic>>(
        future: fetchCharacters(),
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.waiting) {
            return const Center(child: CircularProgressIndicator());
          } else if (snapshot.hasError) {
            return Center(child: Text('Error: ${snapshot.error}'));
          } else if (snapshot.hasData) {
            final characters = snapshot.data!;
            return ListView.builder(
              itemCount: characters.length,
              itemBuilder: (context, index) {
                final character = characters[index];
                return ListTile(
                  leading: Image.network(character['image']),
                  title: Text(character['name']),
                  subtitle: Text(character['status']),
                );
              },
            );
          } else {
            return const Center(child: Text('Sin datos'));
          }
        },
      ),
    );
  }
}
```

## 6. 📝 Ejercicio práctico

Crea una nueva pantalla llamada **CharactersPage** que:

1. Tenga un AppBar con el título `Personajes`.
2. Use un `FutureBuilder` para conectarse a la API de Rick and Morty.
3. Muestre un `ListView` con:
    - Imagen del personaje (`Image.network`).
    - Nombre del personaje.
    - Estado (Alive/Dead/Unknown).

👉 Usa la función `fetchCharacters()` para obtener los datos.

### Checklist de verificación

- ¿Ves el `CircularProgressIndicator` mientras carga?
- ¿Se muestran las imágenes y nombres de los personajes?
- ¿Qué ocurre si apagas el internet? (prueba el estado de error).

### Solución

```dart
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'dart:convert';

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
      home: CharactersPage(),
    );
  }
}

class HomePage extends StatelessWidget {
    ...
}

Future<List<dynamic>> fetchCharacters() async {
  final response = await http.get(
    Uri.parse('https://rickandmortyapi.com/api/character'),
  );
  if (response.statusCode == 200) {
    final data = jsonDecode(response.body);
    return data['results'];
  } else {
    throw Exception('Error al cargar personajes');
  }
}

class CharactersPage extends StatelessWidget {
  const CharactersPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Personajes')),
      body: FutureBuilder<List<dynamic>>(
        future: fetchCharacters(),
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.waiting) {
            return const Center(child: CircularProgressIndicator());
          } else if (snapshot.hasError) {
            return Center(child: Text('Error: ${snapshot.error}'));
          } else if (snapshot.hasData) {
            final characters = snapshot.data!;
            return ListView.builder(
              itemCount: characters.length,
              itemBuilder: (context, index) {
                final character = characters[index];
                return ListTile(
                  leading: Image.network(character['image']),
                  title: Text(character['name']),
                  subtitle: Text(character['status']),
                );
              },
            );
          } else {
            return const Center(child: Text('Sin datos'));
          }
        },
      ),
    );
  }
}
```
