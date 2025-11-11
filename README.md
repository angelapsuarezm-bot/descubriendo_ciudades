Manual del Juego: Descubriendo Ciudades
=======================================

1. Descripción General
----------------------
Este proyecto es un juego de preguntas y respuestas en Python, donde el jugador avanza por 10 niveles representados por ciudades principales de Colombia. Cada nivel corresponde a una ciudad y una pregunta lingüística. Al responder correctamente, se desbloquea la siguiente ciudad.

2. Estructura del Proyecto
--------------------------
- descubriendo_ciudades.py: Archivo principal con toda la lógica del juego.
- El juego se ejecuta en la terminal y no requiere dependencias externas.

3. Lógica del Juego
-------------------
- El temario es una lista de diccionarios, cada uno con:
  - nivel: número del nivel
  - ciudad: nombre de la ciudad colombiana
  - pregunta: texto de la pregunta y opciones
  - respuesta: letra correcta (A, B o C)
- El usuario responde cada pregunta. Si acierta, avanza al siguiente nivel/ciudad.
- Si falla, puede intentar de nuevo hasta acertar.
- Al finalizar, se muestra un mensaje de felicitación.

4. Niveles y Ciudades
---------------------
1. Bogotá
2. Medellín
3. Cali
4. Barranquilla
5. Cartagena
6. Bucaramanga
7. Pereira
8. Manizales
9. Santa Marta
10. Cúcuta

5. Ejecución del Juego
----------------------
1. Instala Python desde https://www.python.org/downloads/ y agrega Python al PATH.
2. Abre una terminal en la carpeta del archivo.
3. Ejecuta: python juego_linguistico.py

6. Personalización
------------------
Puedes agregar más ciudades, preguntas o modificar el temario editando la lista 'temario' en el archivo .py.

7. Créditos
8. Para la compilacion cree un repositorio en github y desde replit importe el proyecto para compilarlo
