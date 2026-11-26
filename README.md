# ⚡ Helpdesk Diagnostic PowerShell Toolkit

## 🎯 Objectif du projet
Recueil de scripts **PowerShell** conçus pour accélérer le diagnostic et la résolution d'incidents de **Niveau 1 et Niveau 2** sur les postes clients Windows 10 et Windows 11.

Plutôt que d'enchaîner des manipulations manuelles lors d'une prise en main à distance, ces scripts collectent les informations essentielles en quelques secondes et génèrent un rapport directement exploitable dans un ticket **GLPI / ServiceNow / Jira**.

---

## 🧰 Scripts inclus

| Script | Rôle opérationnel | Cas d'usage Support N1/N2 |
| :--- | :--- | :--- |
| [`src/Invoke-PCQuickDiag.ps1`](src/Invoke-PCQuickDiag.ps1) | Bilan de santé complet du poste (OS, uptime, CPU, RAM, espace disque libre, processus les plus gourmands). | Ticket *"Mon PC est très lent ce matin"* |
| [`src/Test-NetworkHealth.ps1`](src/Test-NetworkHealth.ps1) | Vérification des cartes réseau, IP/DHCP, ping passerelle, résolution DNS interne/externe et option de `ipconfig /flushdns`. | Ticket *"Je n'ai plus accès à Internet / au lecteur réseau"* |
| [`src/Reset-PrintSpooler.ps1`](src/Reset-PrintSpooler.ps1) | Arrêt du service `Spooler`, purge sécurisée des fichiers bloqués dans `C:\Windows\System32\spool\PRINTERS`, redémarrage et test. | Ticket *"Mon impression reste bloquée dans la file d'attente"* |
| [`src/Get-InstalledAppsAudit.ps1`](src/Get-InstalledAppsAudit.ps1) | Liste des applications installées et extraction des 15 dernières erreurs critiques du journal d'événements Windows (`Application` & `System`). | Ticket *"Mon logiciel plante au démarrage"* |

---

## 📂 Structure du dépôt

- [`src/`](src/) : Scripts PowerShell commentés, structurés et prêts à l'emploi.
- [`sample-outputs/rapport-diagnostic-exemple.txt`](sample-outputs/rapport-diagnostic-exemple.txt) : Exemple réel de rapport texte généré par l'outil pour archivage dans le ticket d'incident.
- [`docs/guide-execution.md`](docs/guide-execution.md) : Bonnes pratiques d'exécution (droits standard vs administrateur, `ExecutionPolicy Bypass`).
