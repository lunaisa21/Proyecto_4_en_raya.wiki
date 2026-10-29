Clase: JuegoConecta4 

Atributos 

partidaActual : Partida 

contador : ContadorVictorias 

interfaz : InterfazJuego 

Métodos 

iniciarNuevaPartida() 

procesarJugada(columna) 

ejecutarTurnoIA() 

finalizarPartida(resultado) 

salir() 

volverAlMenu() 

 
 

Clase Abstracta: Participante 

Atributos 

color : ColorFicha 

Métodos 

asignarColor(color) 

obtenerColor() 

realizarJugada(tablero) 

 
 

Clase: JugadorHumano 

Hereda de 

Participante 

Atributos 

columnaSeleccionada : int 

Métodos 

seleccionarColumna(columna) 

realizarJugada(tablero) 

obtenerColumnaSeleccionada() 

 
 

Clase: InteligenciaArtificial 

Hereda de 

Participante 

Atributos 

validador : ValidadorJuego 

Métodos 

realizarJugada(tablero) 

calcularMovimiento(tablero) 

buscarMovimientoGanador(tablero) 

buscarMovimientoBloqueo(tablero) 

elegirColumnaValida(tablero) 

 
 

Clase: Partida 

Atributos 

estado : EstadoPartida 

turnoActual : Participante 

jugador : JugadorHumano 

ia : InteligenciaArtificial 

tablero : Tablero 

validador : ValidadorJuego 

resultado : ResultadoPartida 

Métodos 

iniciar() 

asignarColoresAleatorios() 

sortearTurnoInicial() 

ejecutarJugada(columna) 

cambiarTurno() 

esTurnoHumano() 

esTurnoIA() 

terminar(resultado) 

obtenerEstado() 

 
 

Clase: Tablero 

Atributos 

FILAS : 6 

COLUMNAS : 7 

casillas : Ficha[6][7] 

Métodos 

inicializar() 

columnaLlena(columna) 

hayEspacio() 

colocarFicha(columna, ficha) 

obtenerFicha(fila, columna) 

obtenerSiguienteFilaLibre(columna) 

obtenerColumnasDisponibles() 

estaLleno() 

limpiar() 

 
 

Clase: Ficha 

Atributos 

color : ColorFicha 

Métodos 

obtenerColor() 

 
 

Clase: ValidadorJuego 

Métodos 

hayCuatroConsecutivas(tablero, color) 

verificarHorizontal(tablero, color) 

verificarVertical(tablero, color) 

verificarDiagonalAscendente(tablero, color) 

verificarDiagonalDescendente(tablero, color) 

hayEmpate(tablero) 

obtenerResultado(tablero, colorUltimaFicha) 

 
 

Clase: ContadorVictorias 

Atributos 

victoriasJugador : int 

victoriasIA : int 

empates : int 

Métodos 

registrarVictoriaJugador() 

registrarVictoriaIA() 

registrarEmpate() 

registrarResultado(resultado) 

obtenerVictoriasJugador() 

obtenerVictoriasIA() 

obtenerEmpates() 

reiniciarContador() 

 
 

Clase: InterfazJuego 

Atributos 

mensajeActual : String 

visible : boolean 

Métodos 

mostrarTablero(tablero) 

mostrarContador(contador) 

mostrarMensajeError(mensaje) 

mostrarResultado(resultado) 

habilitarSeleccionColumnas(habilitar) 

mostrarBotonSalir() 

mostrarMenuPrincipal() 

solicitarColumna() 

 
 

Enumeración: ColorFicha 

ROJO 

AZUL 

 

Enumeración: EstadoPartida 

NO_INICIADA 

EN_CURSO 

FINALIZADA 

 

Enumeración: ResultadoPartida 

VICTORIA_JUGADOR 

VICTORIA_IA 

EMPATE 

SIN_RESULTADO 

 
 

Relaciones 

Herencia 

JugadorHumano hereda de Participante. 

InteligenciaArtificial hereda de Participante. 

Composición 

JuegoConecta4 contiene una Partida. 

JuegoConecta4 contiene un ContadorVictorias. 

JuegoConecta4 contiene una InterfazJuego. 

Partida contiene un Tablero. 

Partida contiene un ValidadorJuego. 

Agregación 

Tablero contiene de 0 a 42 Fichas. 

Asociación 

Partida se relaciona con JugadorHumano. 

Partida se relaciona con InteligenciaArtificial. 

Partida mantiene una referencia a Participante como turnoActual. [Este formato Markdown suele ser el que piden cuando solicitan el UML "en código" o "documentado en Markdown". 