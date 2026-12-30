Meine erste PWA

Dateien:
- index.html: Oberfläche und Funktionen
- manifest.webmanifest: Name, Darstellung und App-Symbole
- sw.js: Offline-Cache (Service Worker)
- icons/: App-Symbole

Veröffentlichung über GitHub + Cloudflare Pages:
1. Neues GitHub-Repository anlegen.
2. Alle Dateien und den Ordner icons aus diesem Paket in das Hauptverzeichnis (Root) des Repositorys hochladen.
3. In Cloudflare Pages "Create a project" > "Connect to Git" wählen.
4. GitHub verbinden und das Repository auswählen.
5. Framework preset: None; Build command leer lassen; Build output directory: / (Root) bzw. leer lassen, falls Cloudflare dies anbietet.
6. Deploy starten.

Wichtig: Die Anwendung benötigt HTTPS. Cloudflare Pages stellt HTTPS automatisch bereit.
Die Aufgaben und Notizen werden nur lokal im Browser dieses Geräts gespeichert; es gibt keine Synchronisierung zwischen Geräten.
