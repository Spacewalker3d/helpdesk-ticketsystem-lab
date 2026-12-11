# Helpdesk-Ticketsystem Lab (osTicket)

Selbst aufgesetztes Ticketsystem, um den Ablauf im IT-Support von der Anfrage bis zur Lösung praktisch zu üben.

## Ziel
- Verstehen, wie ein Ticketsystem im IT-Support funktioniert- Tickets erfassen, priorisieren, bearbeiten und eskalieren
- Eigene Lösungen dokumentieren

## Umgebung
| Komponente | Details |
|---|---|
| Host | [Windows 11 , version 25H2] |
| Virtualisierung | [Wsl 2] |
| Linux-Umgebung | [Ubuntu 24.04.1 LTS] |
| Ticketsystem | osTicket (Installation folgt) |


## Probleme und Lösungen

### 1. GitHub-Login: "Password authentication is not supported"
- **Problem:** Beim `git push` wurde mein Passwort abgelehnt.
- **Lösung:** Personal Access Token erstellt und als Passwort benutzt.

### 2. GitHub-Fehler 403 beim Push
- **Problem:** Der Login klappte, aber der Push wurde abgelehnt.
- **Ursache:** Das Token hatte keine Rechte ("public access").
- **Lösung:** Nur den Scope `repo` aktiviert.

### 3. PHP 8.5 passt nicht zu osTicket
- **Problem:** Auf meinem ersten Ubuntu lief PHP 8.5.4, osTicket 1.18.4 unterstützt nur PHP 8.2 bis 8.4.
- **Lösung:** Zweites WSL-Ubuntu 24.04 LTS mit PHP 8.3 aufgesetzt.

### Apache-default-page
![Apache Startseite](screenshots/01-apache-default-page.png)
![Screenshot 2](screenshots/02-NAME.png)
![Screenshot 3](screenshots/03-NAME.png)

## Bearbeitete Tickets

| # | Problem | Priorität | Ergebnis |
|---|---|---|---|
| 1 | Drucker druckt nicht | Normal | Gelöst und geschlossen |

 ## Ticket-Szenarien : Drucker funktioniert nicht 
<img width="1276" height="1017" alt="osTicketsystem" src="https://github.com/user-attachments/assets/977f005d-03d8-4a63-88ad-2a8b3cd0c718" />

## Geschlossenes Ticket
<img width="1276" height="1011" alt="osTicketsystem2" src="https://github.com/user-attachments/assets/fde4585f-7d2c-4628-a810-d40cb5585abb" />

**Was ich hier gelernt habe** : Prioritäten und Zuweisungen

## Status
In Arbeit
