### Battleship Game Start

From server: `CONF id ship-name width height ship-name width height ship-name width height...`

For example: `CONF 0 Air_Carrier 5 1 Battleship 4 1 Submarine 3 1 Submarine 3 1 Patrol 2 1`

Send: `MOVE id SHIP ship-name width height x y ship-name width height x y ship-name width height x y...`

For example: `MOVE 0 SHIP Air_Carrier 5 1 4 0 Battleship 4 1 5 3 Submarine 1 3 2 0 Submarine 4 1 0 7 Patrol 1 2 7 7`

Response: `MOVE id OK`

### Battleship Play

From server: `MOVE gameid TURN playerindex`

If playerindex matches your playerindex (received in the `NEWG` message), then it is your turn to play.

Playing at your opponents turn will get you disqualified. Be sure that it is your turn before you play.

Send: `MOVE gameid PLAY x y`

Response: `MOVE gameid PLAY playerindex x y HIT` or `MOVE id PLAY playerindex x y MISS`
