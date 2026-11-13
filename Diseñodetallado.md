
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
            -nombreJugador: String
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
        class GenericDAO~T~ {
            <<interface>>
            +crear(t: T) void
            +consultar() List~T~
            +actualizar(t: T) void
            +eliminar(t: T) void
        }
        class OperacionesJugador {
            +crear(j: Jugador) void
            +consultar() List~Jugador~
            +actualizar(j: Jugador) void
            +eliminar(j: Jugador) void
        }
        class OperacionesMarcador {
            +crear(m: Marcador) void
            +consultar() List~Marcador~
            +actualizar(m: Marcador) void
            +eliminar(m: Marcador) void
        }
        class GestorConexion {
            -usuario: String
            -clave: String
            -urlConexion: String
            -host: String
            -db: String
            +GestorConexion(esPostgres: boolean)
            +obtenerConexion() Connection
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

    %% Relaciones en datos
    Partida o-- Jugador : agrupa
    Partida *-- Tablero
    Partida *-- Marcador
    Tablero *-- Ficha
    Jugador --> ColorFicha
    Ficha --> ColorFicha

    %% Relaciones en operaciones (lógica)
    GestorPartida --> ValidadorTablero
    GestorPartida --> LogicaIA
    GestorPartida ..> Partida : «use»
    ValidadorTablero ..> Tablero : «use»
    LogicaIA ..> Tablero : «use»

    %% Relaciones en operaciones (base de datos)
    GestorPartida --> OperacionesJugador
    GestorPartida --> OperacionesMarcador
    OperacionesJugador ..|> GenericDAO : implementa
    OperacionesMarcador ..|> GenericDAO : implementa
    OperacionesJugador ..> GestorConexion : «use»
    OperacionesMarcador ..> GestorConexion : «use»
    OperacionesJugador ..> Jugador : «use»
    OperacionesMarcador ..> Marcador : «use»

    %% Relaciones en interface
    VentanaJuego --> GestorPartida
    VentanaJuego --> PanelTablero
    VentanaJuego --> PanelMarcador
    PanelMarcador ..> Marcador : «use»
```