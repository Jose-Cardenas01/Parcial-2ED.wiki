Clases:

1. Carta

Atributos:
* int est: Estado de la carta (0: Disponible, 1: Ya fue lanzada, 2: Sin repartir).
* int poder: Poder de la carta.
* char color: Color de la carta (R, V, A, N).

Métodos:

* Carta(): Constructor que inicializa los atributos de la carta.

2. Mazo

Atributos:

* vector<Carta> monto: Vector que contiene las cartas del mazo.
* int size: Tamaño del mazo.

Métodos:

* Mazo(): Constructor por defecto.
* Mazo(int size): Constructor que inicializa el mazo con un tamaño específico.
* vector<Carta> Repartir(int numcartas): Reparte un número específico de cartas.
* void Revolver(): Mezcla las cartas del mazo.

3. Jugadores

Atributos:

* int id: Identificador del jugador.
* int numpla: Número de jugadores.
* int puntos: Puntos acumulados por el jugador.
* int numcartas: Número de cartas que tiene el jugador.
* vector<Carta> baraja: Baraja de cartas del jugador.
* vector<Jugadores> players: Vector que contiene todos los jugadores.

Métodos:

* Jugadores(): Constructor por defecto.
* Jugadores(int numpla, Mazo* pdr): Constructor que inicializa el jugador con el número de jugadores y un puntero al mazo.
* Carta Tirar(int id): Permite al jugador tirar una carta.
* void Puntaje(int id): Suma un punto al jugador.
* void Mostrar(int id): Muestra las cartas disponibles del jugador.
* int getnumcartas(): Devuelve el número de cartas del jugador.

4. Tablero

Atributos:

* int jugadores: Número de jugadores en el tablero.
* int contador: Contador de turnos.
* vector<int> jugador: Vector que almacena los identificadores de los jugadores.
* vector<Carta> cartastemp: Vector temporal para almacenar las cartas jugadas en un turno.

Métodos:

* Tablero(): Constructor por defecto.
* Tablero(int jugadores): Constructor que inicializa el tablero con el número de jugadores.
* void Turno(Jugadores* pdr): Maneja el turno de los jugadores.
* void clean(): Limpia la pantalla (dependiendo del sistema operativo)

Diagrama De Clases:

![Diagrama Juego De Cartas 2](https://github.com/user-attachments/assets/1bf6ceba-c5b2-422b-9c2e-aa6076ccd0d4)


