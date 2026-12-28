# Gestiune-Stoc-Electronica
# Gestiune-Stoc-Electronica

Aplicație desktop (proiectare UI/UX și documentație tehnică) pentru **gestiunea stocurilor unui magazin de electronică**, orientată spre administrarea produselor, filtrarea pe categorii și înregistrarea recepțiilor de marfă.

## Prototip interactiv Figma
- **Link prototip:** `https://www.figma.com/proto/<FILE_ID>/Gestiune-Stoc-Electronica`
- **Ecrane incluse:**
  1. Ecran principal cu tabel produse, căutare și filtrare pe categorii.
  2. Fereastră modală pentru adăugarea unui produs nou.
  3. Fereastră/modal pentru recepția mărfii și actualizarea stocului.
- **Export local:** [`prototype/prototip-gestiune-stoc.pdf`](prototype/prototip-gestiune-stoc.pdf)

## Arhitectura aplicației
- **Strat de prezentare (Desktop UI):** interfață tabelară cu filtre categoriale și modale dedicate operațiilor critice.
- **Strat de logică / control:** validarea intrărilor (SKU, cantități pozitive, prag minim), calculul diferenței de stoc și coordonarea tranzacțiilor.
- **Strat de persistență (Baza de date):** tabele pentru `produse`, `categorii`, `furnizori` și `receptii`, cu actualizare tranzacțională a stocului.

## Diagrama UML de secvență
Fluxul de recepție a mărfii între **Gestionar**, **Sistem** și **Baza de date** este disponibil în [`diagrams/sequence-receptie-stoc.mmd`](diagrams/sequence-receptie-stoc.mmd).

## Registrul riscurilor
| ID | Risc | Probabilitate | Impact | Măsuri de prevenire |
| :--- | :--- | :---: | :---: | :--- |
| R1 | Cantități negative / SKU duplicat | Medie | Ridicat | Validare UI + constrângeri `UNIQUE` și `CHECK` |
| R2 | Dezechilibru stoc la erori de rețea/DB | Scăzută | Foarte ridicat | Tranzacții atomice (`BEGIN / COMMIT / ROLLBACK`) |
| R3 | Link-uri lipsă în prototipul Figma | Medie | Mediu | Verificare completă în *Present mode* înainte de export |
| R4 | Commit-uri neorganizate în Git | Medie | Scăzut | `.gitignore` + commit-uri atomice per artefact |

## Structura repository-ului
- `diagrams/` — diagrame UML (secvență / flux).
- `docs/` — documentație complementară și registrul riscurilor.
- `prototype/` — export PDF/PNG al ecranelor din Figma.
