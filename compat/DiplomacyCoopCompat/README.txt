Diplomacy Coop Compat (by Coodsz)

Makes the Diplomacy mod safe in Bannerlord Coop.

In co-op the server runs the campaign. Players' PCs can't change the world
themselves: they ask the server through the game's normal buttons (kingdom
decisions, votes, the gift fief popup). Diplomacy's extra buttons change the
world directly, so on a player's PC they only changed that PC.

Only while a co-op game is running (single player is untouched):
- Declare War and Make Peace send the same kingdom decision the game's own
  Propose buttons send, so the kingdom votes and the server applies the result
  for everyone.
- War exhaustion runs on the server and every player's PC shows the server's
  numbers. Forced peace and Diplomacy's peace terms stay the server's call.
- Off everywhere: civil wars and rebel factions, kingdoms being wiped out by
  peace deals, "keep fief after siege", messengers and Return Fief.
- Greyed out on players' PCs, with the reason in the tooltip: Break Alliance,
  Non-Aggression Pact, Grant Fief, Donate Gold and Factions. Use the game's own
  Propose buttons and Kingdom > Fiefs > Gift instead; those go through the
  server.
- Diplomacy's background logic only runs on the server, so every player sees
  the same thing.
- The server answers Diplomacy pop-ups nobody can click: forced peace is
  accepted, AI peace offers to a player's kingdom are declined (propose peace
  with the button instead), AI pact offers are declined.

Still works: Diplomacy's smarter AI war/peace choices, its influence rules,
and its fixes for kingdoms without a ruler (run by the server).

Install (server and every player):
1. Diplomacy and its requirements (Harmony, ButterLib, UIExtenderEx, MCM).
2. Put the Diplomacy.CoopCompat folder in Modules.
3. Load order: Diplomacy.CoopCompat goes right after Diplomacy.
4. Everyone needs the same mods, versions and order, like any other coop mod.
   Diplomacy's MCM settings that matter are the server's.
