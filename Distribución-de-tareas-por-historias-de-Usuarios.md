Puntuación Letras:
* Como jugador quiero que cada ficha tenga una puntuación asignada para que las letras menos comunes den más puntos
> Asignar una puntuación a cada ficha según la letra que sea (Los comodines valen 0)

Tablero:
* Yo como jugador quiero tener un tablero de 15x15 para tener donde jugar
> Crear lista de listas para formar tablero
>  Crear interfaz grafica para dibujar el tablero

Diccionario:
* Como jugador quiero que el juego tenga un diccionario de palabras estándar para limitar las palabras que se pueden formar
> Crear un archivo de texto con al menos 1000 palabras
> Crear una función de búsqueda que verifique si el archivo de texto contiene una palabra
> Crear una función que permita agregar palabras nuevas al archivo de texto.

Resultado de Partida:
* Como jugador quiero que se muestre los puntajes obtenidos en la partida para saber quien gano
>  Crear ventana que muestra el puntaje en pantalla.

Cantidad de Jugadores:
* Como cliente quiero que en las partidas se permitan dos o más jugadores para poder jugar contra personas
Tareas:
> Crear conexión servidor-cliente
> Crear interfaz de inicio para el cliente
> Permitir que se conecten 2-4 jugadores

Formar Palabras:
* Como cliente quiero que en el juego haya que formar palabras usando fichas para entretenerme
> Implementa opcion que permita colocar fichas en el tablero
> Crear funcion que envie la palabra al tablero cuando se presione Scrablle

Cantidad de fichas:
* Yo como jugador quiero que el juego tenga un número limitado de fichas para limitar las palabras disponibles
> Crear una clase “Ficha” para representar cada ficha
> Crear método que verifica cantidad de fichas del jugador
> Crear método que rellena las fichas del jugador (Debe tener 8)
> Crear método que verifica cuántas fichas extras

Turnos:
* Como jugador quiero que se juegue por turnos para que el juego se desarrolle de forma ordenada 
> asignar un turno a cada jugador según el orden en que se unen a la partida
> Actualizar cada cliente cada vez que haya un cambio de turno
> Crear funcion que pase al jugar de turno cuando se presiona “Scrabble”, “pasar turno” o “se cambian de fichas”

Código:
* Como cliente quiero que los jugadores se puedan unir a las partidas con un código para poder jugar en privado
> Crear función que asigne código cuando se crea la partida
> Permite cliente unirse a una partida usando el código

Verificar Palabra:
* Como jugador quiero poder verificar la palabra para revisar en caso de que el juego la note como incorrecta enviando un SMS a un experto
> Crear función que valide si una palabra ingresada existe en el diccionario
> Crear función que permita enviar un mensaje de texto a un experto cuando una palabra sea inválida

Nombre Jugador:
* Yo como jugador quiero tener un nombre en la partida para identificarme
> Crear funcion que solicite un nombre al cliente cuando se une a una partida

Fin de Partida:
* Yo como jugador quiero que la partida termine cuando se acaben las fichas para finalizar la partida
> Crear Funcion que al verificar que no existen mas letras finaliza la partida
