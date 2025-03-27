Requisitos
 Compilador C++: Necesitarás un compilador como g++ o clang++.

Sistema operativo: Este proyecto es compatible con Windows, Linux o MacOS.

Compilación

 Para compilar el juego, ejecuta el siguiente comando en la terminal:  g++ -o juego main.cpp Jugadores.cpp Mazo.cpp Tablero.cpp -std=c++11

Ejecución

Para jugar, ejecuta el siguiente comando según tu sistema operativo: En Linux/Mac es con ./juego y en Windows es con juego.exe

Uso:
 * Al iniciar el juego, se te pedirá que ingreses el número de jugadores.
 *  Cada jugador recibirá un número de cartas.
 *  Los jugadores tiran cartas en turnos, y el jugador con la carta más poderosa gana la ronda.
 *  El juego continúa hasta que se cumpla la condición de finalización.