# Hoeve Beheer

De beheer-app van Hoeve Wetermans, draaiend in Home Assistant. Alle gegevens (taken,
bezetting, logboek, contacten, projecten, foto's, documenten en Tommy-exports) staan op
deze Pi in plaats van in Google Drive.

## Openen
Zijbalk → **Hoeve Beheer**. Werkt ook onderweg via de Home Assistant-app.
Iedere Home Assistant-gebruiker (ook zonder beheerdersrechten) kan de app openen.

## Instellingen
- **Anthropic API-sleutel**: nodig voor AI-tags op foto's. Blijft op de Pi.

## Schoonmaakrooster
Na een Tommy-import of "Maak schoonmaakrooster" gaat het rooster direct naar Home
Assistant (event `hoeve_beheer_rooster`). Er is geen webhook-adres nodig.

## Sensoren voor de widget
De eerstvolgende drie bezettingen staan als `sensor.volgende_bezetting_1` t/m `_3` in Home Assistant
(waarde `gasten|van|tot|personen`, of `geen`). Ze worden bijgewerkt bij het starten, na elke opslag van
de app-data en elk halfuur. Het zijn sensoren zonder register: ze verdwijnen bij een herstart van
Home Assistant tot de add-on ze opnieuw zet (maximaal een halfuur).

Twee of meer losse deelnemers met dezelfde data tellen als één reservering, met de titel van de
bijeenkomst: maandag t/m vrijdag "Tot rust kom midweek", vrijdag t/m zondag "Stilte weekend".
Personen is dan het aantal deelnemers. Een enkele naam (iemand die de hele Hoeve huurt) blijft staan.

## Logboek vanuit automatiseringen
Een regel toevoegen aan het logboek zonder de app te openen (alleen bereikbaar via Home Assistant):

    POST api/logboek
    {"werk": "📌 Besluit: ...", "note": "...", "datum": "2026-10-21", "uitv": "Diederik", "kosten": ""}

`werk` is verplicht; de rest is optioneel. Dezelfde regel (zelfde werk, datum en notitie) wordt
niet twee keer toegevoegd. `GET api/logboek` geeft de bestaande regels terug. In de app staat de
nieuwe regel na het volgende synchroniseren; de app overschrijft hem niet.

## Back-up
- Automatisch: de gegevens zitten in elke Home Assistant-back-up.
- Handmatig: in de app → Instellingen → **Download back-up** / **Back-up terugzetten**.
  Bij terugzetten blijven de vorige gegevens op de Pi bewaard als `drive.vorige`.
