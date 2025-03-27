Clases:

Mazo

Descripción: Esta clase representa un conjunto de cartas. Se encarga de gestionar las cartas que se utilizan en el juego, incluyendo la creación, mezcla y distribución de las cartas a los jugadores.

Atributos:

* vector<Mazo> cartas: Un vector que contiene las cartas del mazo.
* int size: El tamaño del mazo (número de cartas).

Métodos:

* Mazo(): Constructor por defecto que inicializa un mazo vacío.
* Mazo(int size): Constructor que inicializa un mazo con un tamaño específico.
* Mazo Repartir(int jugadores, vector<Mazo> baraja): Método que reparte cartas a los jugadores.
* void Revolver(): Método que mezcla las cartas del mazo.
* int getsize(): Devuelve el tamaño del mazo.
* Mazo getmazo(): Devuelve el mazo actual.

Jugadores

Descripción: Esta clase maneja la lógica de los jugadores en el juego. Se encarga de la distribución de cartas, el puntaje y las acciones que los jugadores pueden realizar durante su turno.

Atributos:

* int numcartas: Número de cartas que tiene el jugador.
* int numpla: Número de jugadores en la partida.
* Mazo m: El mazo de cartas del jugador.
* vector<Jugadores> players: Vector que contiene todos los jugadores.
* int id: Identificador único del jugador.
* int puntos: Puntos acumulados por el jugador.

Métodos:

* Jugadores(): Constructor por defecto.
* Jugadores(int numpla): Constructor que inicializa un jugador con un número específico de jugadores.
* Mazo Tirar(int id): Método que permite al jugador tirar una carta.
* void Puntaje(int id): Método que actualiza el puntaje del jugador.
* void Mostrar(): Método que muestra la información del jugador.

Tablero

Descripción: Esta clase controla el flujo del juego y gestiona los turnos de los jugadores. Se encarga de determinar cuándo termina el juego y quién es el ganador.

Atributos:

*  int contador: Contador de rondas jugadas.
*  Jugadores jug: Instancia de la clase Jugadores que representa a los jugadores en el juego.
*  Mazo m: El mazo de cartas utilizado en el tablero.
*  vector<Mazo> cartastemp: Vector que almacena cartas temporales durante el juego.
*  int jugadores: Número total de jugadores en la partida.

Métodos:

* Tablero(int jugadores): Constructor que inicializa el tablero con un número específico de jugadores.
* void Turno(): Método que gestiona el turno de los jugadores.
* bool final(): Método que determina si el juego ha terminado.

Diagrama De Clases:

![Diagrama Juego De Cartas (1)](https://github.com/user-attachments/assets/1e066056-37d5-46bd-ac8e-1f140c6297e1)

