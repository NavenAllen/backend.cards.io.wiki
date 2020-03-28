## create
*  **Params**
   - **Player Name:** `name [string]` [Required]
   - **Player ID:** `pid [string]` [Optional]

* **Success Response:**
  * **Channel:** game-updates [Private] <br />
    **Body:** `{ type: 'CREATE', gcode: [string], pid: [string], pname: [string] }`

## probe
*  **Params**
   - **Game Code:** `code [string]` [Required]

* **Success Response:**
  * **Channel:** game-probe [Private] <br />
    **Body:** `[ { pname: [string], position: [number] } ]`

## join
*  **Params**
   - **Game Code:** `code [string]` [Required]
   - **Player Name:** `name [string]` [Required]
   - **Player Position:** `position [number]` [Required]
   - **Player ID:** `pid [string]` [Optional]

* **Success Response:**
  * **Channel:** game-updates [Room] <br />
    **Body:** `{ type: 'JOIN', pname: [string], position: [number] }`
  * **Channel:** game-updates [PRIVATE] <br />
    **Body:** `{ type: 'LIST', list: [ { pname: [string], position: [number] } ]`

## leave
*  **Params**
   - **Game Code:** `code [string]` [Required]
   - **Player ID:** `pid [string]` [Required]

* **Success Response:**
  * **Channel:** game-updates [Room] <br />
    **Body:** `{ type: 'LEAVE', pname: [string], position: [number] }`

## start
*  **Params**
   - **Game Code:** `code [string]` [Required]
   - **Player ID:** `pid [string]` [Required]

* **Success Response:**
  * **Channel:** game-updates [Room] <br />
    **Body:** `{ type: 'START' }`

## play-ask
*  **Params**
   - **Game Code:** `code [string]` [Required]
   - **Source Player ID:** `fid [string]` [Required]
   - **Destination Player Position:** `tpos [number]` [Required]
   - **Query Card:** `card [string]` [Required]

* **Success Response:**
  * **Channel:** play-ask [Private] <br />
    **Body:** `{ type: 'ASK' }`

## play-transfer
*  **Params**
   - **Game Code:** `code [string]` [Required]
   - **Source Player ID:** `fid [string]` [Required]
   - **Destination Player Position:** `tpos [number]` [Required]

* **Success Response:**
  * **Channel:** play-transfer [Private] <br />
    **Body:** `{ type: 'TRANSFER' }`

## play-declare
*  **Params**
   - **Game Code:** `code [string]` [Required]
   - **Player ID:** `fid [string]` [Required]
   - **Declaration:** `declaration [string[][]]` [Required]

* **Success Response:**
  * **Channel:** play-declare [Private] <br />
    **Body:** `{ type: 'DECLARE' }`

## destroy
*  **Params**
   - **Game Code:** `code [string]` [Required]
   - **Player ID:** `pid [string]` [Required]

## game-data
* **Success Response:**
  * **Channel:** game-data [Room] <br />
    **Body:** `{ type: 'GAME', data: [Game] }`

## player-data
* **Success Response:**
  * **Channel:** player-data [Private] <br />
    **Body:** `{ type: 'PLAYER', data: [Player] }`

