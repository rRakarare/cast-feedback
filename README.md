# Cast · Feedback

Danke, dass du **Cast** testest! Hier sammeln wir alles, was dir beim Spielen auffällt: Fehler, Eindrücke und Ideen.

> [!TIP]
> **[➜ Neues Feedback schreiben](../../issues/new/choose)**
> Du brauchst nur einen (kostenlosen) GitHub-Account.

## Was gehört wohin?

| | Wann? | Beispiel |
|---|---|---|
| 🐞 **Bug** | Etwas ist kaputt, hängt oder sieht falsch aus | „Der Wolf steckt nach dem Sprung in der Säule fest“ |
| 💬 **Feedback** | Wie sich etwas anfühlt: zu schwer, zu leicht, unklar, toll | „Die Feuer-Nova trifft sich schwer, wenn Tiere rennen“ |
| 💡 **Idee** | Was du dir im Spiel wünschst | „Ein Zauber, mit dem man über Wasser läuft“ |
| 🤖 **KI-Bericht** | Deine KI hat das Feedback mit dir zusammen geschrieben | siehe [Mit deiner KI](#-mit-deiner-ki) |

## 🎮 Direkt aus dem Spiel

**Esc → Feedback geben …**

- **Bug melden / Feedback / Idee** öffnet das passende Formular im Browser. Dein System (Grafikkarte, Bildschirm, Ort, FPS …) ist **schon eingetragen**.
- **Screenshot speichern und zeigen** speichert ein Bild vom Moment, als du Esc gedrückt hast, ohne das Menü davor, und öffnet den Ordner. Einfach ins Formular ziehen.

## 🤖 Mit deiner KI

Keine Lust auf Formulare? Lass dich von deiner KI (ChatGPT, Claude, Gemini …) interviewen. Sie fragt nach, schreibt einen sauberen Bericht, und du fügst ihn nur noch ein.

1. Im Spiel **Esc → Feedback geben … → Prompt kopieren**. Der Prompt kennt das Spiel und enthält dein System.
2. In deiner KI einfügen und die Fragen beantworten.
3. Den fertigen Bericht ins Formular **[🤖 Bericht von deiner KI](../../issues/new?template=4-ki.yml)** einfügen und den Screenshot dazulegen.

<details>
<summary><b>Prompt zum Kopieren</b>, wenn du gerade nicht im Spiel bist</summary>

~~~text
Du hilfst mir, Feedback zum Spiel „Cast“ zu schreiben, das ich gerade teste. Der Entwickler liest es zusammen mit seinem KI-Assistenten, deshalb soll der Bericht klar, ehrlich und gut strukturiert sein.

## Über Cast
- Koop-Spiel: Man spielt einen Magier oder eine Magierin, die Kamera ist hinter der Figur.
- Zauber werden gesprochen: rechte Maustaste halten und den Spruch laut sagen. Die Spracherkennung läuft lokal auf dem PC. Linksklick ist der Grundangriff (Arkaner Bolzen) und braucht keinen Spruch.
- Sprüche: „Bombarda“ (Feuer-Nova), „Lumos Maxima“ (Stablicht), „Animalus“ (Frostwolf-Gestalt), „Bear Me“ (Fabelbär-Gestalt), „Relevé“ (Rückverwandlung).
- Tab öffnet das Zauberbuch. Dort bringt man jedem Spruch die eigenen Worte bei („Einprägung“) und kann ihn mit mehr Aufnahmen stärken („Vertiefung“).
- Als Wolf oder Bär hat man keinen Stab: Linksklick ist dann Sprung bzw. Prankenschlag, H wechselt die Steuerung.
- Orte zum Testen: Arena (Nacht, Säulenring) und Bergsee (Abend, See zum Schwimmen und Tauchen).
- Tiere: Frostwolf, Fabelbär, Wildschwein, Krokodil, Drachenviper. Im See Fische und Haie.
- Mehrspieler über Steam oder im lokalen Netz, mit Voice-Chat, den man dort hört, wo die anderen stehen.
- Es ist eine frühe Testversion: Vieles ist bewusst noch einfach.

## So gehst du vor
1. Frag mich zuerst, was ich loswerden will. Stell mir dann kurze Rückfragen, immer nur eine pro Nachricht, bis du das Wichtige weißt. Meistens reichen 3 bis 5 Fragen.
   - Bei einem Fehler: Was genau ist passiert? Was habe ich kurz davor gemacht? Passiert es wieder? Was hätte ich erwartet?
   - Bei der Spracherkennung: Welchen Spruch wollte ich sprechen, und was ist stattdessen passiert (nichts, falscher Zauber, zu spät)? War es laut um mich herum? Hatte ich den Spruch im Zauberbuch eingeprägt?
   - Bei einem Eindruck: Was genau fühlt sich gut oder schlecht an, und in welcher Situation?
   - Bei einer Idee: Wie stelle ich sie mir im Spiel vor, und warum wäre sie cool?
   - Frag auch kurz nach meinem System (Windows/Mac, Grafikkarte), wenn es um Grafik, Ruckeln oder Abstürze geht.
2. Erfinde nichts dazu und schmück nichts aus. Was ich nicht weiß, lässt du weg oder schreibst „unbekannt“.
3. Mehrere Themen? Dann schreib getrennte Berichte, einen pro Thema.
4. Wenn ein Screenshot oder Video helfen würde, sag es mir.
5. Zum Schluss gibst du jeden Bericht in einem eigenen Codeblock aus, genau in diesem Format:

Titel: <kurz und konkret, höchstens 70 Zeichen>
Art: <Bug | Feedback | Idee>
Bereich: <Zauber & Spracherkennung | Zauberbuch | Verwandlung | Steuerung & Kamera | Tiere & Kämpfe | Welt & Grafik | Sound & Voice-Chat | Mehrspieler | Absturz / Start | Sonstiges>

## Zusammenfassung
<2 bis 3 Sätze>

## Details
<Was passiert ist, wie es sich anfühlt oder die Idee. Bei Bugs: die Schritte als nummerierte Liste, was ich erwartet hätte, wie oft es passiert.>

## O-Ton
<Die wichtigsten Sätze von mir wörtlich, als Zitat>

## System
<was du über mein System weißt, sonst „unbekannt“>

6. Sag mir danach: Öffne https://github.com/rRakarare/cast-feedback/issues/new?template=4-ki.yml, setz den Titel ins Feld „Titel“ und den Rest des Codeblocks ins Feld „Bericht“.
~~~

</details>

## So hilft dein Bericht am meisten

- **Ein Thema pro Eintrag.** Drei Bugs lieber als drei Einträge, dann kann jeder einzeln erledigt werden.
- **Screenshot oder Video** sagen oft mehr als ein Absatz. Einfach ins Textfeld ziehen.
- **Bei Bugs:** Was hast du gemacht, kurz bevor es passiert ist? Passiert es wieder, wenn du es nochmal machst?
- **Spracherkennung:** Sag dazu, welchen Zauber du sprechen wolltest und was stattdessen passiert ist.
- Schau kurz in die [offenen Einträge](../../issues), ob es das schon gibt. Dann reicht ein 👍 oder ein Kommentar.

## Was danach passiert

| Label | Bedeutung |
|---|---|
| `neu` | Noch nicht angeschaut |
| `angesehen` | Gelesen, wird besprochen |
| `übernommen` | Ist in die Planung fürs Spiel gewandert |
| `rückfrage` | Wir brauchen noch etwas von dir |

Ist ein Eintrag geschlossen, ist er erledigt (oder wird bewusst nicht umgesetzt, dann steht der Grund dabei).

> [!NOTE]
> Dieses Repo ist **öffentlich**: Alles, was du hier schreibst oder hochlädst, kann jeder lesen. Bitte keine privaten Daten.
> Der Code des Spiels liegt nicht hier.
