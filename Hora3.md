# 🕒 Hora 3 – Listas interactivas y pantalla de detalle

> **Meta de la hora**: al finalizar, podrás mejorar la presentación de datos en listas, cargar imágenes desde internet y navegar entre pantallas para mostrar una vista de detalle de cada personaje.

## 1. Mejorando la presentación de listas

Hasta ahora mostramos personajes con un `ListTile` básico. Para darle un mejor diseño podemos usar:

### 📌 `Card`

Muestra un contenedor con bordes redondeados y sombra.

```dart
Card(
  child: ListTile(
    leading: Icon(Icons.person),
    title: Text('Rick Sanchez'),
    subtitle: Text('Alive'),
  ),
)
```

Podemos personalizar la apariencia de los textos usando `TextStyle`.

```dart
Text(
  'Rick Sanchez',
  style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
)
```

## 2. Imágenes en Flutter

### 📌 `Image.network`

Permite mostrar imágenes directamente desde una URL.

```dart
Image.network(
  'https://rickandmortyapi.com/api/character/avatar/1.jpeg',
  width: 60,
  height: 60,
)
```

👉 Muy útil cuando los datos vienen de una API.

### Ajuste de imagen

Con `fit` definimos cómo encaja la imagen.

```dart
Image.network(
  'url',
  fit: BoxFit.cover,
)
```

`BoxFit` ofrece diferentes formas de ajustar la imagen dentro de su contenedor:

- `BoxFit.contain`: ajusta la imagen completa sin recortarla, manteniendo proporción.
- `BoxFit.cover`: recorta y escala para cubrir todo el espacio disponible.
- `BoxFit.fill`: estira la imagen hasta ocupar todo el contenedor, puede deformarla.
- `BoxFit.fitHeight`: ajusta el alto, respetando proporciones.
- `BoxFit.fitWidth`: ajusta el ancho, respetando proporciones.
- `BoxFit.none`: no escala la imagen, puede quedar recortada.
- `BoxFit.scaleDown`: similar a `contain`, pero solo reduce la imagen si es más grande que el contenedor.

## 3. Registrar eventos en `ListTile`

El widget `ListTile` viene preparado para manejar eventos comunes sin necesidad de envoltorios adicionales como `InkWell` o `GestureDetector`. Tiene propiedades como `onTap` y `onLongPress`.

### Ejemplo con `onTap`

```dart
ListTile(
  leading: Icon(Icons.person),
  title: Text('Rick Sanchez'),
  subtitle: Text('Alive'),
  onTap: () {
    print('Tocaste a Rick Sanchez');
  },
)
```

👉 Con solo usar `onTap`, el `ListTile` ya responde al toque.

### Ejemplo con `onLongPress`

```dart
ListTile(
  leading: Icon(Icons.person),
  title: Text('Morty Smith'),
  subtitle: Text('Alive'),
  onLongPress: () {
    print('Mantuvimos presionado a Morty Smith');
  },
)
```

👉 Esto es muy útil cuando quieres dar acciones secundarias (como abrir un menú o marcar favorito).

## 4. Navegación entre pantallas

En Flutter, la navegación funciona como una `pila` de pantallas:

- `Navigator.push` agrega una nueva pantalla.
- `Navigator.pop` regresa a la anterior.

![Navigator Stack](https://miro.medium.com/v2/resize:fit:1400/1*SnJtZL5Xftsu3fBE83122A.png)

```dart
Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => DetailPage()),
);
```

Y para volver:

```dart
Navigator.pop(context);
```

## 5. Creando una pantalla de detalle

Podemos crear un nuevo widget `CharacterDetailPage` que reciba un personaje en su constructor.

```dart
class CharacterDetailPage extends StatelessWidget {
  final Map character;

  const CharacterDetailPage({super.key, required this.character});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(character['name'])),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          children: [
            Image.network(character['image'], height: 200),
            SizedBox(height: 16),
            Text('Estado: ${character['status']}'),
            Text('Especie: ${character['species']}'),
            Text('Género: ${character['gender']}'),
          ],
        ),
      ),
    );
  }
}
```

## 6. 📝 Ejercicio práctico

Modifica la lista de personajes para que:

1. Cada personaje aparezca dentro de una `Card` con su imagen, nombre y estado.
2. Al hacer clic en el personaje, se abra una nueva pantalla `CharacterDetailPage`.
3. La pantalla de detalle debe mostrar:
    - Imagen grande del personaje.
    - Nombre, estado, especie y género.
    - Un botón de regreso en la `AppBar`.

### Checklist de verificación

- ¿Se muestra la imagen dentro de la lista?
- ¿El diseño de cada ítem se ve más atractivo con `Card`?
- ¿Puedes navegar hacia la pantalla de detalle y regresar?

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
                return Card(
                  child: ListTile(
                    leading: Image.network(character['image']),
                    title: Text(
                      character['name'],
                      style: TextStyle(fontWeight: FontWeight.bold),
                    ),
                    subtitle: Row(
                      children: [
                        Icon(
                          Icons.circle,
                          color: character['status'] == 'Alive'
                              ? Colors.green
                              : Colors.red,
                          size: 12,
                        ),
                        SizedBox(width: 6),
                        Text(character['status']),
                      ],
                    ),
                    onTap: () {
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => CharacterDetailPage(
                            character: character,
                          ),
                        ),
                      );
                    },
                  ),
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

class CharacterDetailPage extends StatelessWidget {
  final Map character;

  const CharacterDetailPage({super.key, required this.character});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(character['name'])),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Center(
              child: Image.network(character['image'], height: 200),
            ),
            SizedBox(height: 16),
            SizedBox(height: 24),
            Row(
              children: [
                Expanded(
                  child: Text(
                    'Estado:',
                    style: TextStyle(fontWeight: FontWeight.bold, fontSize: 16),
                  ),
                ),
                Expanded(flex: 3, child: Text(character['status'])),
              ],
            ),
            SizedBox(height: 8),
            Row(
              children: [
                Expanded(
                  child: Text(
                    'Especie:',
                    style: TextStyle(fontWeight: FontWeight.bold, fontSize: 16),
                  ),
                ),
                Expanded(flex: 3, child: Text(character['species'])),
              ],
            ),
            SizedBox(height: 8),
            Row(
              children: [
                Expanded(
                  child: Text(
                    'Género:',
                    style: TextStyle(fontWeight: FontWeight.bold, fontSize: 16),
                  ),
                ),
                Expanded(flex: 3, child: Text(character['gender'])),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```
