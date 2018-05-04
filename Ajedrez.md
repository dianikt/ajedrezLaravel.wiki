Welcome to the ajedrez Laravel wiki!
    
    El usuario debe estar registrado para poder jugar, en caso de no estar registrado podrá registrarse.
        uid
        Nick
        email
        estado --> si esta jugando o está disponible, su estado será 1 y generará un token. 
        Cuando inicie verá las partidas que no ha terminado y los jugadores que están esperando partidas.
    Partida:
        El usuario que inicie la partida tendrá las fichas blancas y hará el primer movimento.
        para ello se enviará el token y se comprobará en cada movimiento.
        si este es posible se efectuará el movimiento, y si es en el mismo sitio de la ficha negra acabará la partida.
        habrá ganado.
        Se guarda, la fecha y hora de inicio de la partida.

