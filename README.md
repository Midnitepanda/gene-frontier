# Gene Frontier

A biotech board game for 2 to 4 players. Open `index.html` to play on one shared screen, or pick **Online with friends**: one player hosts and gets a 4-letter code, and the others join with that code on their own devices.

Online play sends game moves through free public MQTT servers over secure WebSockets (EMQX, HiveMQ and shiftr.io public brokers), so it works on networks that block direct browser-to-browser connections. The host's browser runs the game and checks every move.
