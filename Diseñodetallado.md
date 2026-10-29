
# Diagrama de clases UML — Juego Conecta 4

```mermaid
classDiagram
direction TB

class JuegoConecta4 {
    -Partida partidaActual
    -ContadorVictorias contador
    -InterfazJuego interfaz
    +iniciarNuevaPartida()
    +procesarJugada(columna)
    +ejecutarTurnoIA()
    +finalizarPartida(resultado)
    +salir()
    +volverAlMenu()
}

class Participante {
    <<abstract>>
    #ColorFicha color
    +asignarColor(color)
    +obtenerColor()
    +realizarJugada(tablero)
}

class JugadorHumano {
    -int columnaSeleccionada
    +seleccionarColumna(columna)
    +realizarJugada(tablero)
    +obtenerColumnaSeleccionada()
}

class InteligenciaArtificial {
    -ValidadorJuego validador
    +realizarJugada(tablero)
    +calcularMovimiento(tablero)
    +buscarMovimientoGanador(tablero)
    +buscarMovimientoBloqueo(tablero)
    +elegirColumnaValida(tablero)
}

class Partida {
    -EstadoPartida estado
    -Participante turnoActual
    -JugadorHumano jugador
    -InteligenciaArtificial ia
    -Tablero tablero
    -ValidadorJuego validador
    -ResultadoPartida resultado
    +iniciar()
    +asignarColoresAleatorios()
    +sortearTurnoInicial()
    +ejecutarJugada(columna)
    +cambiarTurno()
    +esTurnoHumano()
    +esTurnoIA()
    +terminar(resultado)
    +obtenerEstado()
}

class Tablero {
    +FILAS: int = 6
    +COLUMNAS: int = 7
    -Ficha[][] casillas
    +inicializar()
    +columnaLlena(columna)
    +hayEspacio()
    +colocarFicha(columna, ficha)
    +obtenerFicha(fila, columna)
    +obtenerSiguienteFilaLibre(columna)
    +obtenerColumnasDisponibles()
    +estaLleno()
    +limpiar()
}

class Ficha {
    -ColorFicha color
    +obtenerColor()
}

class ValidadorJuego {
    +hayCuatroConsecutivas(tablero, color)
    +verificarHorizontal(tablero, color)
    +verificarVertical(tablero, color)
    +verificarDiagonalAscendente(tablero, color)
    +verificarDiagonalDescendente(tablero, color)
    +hayEmpate(tablero)
    +obtenerResultado(tablero, colorUltimaFicha)
}

class ContadorVictorias {
    -int victoriasJugador
    -int victoriasIA
    -int empates
    +registrarVictoriaJugador()
    +registrarVictoriaIA()
    +registrarEmpate()
    +registrarResultado(resultado)
    +obtenerVictoriasJugador()
    +obtenerVictoriasIA()
    +obtenerEmpates()
    +reiniciarContador()
}

class InterfazJuego {
    -String mensajeActual
    -boolean visible
    +mostrarTablero(tablero)
    +mostrarContador(contador)
    +mostrarMensajeError(mensaje)
    +mostrarResultado(resultado)
    +habilitarSeleccionColumnas(habilitar)
    +mostrarBotonSalir()
    +mostrarMenuPrincipal()
    +solicitarColumna()
}

class ColorFicha {
    <<enumeration>>
    ROJO
    AZUL
}

class EstadoPartida {
    <<enumeration>>
    NO_INICIADA
    EN_CURSO
    FINALIZADA
}

class ResultadoPartida {
    <<enumeration>>
    VICTORIA_JUGADOR
    VICTORIA_IA
    EMPATE
    SIN_RESULTADO
}

%% Herencia
Participante <|-- JugadorHumano
Participante <|-- InteligenciaArtificial

%% Composición
JuegoConecta4 *-- Partida : partidaActual
JuegoConecta4 *-- ContadorVictorias : contador
JuegoConecta4 *-- InterfazJuego : interfaz
Partida *-- Tablero : tablero
Partida *-- ValidadorJuego : validador

%% Agregación
Tablero o-- "0..42" Ficha : casillas

%% Asociaciones
Partida --> JugadorHumano : jugador
Partida --> InteligenciaArtificial : ia
Partida --> Participante : turnoActual
InteligenciaArtificial --> ValidadorJuego : validador

%% Uso de enumeraciones
Participante --> ColorFicha : color
Ficha --> ColorFicha : color
Partida --> EstadoPartida : estado
Partida --> ResultadoPartida : resultado
ContadorVictorias ..> ResultadoPartida : registra
ValidadorJuego ..> ResultadoPartida : determina
```

