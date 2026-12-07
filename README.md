# Gestiune-Biblioteca-Desktop (BiblioDesk)

Aplicație desktop pentru gestionarea unei biblioteci. Permite evidența cărților, căutarea rapidă în catalog și înregistrarea împrumuturilor și retururilor.

## 1. Prototip Figma
* **Link prototip interactiv:** [Vezi prototipul în Figma](https://www.figma.com/proto/FUdIayrC22MmFCccLw3mq4/Gestiune-Biblioteca-Desktop?node-id=1-2&p=f&viewport=125%2C275%2C0.51&t=6Nt8dJViIL9XfmLJ-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=1%3A2&page-id=0%3A1)
* **Ecrane realizate:**
  * `Catalog_Principal` – lista cărților, căutare și filtre.
  * `Model_Carte_Noua` – fereastră pentru adăugarea unei cărți noi.
  * `Imprumut_Retur` – fereastră pentru împrumut și retur.

## 2. Diagrama UML (Use Case)

![Diagrama UML Use Case](diagrams/UML.png)

## 3. Arhitectura modulară

Aplicația este împărțită în 3 părți separate:

```text
[ Interfața Grafică (UI) ]  --->  Ecranele aplicației (Catalog, Carte nouă, Împrumut/Retur)
           |
           v
[ Logica Aplicației ]       --->  Verifică stocul, codul ISBN și schimbă statusul cărții
           |
           v
[ Stratul de Date ]         --->  Salvează și citește datele din baza de date
