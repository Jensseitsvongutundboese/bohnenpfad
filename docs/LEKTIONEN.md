# Lektionen

## Übersicht
| Kapitel | 5 Lektionen |
| --- | --- |
| 1. Schmecken | Säure; Süße; Bitterkeit; Körper; Aromen |
| 2. Die Bohne | Kaffeekirsche; Arabica und Robusta; Sorten; Kaffeegürtel und Länder; Aufbereitung |
| 3. Röstung | Was beim Rösten passiert; Hell bis dunkel; Frische; Entkoffeinierung; Röstfehler |
| 4. Zubereitung | Extraktion; Mahlgrad; Verhältnis; Methoden; Sauer oder bitter? |
| 5. Im Café | Espresso und Verwandte; Milchgetränke; Filter und Americano; Kaltes; Spezialitäten aus aller Welt |
| 6. Einkauf | Packung lesen; Röstdatum; Siegel und fairer Handel; Preis; Aufbewahren |

## Aufbau einer Lektion
Wie in Kenner: `{id, ch, title, sub, flex, cards:[...]}`. Genau 5 Karten, mindestens 3 verschiedene Typen, die letzte ist eine Alltagsfrage mit `tag:"Im Laden"` oder `tag:"Im Café"`.

## Kartentypen (Beispiele in reference/kenner.html)
| Typ | Felder |
| --- | --- |
| `info` | `kicker, title, body, vis` |
| `choice` | `q, opts, a, why` (optional `tag, vis`) |
| `match` | `q, pairs, why` |
| `order` | `q, items` (in richtiger Reihenfolge), `why` |
| `bucket` | `q, buckets, items:[[text, index]], why` |
| `dials` | `q, dials:[{label, t}], why` |
| `explore` | `kind, q, prompt` |
| `hotspot` | `map, regions, ans, q, hint, why` |
| `lab` | `kind` |

## Beispiel
```js
{id:"l1",ch:"c1",title:"Säure: die Frische",sub:"Warum Kaffee fruchtig sein kann",
 flex:"Säure gilt bei gutem Filterkaffee oft als Qualität, nicht als Fehler.",
 cards:[
 {t:"info",kicker:"Gefühl",title:"Biss in den Apfel",body:"<p>Läuft dir nach dem Schluck das Wasser im Mund zusammen? Das ist Säure.</p>"},
 {t:"choice",q:"Welches Land ist für fruchtige, säurebetonte Kaffees bekannt?",opts:["Kenia","Brasilien","Indonesien"],a:0,why:"Kenia schmeckt oft nach Johannisbeere oder Grapefruit."},
 {t:"match",q:"Ordne die Aufbereitung zu.",pairs:[["Gewaschen","klar, säurebetont"],["Natural","fruchtig, voll"]],why:"Das sind Tendenzen."},
 {t:"order",q:"Von wenig zu viel Säure (typisch).",items:["Dunkle Röstung","Mittlere Röstung","Helle Röstung"],why:"Langes Rösten baut Säure ab."},
 {t:"choice",tag:"Im Café",q:"Du magst wenig Säure. Was nimmst du?",opts:["Dunkler Brasilien-Kaffee","Heller Kenia-Filter"],a:0,why:"Brasilien und dunkle Röstung sind meist säurearm."}
 ]}
```
