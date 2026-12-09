# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Una persona que entrena al gimnasio amb una rutina fixa de 5 dies. Fa servir l'app
al mòbil, instal·lada a la pantalla d'inici, **entre sèries**: amb pressa, una mà,
suada, amb llum de gimnàs. Edita ella mateixa la seva rutina (dies, exercicis, objectius).
La desenvolupadora (Marta) només manté el codi; no és la usuària.

## Product Purpose

Registrar cada sessió (sèries, reps, pes, sensació, nota) i, sobretot, **veure que
progressa**: comparar amb la setmana anterior i amb l'històric de cada exercici.
L'èxit és que cada sessió li digui, d'un cop d'ull, si ha pujat respecte a l'última vegada.

## Positioning

App personal, privada i sense comptes: totes les dades viuen al propi dispositiu.
Rutina pròpia editable, organitzada per setmanes (dilluns com a clau) i dies de rutina
(Dia 1…5), no per calendari estricte.

## Operating Context

- Ús principal: al gimnàs entre sèries, mòbil en vertical.
- També instal·lable a l'escriptori com a PWA.
- Rutina d'origen: Push · Pull · Mobilitat · Torso · Cames (24 exercicis).
- Sense connexió: ha de funcionar offline (service worker).

## Capabilities and Constraints

- Un sol `index.html`, HTML+CSS+JS en cru. Sense frameworks, build, CDN ni dependències.
- Dades a IndexedDB (`gym`/`kv`/`state`); model descrit a `CLAUDE.md`. No canviar-lo sense migració.
- Camps per exercici i setmana: sèries, reps, pes (strings), sensació (còmode/mig/dur), nota.
- Data real de la sessió editable; "Copia anterior"; històric per exercici.
- Il·lustracions SVG pròpies per exercici; foto pròpia opcional amb prioritat.
- Exportar/importar còpia JSON: prioritari, no es pot trencar.
- Desplegament: GitHub Pages; pujar versió de `sw.js` a cada canvi.
- Pendent: gràfica d'evolució, dia de descans, duplicar dia.

## Brand Commitments

- Interfície **en català**.
- Nom: "El meu entrenament" / "Entrenament".
- Cap compromís visual: llibertat total sobre l'aspecte (confirmat per la Marta, 2026-12-09).

## Evidence on Hand

Cap dada real de progrés per mostrar en dissenys: no inventar xifres en pantalles de demostració.

## Product Principles

1. El progrés és el protagonista: cada exercici ha de dir si pugem, igualem o baixem.
2. Registrar entre sèries amb el mínim de tocs i dits grossos.
3. Les dades són seves i viuen al seu telèfon; la còpia de seguretat no es pot amagar.
4. Llegible amb llum dura de gimnàs i a cop d'ull.
