# Groepsdashboard babygroep (demo)

Indeling naar het bestaande ouderportaal (Aanwezigheidslijst, Fotoboek, Groepslogboek, Dagboek, Belangrijke kindgegevens), verbeterd met: rode naam + reden bij te lang geen eten/luier/slaap, een melding bovenaan op elk tabblad, planning met bezettingsnorm 1:3, eigen drempels per kind, ongedaan maken en registraties aanpassen of verwijderen.

Eén scherm voor invallers: wie heeft aandacht nodig? Rode naam + regel "Mist: ..." als er te lang niets is geregistreerd (fles/eten, luier, slaap). Oranje = bijna.

Alles in `index.html`, geen server nodig. Demo-data met verzonnen kinderen; tijden zijn relatief aan het moment van openen.

## Echte data later
Menu "Data laden..." leest een JSON-bestand:

```json
{ "children": [
  { "name": "Voornaam", "months": 6, "arrive": "2026-12-18T06:45:00", "note": "Allergie: ...", "status": "aanwezig", "arriveTime": "07:00", "leaveTime": "17:00", "allergy": "", "intervals": { "eat": 3, "dia": 3, "awake": 3 },
    "events": [ { "type": "fles", "time": "2026-12-18T08:10:00" },
                { "type": "luier", "time": "2026-12-18T09:00:00" },
                { "type": "slaap", "start": "2026-12-18T10:00:00", "end": "2026-12-18T10:45:00" } ] } ] }
```
`type`: fles, eten, luier of slaap. `end` leeg = slaapt nog. `status`: aanwezig, vertrokken of ziek. `intervals` (uren) zijn optioneel per kind; `detail` bij een registratie is optioneel (bijv. "180 cc"). `type` mag ook fruit, groente, drinken, tussendoor of lunch zijn.

## Privacy
Echte kindgegevens zijn persoonsgegevens (AVG). Zet het dashboard niet op GitHub Pages of een publieke site met echte data. Open het lokaal of host het intern na akkoord van de organisatie.
