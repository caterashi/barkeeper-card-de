![Icon](https://raw.githubusercontent.com/caterashi/barkeeper-card-de/main/brand/icon.png)

# Barkeeper Card (Deutsch)

Eine Dashboard-Karte für Home Assistant und deine Hausbar. Du trägst ein, welche Flaschen du hast, und siehst, welche Cocktails du sofort mixen kannst, wo nur eine Zutat fehlt und was sich zu kaufen lohnt.

> Diese Karte ist auf **Deutsch**. 🇬🇧 English version: [barkeeper-card](https://github.com/caterashi/barkeeper-card)

![Barkeeper Card](docs/bar.jpg)

## Funktionen

- 670 Drinks mit Foto, Zutaten, Mengen und Zubereitung, 59 davon ohne Alkohol
- Bereiche: *Kann ich mixen*, *Fehlt 1*, *Alle*, Favoriten
- Filter nach Geschmack: sauer, süß, bitter, cremig, fruchtig, prickelnd, heiß, leicht, stark
- Zeigt ungefähr, wie stark ein Drink ist, geschätzt aus den Mengen
- Schlägt Ersatz aus deinen Flaschen vor, zum Beispiel Triple Sec statt Cointreau
- Flasche leer? Ein Tippen setzt sie auf die Einkaufsliste
- Filter nach Spirituose, Suche nach Name oder Zutat, Zufallsdrink
- *Was kaufen?* rechnet aus, welche Einkäufe die meisten neuen Cocktails bringen
- Fehlende Zutaten kommen mit einem Tippen auf die Einkaufsliste
- Deko verhindert nie einen Cocktail
- Mengen für 1 bis 4 Drinks
- Schritt für Schritt mixen: ein großer Schritt nach dem anderen mit Menge und Timer fürs Shaken und Rühren; der Bildschirm bleibt an, wenn der Browser das erlaubt
- Favoriten, Sterne und eigene Notizen
- Eigene Rezepte aus einer JSON-Datei

## Installation

### Home Assistant Marketplace (ab 2026.11)

1. Unter **Einstellungen > Marketplace** ein eigenes Repository hinzufügen:
   `https://github.com/caterashi/barkeeper-card-de`, Typ **Dashboard**.
2. **Barkeeper Card (Deutsch)** öffnen und herunterladen.
3. Browser neu laden.

In älteren Versionen geht es genauso in HACS. Installiere nur eine der beiden Karten, die deutsche oder die englische: Beide heißen `custom:barkeeper-card`.

### Von Hand

`dist/barkeeper-card-de.js` nach `config/www/` kopieren und `/local/barkeeper-card-de.js` als Dashboard-Ressource vom Typ *JavaScript-Modul* eintragen.

## Einrichten

1. Eine To-do-Liste für deine Flaschen anlegen (Seitenleiste **To-do-Listen > Liste erstellen**), zum Beispiel `Bar`. Sie heißt dann `todo.bar`.
2. Die Karte zu einem Dashboard hinzufügen. Am besten sieht sie in einer Ansicht vom Typ **Panel (eine Karte)** aus.

```yaml
type: custom:barkeeper-card
bottles: todo.bar
shopping_list: todo.shopping_list
```

3. Auf **Meine Flaschen** tippen und eintragen, was du zu Hause hast. Eis, Wasser, Zucker, Salz und Sodawasser gelten immer als vorhanden.

## Optionen

| Option | Standard | Bedeutung |
| --- | --- | --- |
| `bottles` | `todo.bar` | To-do-Liste mit deinen Flaschen |
| `shopping_list` | `todo.shopping_list` | Liste für fehlende Zutaten |
| `favorites` | – | To-do-Liste für Favoriten und Sterne, gemeinsam für alle Geräte. Ohne sie bleiben sie im Browser |
| `recipes` | – | Adresse einer JSON-Datei mit eigenen Rezepten, z. B. `/local/meine-cocktails.json` |
| `builtin` | `true` | Mitgelieferte Rezepte zeigen |
| `photos` | `true` | Fotos von images.unsplash.com laden. Mit `false` oder ohne Internet zeichnet die Karte das Glas selbst |
| `title` | `Bar` | Überschrift |
| `transparent` | `false` | Kein eigener Hintergrund, für Dashboards mit dunklem Hintergrundbild |
| `unit` | `cl` | Mengen in `cl` oder `ml` anzeigen |
| `height` | ganze Ansicht | CSS-Höhe, z. B. `700px` |

## Eigene Rezepte

Die Datei ist eine Liste. Pflicht sind nur `n` und `ing`. Ein Rezept mit dem Namen eines mitgelieferten ersetzt dieses.

```json
[
  {
    "n": "Mein Spritz",
    "ing": [["Aperol", "6 cl"], ["Prosecco", "9 cl"], ["Orange", "1 Scheibe"]],
    "de": "Alles auf Eis in ein Weinglas geben.",
    "glas": "Wine glass",
    "alc": "Alcoholic",
    "img": "/local/mein-spritz.jpg",
    "farbe": "#f2702a"
  }
]
```

`alc` ist `Alcoholic` oder `Non alcoholic`. In `de` steht die Zubereitung.

## Entwicklung

Der Quelltext beider Karten liegt in [barkeeper-card](https://github.com/caterashi/barkeeper-card). Die Datei hier entsteht dort mit `node build.mjs de ../barkeeper-card-de`. Fehler und Wünsche bitte auch dort melden.

## Quellen

- Fotos: [Unsplash](https://unsplash.com), direkt von dort geladen, unter der [Unsplash-Lizenz](https://unsplash.com/license). Sie sind nach Drink, Glas und Farbe ausgesucht und zeigen nicht immer genau den Drink.
- Namen und Zutatenlisten von 441 Drinks stammen aus [TheCocktailDB](https://www.thecocktaildb.com). Die Zubereitungen und die anderen 229 Rezepte sind für diese Karte geschrieben.

Der Code steht unter der [MIT-Lizenz](LICENSE). Bitte genieße verantwortungsvoll.
