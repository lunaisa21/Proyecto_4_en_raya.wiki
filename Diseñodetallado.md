# 4 en línea: diagrama de clases

Organización en tres paquetes:

- `datos`: atributos de jugadores, fichas, tablero y marcador.
- `operaciones`: métodos con la lógica del juego.
- `interface`: interacción con el usuario.

## Diagrama

```mermaid
classDiagram
    direction TB

    namespace datos {
        class Jugador {
            -nombre: String
            -color: ColorFicha
            -victorias: int
            -esIA: boolean
        }
        class Partida {
            -tablero: Tablero
            -jugador: Jugador
            -ia: Jugador
            -turnoActual: Jugador
            -terminada: boolean
            -marcador: Marcador
        }
        class Marcador {
            -victoriasJugador: int
            -victoriasIA: int
            -empates: int
        }
        class Tablero {
            -filas: int = 6
            -columnas: int = 7
            -casillas: Ficha[][]
        }
        class Ficha {
            -color: ColorFicha
        }
        class ColorFicha {
            <<enumeration>>
            +ROJO
            +AZUL
        }
    }

    namespace operaciones {
        class GestorPartida {
            +iniciarPartida() void
            +elegirJugadorInicial() Jugador
            +asignarColores() void
            +colocarFicha(columna: int) boolean
            +alternarTurno() void
            +registrarVictoria(g: Jugador) void
            +registrarEmpate() void
            +salir() void
        }
        class ValidadorTablero {
            +columnaLlena(col: int) boolean
            +filaLibre(col: int) int
            +hayCuatroEnLinea() boolean
            +tableroLleno() boolean
        }
        class LogicaIA {
            +calcularJugada() int
            +buscarVictoria() int
            +buscarBloqueo() int
            +ejecutarJugada() void
        }
    }

    namespace interface {
        class VentanaJuego {
            -gestor: GestorPartida
            -panelTablero: PanelTablero
            -panelMarcador: PanelMarcador
            +seleccionarColumna() int
            +mostrarMensajeError(msg: String) void
            +mostrarResultado(r: String) void
            +botonSalir() void
        }
        class PanelTablero {
            -filas: int
            -columnas: int
            +dibujarFichas() void
            +resaltarColumna(c: int) void
        }
        class PanelMarcador {
            -marcador: Marcador
            +actualizarMarcador() void
        }
    }

    Partida o-- Jugador : agrupa
    Partida *-- Tablero
    Partida *-- Marcador
    Tablero *-- Ficha
    Jugador --> ColorFicha
    Ficha --> ColorFicha

    GestorPartida --> ValidadorTablero
    GestorPartida --> LogicaIA
    GestorPartida ..> Partida : «use»
    ValidadorTablero ..> Tablero : «use»
    LogicaIA ..> Tablero : «use»

    VentanaJuego --> GestorPartida
    VentanaJuego --> PanelTablero
    VentanaJuego --> PanelMarcador
    PanelMarcador ..> Marcador : «use»
```

## Paquete `datos`

| Clase | Atributos | Requisitos |
| ----- | --------- | ---------- |
| `Jugador` | nombre, color, victorias, esIA | RQ02, RQ05 |
| `Partida` | tablero, jugador, ia, turnoActual, terminada, marcador | RQ01, RQ04 |
| `Marcador` | victoriasJugador, victoriasIA, empates | RQ07, RQ08, RQ11, RNF04 |
| `Tablero` | filas = 6, columnas = 7, casillas | RQ03 |
| `Ficha` | color | RQ05, RQ06 |
| `ColorFicha` (enum) | ROJO, AZUL | RQ05 |

## Paquete `operaciones`

| Clase | Responsabilidad | Requisitos |
| ----- | --------------- | ---------- |
| `GestorPartida` | Iniciar la partida, elegir quién empieza, asignar colores, colocar fichas, alternar turnos y registrar el resultado | RQ01, RQ02, RQ04, RQ05, RQ06, RQ08, RQ14 |
| `ValidadorTablero` | Columna llena, fila libre, 4 en línea (horizontal, vertical y diagonal) y tablero lleno | RQ09, RQ10, RQ11 |
| `LogicaIA` | Calcular y ejecutar la jugada de la IA: primero busca ganar y si no, bloquea al jugador | RQ12, RQ13 |

## Paquete `interface`

| Clase | Responsabilidad | Requisitos |
| ----- | --------------- | ---------- |
| `VentanaJuego` | Seleccionar columna, mostrar errores y resultado, botón "Salir" | RQ06, RQ09, RQ14, RNF02 |
| `PanelTablero` | Dibujar el tablero y las fichas con colores distinguibles | RQ03, RNF01, RNF03 |
| `PanelMarcador` | Mostrar y actualizar el contador de victorias | RQ07, RNF01 |

## Relaciones

| Tipo | Relación |
| ---- | -------- |
| Composición | `Partida` ◆ `Tablero`, `Partida` ◆ `Marcador`, `Tablero` ◆ `Ficha` (42 casillas) |
| Agregación | `Partida` ◇ `Jugador` (2 jugadores: persona e IA) |
| Asociación | `Jugador` → `ColorFicha`, `Ficha` → `ColorFicha`, `VentanaJuego` → `GestorPartida` |
| Dependencia `«use»` | `operaciones` → `datos` |

## Pruebas unitarias (RNF05)

Las pruebas JUnit deben apuntar al paquete `operaciones`:

- `ValidadorTablero.hayCuatroEnLinea()`: horizontal, vertical y las dos diagonales.
- `ValidadorTablero.columnaLlena()` y `tableroLleno()`.
- `GestorPartida.colocarFicha()`: la ficha cae en la fila más baja disponible.
- `LogicaIA`: elige la jugada ganadora y bloquea al jugador cuando corresponde.
