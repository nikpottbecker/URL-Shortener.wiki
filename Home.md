# Wiki: URL-Shortener von querf.de

Willkommen im Wiki des **URL-Shorteners von querf.de**! Hier findest du alles, was du über den Dienst wissen musst.

## Inhaltsverzeichnis

1. [Über den URL-Shortener](#über-den-url-shortener)
2. [Wie man den URL-Shortener nutzt](#wie-man-den-url-shortener-nutzt)
3. [API-Dokumentation](#api-dokumentation)
4. [FAQ](#faq)
5. [Beitragen](#beitragen)
6. [Lizenz](#lizenz)

---

## Über den URL-Shortener

Der **URL-Shortener von querf.de** ist ein Dienst, mit dem du lange URLs in kurze, leicht zu merkende Links umwandeln kannst. Diese Kurz-URLs sind praktisch, um Links auf sozialen Medien zu teilen, in Nachrichten zu versenden oder einfach nur zu speichern.

Mit **querf.de** kannst du:
- Lange URLs schnell kürzen.
- Benutzerspezifische Kürzel erstellen.
- Den Traffic deiner Kurz-URLs überwachen.

---

## Wie man den URL-Shortener nutzt

### Schritt 1: Besuch der Website
Gehe einfach auf [https://querf.de](https://querf.de), um den URL-Shortener zu nutzen.

### Schritt 2: URL eingeben
Gib die lange URL, die du kürzen möchtest, in das dafür vorgesehene Eingabefeld ein.

### Schritt 3: URL kürzen
Klicke auf "Kürzen". Deine kurze URL wird sofort angezeigt und kann verwendet werden.

### Beispiel
Lange URL:  
`https://www.example.com/long-url-example`

Kürzere URL:  
`https://querf.de/abcd1234`

---

## API-Dokumentation

Der **URL-Shortener von querf.de** stellt eine API zur Verfügung, mit der du URLs programmgesteuert kürzen kannst.

### API-Endpoint

- **POST** `/api/shorten`  
  Kürzt eine URL und gibt die kurze URL zurück.

#### Beispiel-Anfrage:

```bash
curl -X POST -d "url=https://www.beispiel.com" https://querf.de/api/shorten
