# 🕒 Hora 4 – Mejorando la App: Interactividad y Favoritos

Meta de la hora: aprender a manejar eventos en widgets, usar estado (StatefulWidget) para actualizar la interfaz, y agregar la funcionalidad de marcar personajes como favoritos en la app.

## 1. Recordatorio: `Stateless` vs `Stateful` Widgets

Hasta ahora hemos usado principalmente **StatelessWidget**: widgets que no cambian mientras la app corre.

Pero, si queremos que algo cambie (ejemplo: marcar un personaje como favorito), necesitamos un **StatefulWidget**.

👉 `StatefulWidget` nos permite tener variables que cambian de valor y que, al cambiar, hacen que la UI se vuelva a dibujar.

```dart
class Contador extends StatefulWidget {
  @override
  _ContadorState createState() => _ContadorState();
}

class _ContadorState extends State<Contador> {
  int contador = 0;

  void incrementar() {
    setState(() {
      contador++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        Text('Contador: $contador'),
        ElevatedButton(
          onPressed: incrementar,
          child: Text('Incrementar'),
        )
      ],
    );
  }
}
```

👉 Nota: usamos `setState` para avisar a Flutter que debe re-dibujar la UI con el nuevo valor.

## 2. Eventos en widgets

Ya vimos que algunos widgets tienen callbacks, como `onTap`, `onPressed` o `onLongPress`. Estos permiten registrar **acciones del usuario**.

```dart
ElevatedButton(
  onPressed: () {
    print('Botón presionado');
  },
  child: Text('Click aquí'),
)
```

En listas con personajes (`ListTile`), podemos usar:

```dart
ListTile(
  title: Text('Rick Sanchez'),
  onTap: () {
    print('Seleccionado Rick');
  },
)
```

## 3. ¿Qué son las SharedPreferences?

`SharedPreferences` es un mecanismo de almacenamiento **clave–valor** muy sencillo que provee Flutter (a través de un paquete externo) para guardar datos pequeños en el dispositivo, incluso después de cerrar la app. Se usan típicamente para:

- Guardar configuraciones del usuario (tema oscuro, idioma, etc.).
- Recordar el inicio de sesión (tokens, IDs).
- Mantener listas simples como los **favoritos** en nuestro caso.

👉 Los datos se almacenan de manera **persistente**, es decir, no se borran al cerrar la app.

### Cómo usarlas

1. Agregar dependencia en **pubspec.yaml**:

    ```yaml
    dependencies:
      shared_preferences: ^2.5.3
    ```

2. Obtener instancia:

    ```dart
    final prefs = await SharedPreferences.getInstance();
    ```

3. Guardar datos:

    ```dart
    await prefs.setString('usuario', 'Rick Sanchez');
    await prefs.setInt('edad', 70);
    await prefs.setBool('esHumano', false);
    await prefs.setStringList('favoritos', ['1','2','3']);
    ```

4. Leer datos:

    ```dart
    String? nombre = prefs.getString('usuario');
    List<String>? favoritos = prefs.getStringList('favoritos');
    ```

5. Eliminar datos:

    ```dart
    await prefs.remove('usuario');
    ```

En nuestra app usamos `setStringList` y `getStringList` para guardar y recuperar los IDs de los personajes favoritos.

## 4. Agregando favoritos a los personajes

Vamos a combinar `StatefulWidget` + eventos en un **ListView de personajes**. Queremos que al presionar un ícono de estrella ⭐, el personaje se guarde como favorito.

```dart
import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';

class PersonajesScreen extends StatefulWidget {
  @override
  _PersonajesScreenState createState() => _PersonajesScreenState();
}

class _PersonajesScreenState extends State<PersonajesScreen> {
  Set<int> favoritos = {}; // IDs de personajes
  List personajes = [];

  @override
  void initState() {
    super.initState();
    _cargarFavoritos();
  }

  Future<void> _cargarFavoritos() async {
    final prefs = await SharedPreferences.getInstance();
    final favIds = prefs.getStringList('favoritos') ?? [];
    setState(() {
      favoritos = favIds.map((e) => int.parse(e)).toSet();
    });
  }

  Future<void> _guardarFavoritos() async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setStringList(
      'favoritos', favoritos.map((e) => e.toString()).toList(),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Personajes (${favoritos.length})')),
      body: FutureBuilder(
        future: fetchCharacters(), // función que obtiene personajes de la API
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.waiting) {
            return Center(child: CircularProgressIndicator());
          }

          if (snapshot.hasError) {
            return Center(child: Text('Error al cargar'));
          }

          personajes = snapshot.data!;

          return ListView.builder(
            itemCount: personajes.length,
            itemBuilder: (context, index) {
              final personaje = personajes[index];
              final esFavorito = favoritos.contains(personaje["id"]);

              return ListTile(
                leading: Image.network(personaje["image"]),
                title: Text(personaje["name"]),
                trailing: IconButton(
                  icon: Icon(
                    esFavorito ? Icons.star : Icons.star_border,
                    color: esFavorito ? Colors.yellow : Colors.grey,
                  ),
                  onPressed: () {
                    setState(() {
                      if (esFavorito) {
                        favoritos.remove(personaje["id"]);
                        ScaffoldMessenger.of(context).showSnackBar(
                          SnackBar(content: Text('Eliminado de favoritos')),
                        );
                      } else {
                        favoritos.add(personaje["id"]);
                        ScaffoldMessenger.of(context).showSnackBar(
                          SnackBar(content: Text('Agregado a favoritos')),
                        );
                      }
                      _guardarFavoritos();
                    });
                  },
                ),
                onTap: () {
                  Navigator.push(
                    context,
                    MaterialPageRoute(
                      builder: (context) => FavoritosScreen(
                        favoritos: personajes
                            .where((p) => favoritos.contains(p["id"]))
                            .toList(),
                      ),
                    ),
                  );
                },
              );
            },
          );
        },
      ),
    );
  }
}

class FavoritosScreen extends StatelessWidget {
  final List favoritos;

  FavoritosScreen({required this.favoritos});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Favoritos')),
      body: ListView.builder(
        itemCount: favoritos.length,
        itemBuilder: (context, index) {
          final personaje = favoritos[index];
          return ListTile(
            leading: Image.network(personaje["image"]),
            title: Text(personaje["name"]),
            trailing: IconButton(
              icon: Icon(Icons.delete, color: Colors.red),
              onPressed: () {
                // Aquí podrías implementar lógica para quitar de favoritos directamente
              },
            ),
          );
        },
      ),
    );
  }
}
```

👉 Aquí añadimos:

- Contador dinámico en el **AppBar** con la cantidad de favoritos.
- **SnackBar** para dar retroalimentación.
- **Nueva pantalla de Favoritos** a la que se navega con `Navigator.push`.
- Persistencia ligera con **SharedPreferences** para que los favoritos se guarden aunque se cierre la app.
