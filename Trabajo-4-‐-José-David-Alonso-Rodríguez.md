# Informe de Refactorización y Calidad de Código

## Microservicio de Recomendaciones

## 1. Introducción

El objetivo de esta intervención en el código fuente ha sido alinear el
estilo de programación con los estándares de Python (PEP 8) y eliminar
redundancias sintácticas que afectaban la legibilidad y limpieza del
código.

Se abordaron dos áreas principales:

-   Normalización de nomenclatura
-   Limpieza de cadenas de texto

## 2. Normalización de Nomenclatura (Snake Case)

En Python la convención recomendada para nombres de variables y
argumentos es snake_case.\
Se detectó mezcla con camelCase. A continuación se listan las
correcciones realizadas.

![Captura_de_pantalla_2025-12-07_193546](https://github.com/user-attachments/assets/c5c395e4-90c2-42b4-8f10-9251d4dd02c8)

<img width="1326" height="175" alt="Captura de pantalla 2025-12-07 043349" src="https://github.com/user-attachments/assets/72c64dfd-3d87-474a-b860-f0e6f0837db8" />

### A. Corrección de idUser a id_user

#### Caso 1: get_user_plays
* Error:
``` python
def get_user_plays(idUser): 
    cur.execute(
        "SELECT track_id, timestamp FROM plays WHERE user_id = %s ORDER BY timestamp DESC",
        (idUser,)
    )
```
* Solución:
``` python
def get_user_plays(id_user): 
    cur.execute(
        "SELECT track_id, timestamp FROM plays WHERE user_id = %s ORDER BY timestamp DESC",
        (id_user,)
    )
```

#### Caso 2: get_user_likes
* Error:
``` python
def get_user_likes(idUser): 
    cur.execute("SELECT track_id, timestamp FROM likes WHERE user_id = %s", (idUser,))
```
* Solución:
``` python
def get_user_likes(id_user): 
    cur.execute("SELECT track_id, timestamp FROM likes WHERE user_id = %s", (id_user,))
```

### B. Corrección de idArtist a id_artist

#### Caso 3: get_artist_plays
* Error:
``` python
def get_artist_plays(idArtist):
    tracks_data = _fetch_from_content(f"/artists/{idArtist}/tracks")
    if not track_ids:
        return [{"artist_id": idArtist, "total_plays": 0}]
```
* Solución:
``` python
def get_artist_plays(id_artist):
    tracks_data = _fetch_from_content(f"/artists/{id_artist}/tracks")
    if not track_ids:
        return [{"artist_id": id_artist, "total_plays": 0}]
```

### C. Corrección de idTrack a id_track

#### Caso 4: get_track_plays
* Error:
``` python
def get_track_plays(idTrack):
    cur.execute("SELECT COUNT(*) FROM plays WHERE track_id = %s", (idTrack,))
```
* Solución:
``` python
def get_track_plays(id_track):
    cur.execute("SELECT COUNT(*) FROM plays WHERE track_id = %s", (id_track,))
```

#### Caso 5: get_track_likes
* Error:
``` python
def get_track_likes(idTrack):
    cur.execute("SELECT COUNT(*) FROM likes WHERE track_id = %s", (idTrack,))
```
* Solución:
``` python
def get_track_likes(id_track):
    cur.execute("SELECT COUNT(*) FROM likes WHERE track_id = %s", (id_track,))
```

## 3. Eliminación de f-strings Innecesarios

Se eliminaron tres f-strings que no interpolaban variables y solo
añadían ruido.

![Captura_de_pantalla_2025-12-07_193546](https://github.com/user-attachments/assets/756cf9f6-aaec-49b2-bcc1-bbcf70cb5ebd)

<img width="1326" height="175" alt="Captura de pantalla 2025-12-07 043349" src="https://github.com/user-attachments/assets/9f4f5ee3-d7fd-44a8-bdfb-d4acbd9189ac" />

### Caso 1
* Error:
``` python
print(f"--> [DEBUG] No hay canciones recientes.")
```
* Solución:
``` python
print("--> [DEBUG] No hay canciones recientes.")
```

### Caso 2
* Error:
``` python
print(f"--> [DEBUG] No se pudo determinar género.")
```
* Solución:
``` python
print("--> [DEBUG] No se pudo determinar género.")
```

### Caso 3
* Error:
``` python
print(f"--> [DEBUG] No se encontraron coincidencias por likes (o no hay suficientes datos).")
```
* Solución:
``` python
print("--> [DEBUG] No se encontraron coincidencias por likes (o no hay suficientes datos).")
```

## 4. Conclusión Técnica

![image](https://github.com/user-attachments/assets/54a8b289-f9b8-4371-9651-be7bb3e64fc3)

<img width="1494" height="796" alt="Captura de pantalla 2025-12-07 044043" src="https://github.com/user-attachments/assets/371f413b-39cb-4696-83f0-c233af007baa" />

Estos cambios:

-   Mejoran la consistencia en toda la base del código.
-   Reducen posibilidades de errores futuros.
-   Clarifican los logs eliminando f-strings redundantes.
-   Incrementan la mantenibilidad del microservicio.
