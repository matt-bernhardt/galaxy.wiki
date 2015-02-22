Game initialization
  Get number of players
  Set game options
  Create world

Turn Loop

A) Order Phase
   For each player:
     Receive fleet orders

B) Execute Phase
   1) For each fleet:
     If "pending" > 0, pending --
     If pending is _now_ 0, then arrives
       If new location is friendly:
         Host fleet = host fleet + travellers
       Else:
         Battle

   2) For each planet:
     Fleet size ++ by production value

C) Winner Phase
   If only one player has fleets:
     Declare winner
   Else:
     Turn ends  