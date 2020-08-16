# Move index extension branch (`expand-move-ID`)

This feature branch extends on top of the [Pokémon index extension][mon-index-branch] branch, implementing 16-bit
extension for moves. Multiple subsystems were updated to account for the index extension, making them use the new
conversion table as appropriate.

* [Conversion table definition][sec1]
* Affected subsystems
* Move animations
* Bill's PC
* Saving and reloading
* Indirection tables
* Garbage collection

(WIP — sections without links aren't finished yet)

## Conversion table definition

The move index conversion table was declared right after the [Pokémon table][mon-table], in the region allocated for
that purpose; the table is located on WRAM bank 2, at address $D300. The table is declared as `wMoveIndexTable`, with
a corresponding set of [parameter constants][table-params] prefixed by `MOVE_TABLE`; the values of those parameters
are the following:

|Constant                               |Value|
|:--------------------------------------|----:|
|`MOVE_TABLE_ENTRIES`                   |  230|
|`MOVE_TABLE_LOCKED_ENTRIES`            |   18|
|`MOVE_TABLE_CACHE_SIZE`                |   16|
|`MOVE_TABLE_SAVED_RECENT_INDEXES`      |   16|
|`MOVE_TABLE_MINIMUM_RESERVED_INDEX`    |  $FF|

The parameters defined above make the table fit exactly in $200 bytes with no padding; there are no special reserved
indexes besides -1.

The [home bank functions][home-bank-functions] needed to access this table are declared as `GetMoveIndexFromID`,
`GetMoveIDFromIndex`, `LockMoveID` and `GetLockedMoveID`; the garbage collector function for this table is also
exposed as `MoveTableGarbageCollection`.

The garbage collector will look for valid IDs in the following locations to consider them as "in use":

* Party and currently-selected PC box
* Opponent trainer's party
* Pokémon left in the Day-Care
* Bug-Catching Contest current Pokémon
* Locations used to track moves during a battle (`wCurPlayerMove`, `wCurEnemyMove`, `wLastPlayerMove`,
  `wLastEnemyMove`, `wDisabledMove`, `wEnemyDisabledMove`, `wUnusedPlayerLockedMove`, `wLastPlayerCounterMove`,
  `wLastEnemyCounterMove`, `wPlayerTrappingMove`, `wEnemyTrappingMove`, `wPlayerMoveStructAnimation`,
  `wEnemyMoveStructAnimation`)
* AI record of moves used by the player during battle
* Various temporary structs containing moves (`wBufferMonMoves`, `wTempMonMoves`, `wBattleMonMoves`, `wEnemyMonMoves`,
  `wWildMonMoves`)
* The temporary buffer in `wPutativeTMHMMove`

[home-bank-functions]: 16-bit-conversion-macro-functions#home-call-macros
[mon-index-branch]: Pokemon-index-extension-branch
[mon-table]: Pokemon-index-extension-branch#conversion-table-definition
[sec1]: #conversion-table-definition
[table-params]: 16-bit-conversion-table#definition
