# DeinDish

Teilt euer Essen, nur zu zweit. DeinDish ist eine private Web-App (PWA) für genau zwei Personen, die an verschiedenen Orten wohnen und sich zeigen wollen, was sie gekocht oder gegessen haben. Eine KI (Google Gemini) erkennt das Gericht und schreibt ein Rezept zum Nachkochen dazu.

## Funktionen

- Paar-Verbindung per Einladungscode, danach geschlossen
- Gemeinsamer Feed mit Fotos, Reaktionen und Kommentaren
- KI-Rezept: Gericht, Beschreibung, Zutaten, Zubereitung
- Kochbuch: Gerichte merken und als „nachgekocht“ markieren
- Deutsch und Englisch umschaltbar
- Auf dem Handy installierbar, dunkles Design

## Stand

Version 0.1: Grundgerüst mit **Demo-Modus**. Alle Daten liegen nur lokal im Browser.
Als Nächstes folgen Supabase (Login, Datenbank, Fotos, Live-Sync) und die Gemini-Anbindung über eine Supabase Edge Function.

## Technik

- Vanilla JS (ES-Module), kein Build-Schritt
- GitHub Pages als Hosting
- Service Worker für Offline-Start

## Lokal starten

```bash
python3 -m http.server 8000
# dann http://localhost:8000 öffnen
```
