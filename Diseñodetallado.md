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