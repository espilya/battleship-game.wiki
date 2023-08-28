
## Setup:
Para abrir el proyecto en eclipse, se recomienda importarlo como un Gradle.<br>
`File > Import > Gradle > Existing Gradle Project > 'Direccion de la carpeta Client'`<br>
`File > Import > Gradle > Existing Gradle Project > 'Direccion de la carpeta Server'`

Si hay problemas con dependencias y librerías, click derecho sobre el proyecto en el <br>
`Project Explorer`, y pulsar `Gradle > Refresh Gradle Project`
***


## Play PvE:
Para ejecutar el juego, hace falta ejecutar la clase DesktopLauncher, situado dentro de la carpeta `Client\desktop\src\desktop\launcher` <br>
Después  pulsar `Play`, elegir el tamaño y dificultad y otra vez `Play`. Antes de empezar a jugar hace falta colocar los barcos. <br>
***

## Play PvP:
Hace falta ejecutar 2 instancias de la clase DesktopLauncher, situado dentro de la carpeta `Client\desktop\src\desktop\launcher` <br>
Y tambien ejecutar el server, situado dentro de la carpeta `Server\hundir_la_flota-server\src\launcher`. <br> <br>
Desde el cliente A, hace falta crear un server eligiendo el tamaño de la partida y esperar a alguien se conecte. <br>
Desde el cliente B, hace falta entrar en multiplayer, pulsar en update, seleccionar el host y conectarse. <br>