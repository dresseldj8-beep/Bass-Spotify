# Freiburg Bass Music

Moderne, responsive Musik-Webseite mit Spotify-Anmeldung (OAuth 2.0 Authorization Code Flow mit PKCE), Spotify-Suche und offizieller Spotify-Einbettung.

## Lokal testen
Starte im Projektordner einen lokalen HTTP-Server:

```bash
python -m http.server 8000
```

Öffne anschließend http://localhost:8000.

## Spotify einrichten
1. Unter https://developer.spotify.com/dashboard eine Spotify-App anlegen.
2. Die Client ID kopieren. Ein Client Secret wird **nicht** benötigt und darf nicht in diese Webseite eingefügt werden.
3. Unter Redirect URIs exakt diese URL eintragen: `https://dresseldj8-beep.github.io/Bass-Spotify/`
4. Für lokale Tests zusätzlich `http://localhost:8000/` eintragen.
5. Speichern und auf der Website auf „Spotify verbinden“ klicken. Die Client ID wird lokal im Browser gespeichert.
6. Mit Spotify anmelden und Zugriff bestätigen.

Die Anmeldung nutzt PKCE; das Zugriffstoken bleibt in der aktuellen Browser-Sitzung. Bei Fehlern Redirect URI und Client ID prüfen. Spotify kann API-Zugriffe und Funktionen abhängig vom Developer-Konto und den aktuellen Plattformregeln einschränken.

## GitHub Pages
Der Workflow unter `.github/workflows/pages.yml` veröffentlicht den Inhalt automatisch bei Push auf `main`. Einmalig unter **Settings → Pages → Build and deployment → Source** „GitHub Actions“ auswählen.

## Wichtige Grenzen
- Audio wird nicht aus Spotify-Streams extrahiert oder verändert. Tracks laufen über den offiziellen Spotify-Embed-Player.
- Der Bass-Visualisierer ist eine Animation und kein echter Equalizer oder Bass-Boost.
- Spotify-Login und Suche benötigen Internetverbindung sowie eine gültige Client ID.
- Es wird kein Spotify Client Secret im Frontend verwendet.
