# I. Manual para el jugador (USUARIO-CLIENTE).

## I.1 Introducción.
Se trata de un juego basado en PAC-MAN, con el cambio de que este se trata de una aplicación multijugador.

## I.2 Reglas del juego.
1. El maximo numero de jugadores es de 4.
2. Cada jugador cuenta con 3 vidas.
3. El ganador de la partida se determina por la cantidad de puntos adquiridos en la partida.

## I.3 Instrucciones para el jugador.
1. Usa las flechas en pantalla para moverte por el mapa.
2. En caso de chocar con otro jugador ...

## I.4 FAQ y resolución de problemas.

# II. Manual para el administrador (USUARIO-ADMINISTRADOR).

## II.1 Introducción.
Se trata de una aplicación cliente servidor basada en el juego de PACMAN.

## II.2 Reglas de configuración.
1. Se iniciara el servidor con ip local usando local host o su equivalente(127.0.0.1)

## II.3 Instrucciones para el administrador.
1.VErificar servidor siempre este activo

## II.4 FAQ y resolución de problemas.
1. En caso de fallo del programa cerrar terminal y volver a iniciar.
2. Asegurarse de que se inicie primero el servidor y posteriormente los clientes.

# III. Reporte técnico.

## III.1 Introducción
El codigo funcional del juego esta comentado en cada seccion que indica la relacion de cada una de las clases o su funcionalidad.
Las clases implementadas se instanciaran primeramente como un solo jugador y posteriormente en la funcion cliente servidor.

## III.2 Requisitos del sistema.
Minimo:
1. OS: Windows XP, Windows Vista, Windows 7, Windows 8.
2. Procesesador: 1 GHz or faster 32-bit (x86) or 64-bit (x64) processor.
3. Memoria: 1 GB RAM.
4. Graficas: DirectX 9 graphics device.
5. DirectX: Version 9.0c.
6. Red: LAN.
7. Almacenamiento: 500 MB available space.
8. Tarjeta de sonido: DirectX 9 sound device.

## III.3 Especificaciones técnicas.

## III.4 Instrucciones para el programador.
El codigo se implementara en primera instancion como juego local en una sola maquina de un solo jugador teniendo la opcion de seleccionar la opcion de multijugador. Primeramente se iniciara el servidor y despues los clientes dependiendo la cantidad de jugadores que se deseen. El juego a presentar sera solamente de dos jugadores con la posibilidad a ser ampliado a un maximo de 4 jugadores.