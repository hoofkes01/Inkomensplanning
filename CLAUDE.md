# Regels voor dit project (Inkomensplanning)

## App-versie (index.html) — bij ELKE wijziging aan index.html
1. Lees eerst de echte tijd: `TZ=Europe/Amsterdam date '+%d-%m-%Y · %H:%M'`. Verzin of schat de tijd nooit.
2. Zet die waarde in de regel `"App-versie ", "dd-mm-jjjj · hh:mm"` in index.html (staat op één plek).
3. Controleer na het pushen op `origin/main` dat het nummer klopt:
   `git show origin/main:index.html | grep -o 'App-versie ", "[^"]*"'`
4. Meld het nieuwe versienummer aan de gebruiker.

## Overig
- Portefeuille-wijzigingen alleen via het tabblad Vermogen.
- De dagelijkse marktupdate wijzigt alleen markt.json, niet index.html.
