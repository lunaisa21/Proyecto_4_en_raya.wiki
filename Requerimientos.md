## Funcionales
| Código | Descripción | Usuario funcional |
| ------ | ----------- | ----------------- |
| RQ01   | El sistema debe permitir iniciar una nueva partida | @sistema |
| RQ02   | El sistema debe elegir aleatoriamente quién inicia la partida (el jugador o la IA) | @sistema |
| RQ03   | El juego debe presentar un tablero de 7 columnas por 6 filas | @sistema |
| RQ04   | Los turnos deben ser alternados; ninguno juega dos veces seguidas| @sistema|
| RQ05   | El sistema elige aleatoriamente qué colores usará cada uno para la partida (rojo y azul)| @sistema|
| RQ06   |En su debido turno, el jugador debe seleccionar la columna en la que quiere colocar la ficha; dicha ficha debe caer en la posición más baja disponible | @usuario|
| RQ07   |El juego presentará un contador de victorias | @sistema|
| RQ08   |Al final de cada partida, el sistema sumará una victoria al contador del ganador | @sistema|
| RQ09   |El sistema valida si la columna seleccionada está llena; de ser así, no permitirá colocar la ficha, mostrará un mensaje de error y permitirá seleccionar otra columna | @sistema|
| RQ10   |El sistema, al final de cada jugada, debe validar si hay 4 fichas del mismo color consecutivas en cualquier dirección (horizontal, vertical o diagonal); si es así, dará por terminada la partida y sumará la victoria | @sistema|
| RQ11   |En caso de que el tablero quede lleno sin que se encuentren 4 fichas consecutivas, el sistema definirá el resultado como empate y lo registrará en el contador | @sistema|
| RQ12   | Después de que el jugador ejecute su movimiento, la IA debe calcular y ejecutar su jugada de manera automática| @sistema|
| RQ13   | La IA revisa si el jugador tiene oportunidad de ganar para intentar bloquearlo o si tiene opción de victoria para realizar el movimiento ganador| @sistema|
| RQ14   |El sistema debe proporcionar un botón de "Salir" visible durante la partida para permitir al usuario finalizar la sesión actual o regresar al menú principal | @usuario|
## No funcionales
| Código | Descripción | Usuario funcional |
| ------ | ----------- | ----------------- |
| RQ01   | El tablero y contador de victoria debe ser intuitivo y comprensible para cualquier usuario | @sistema |
| RQ02   | Los mensajes de error deben ser claros, visualmente distinguibles y resolverse rápidamente  | @sistema | 
| RQ03   | El color de las fichas debe ser distinguible con el tablero de tal manera que estos no se confundan | @sistema |
| RQ04   | El estado del contador de victorias debe persistir correctamente durante toda la sesión activa de juego | @sistema |
| RQ05   | El proyecto debe incluir pruebas unitarias ( por ejemplo, JUnit) que validen la logica principal del juego | @sistema |