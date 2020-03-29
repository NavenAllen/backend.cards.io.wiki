## play-ask
*  **Params**
   - **Game Code:** `code [string]` [Required]
   - **Source Player ID:** `fid [string]` [Required]
   - **Destination Player Position:** `tpos [number]` [Required]
   - **Query Card:** `card [string]` [Required]

* **Success Response:**
  * **Channel:** play-ask [Private] <br />
    **Body:** `{ code: 200, type: 'ASK' }`

## play-transfer
*  **Params**
   - **Game Code:** `code [string]` [Required]
   - **Source Player ID:** `fid [string]` [Required]
   - **Destination Player Position:** `tpos [number]` [Required]

* **Success Response:**
  * **Channel:** play-transfer [Private] <br />
    **Body:** `{ code: 200, type: 'TRANSFER' }`

## play-declare
*  **Params**
   - **Game Code:** `code [string]` [Required]
   - **Player ID:** `fid [string]` [Required]
   - **Declaration:** `declaration [string[][]]` [Required]

* **Success Response:**
  * **Channel:** play-declare [Private] <br />
    **Body:** `{ code: 200, type: 'DECLARE' }`
