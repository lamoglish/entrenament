---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Pantalla principal de l'app (index.html)

Mode: Operate. Usuària entre sèries al gimnàs, mòbil vertical, una mà, llum dura.
Tasca: registrar sèries/reps/pes/sensació/nota per exercici i veure si puja respecte l'anterior.
Constraints: un sol fitxer, sense CDN ni fonts web, català, offline, model de dades intacte.

## Direction contract

THESIS: Cada exercici és un dorsal de cursa: el pes és el número gran i la setmana passada és la pestanya perforada de sota amb ↑/=/↓. Refusa la llista de targetes fosques amb accent neó de la categoria.

OWN-WORLD: Fons gris asfalt clar (#e9e8e2), dorsals de Tyvek blanc trencat (#f8f7f2) amb dos forats d'imperdible, tinta negra (#111214). Capçalera = franja taronja de dorsal (#ff4b1f) a tota amplada amb filets negres de 2px. Blau (#1d5bd8) només per a pujades; vermell (#d6331f) només per a baixades. Xifres condensades tabulars (DIN Condensed / Bahnschrift / Roboto Condensed). Radis petits (6px), sense ombres difuses.

STORY: Obre l'app, veu el dia i els dorsals; escriu reps i kg; la pestanya diu a l'instant si ha pujat. Toca la pestanya per veure l'històric i la gràfica.

FIRST VIEWPORT: Franja taronja: setmana amb ‹ ›, nom del dia en xifres condensades de 44px, focus, pestanyes 1–5 + ⚙ com a segments negres. A sota "Fet el" i "Copia anterior", i dorsals: banda (dibuix 40px, nom, objectiu), graella SÈR/REP/KG (KG 60px), sensació, pestanya perforada amb anterior i delta.

FORM: Dorsal de cursa (Tyvek + franja d'esdeveniment), posició 5 de 7 a la llista pròpia; seed: 35c25df68c95dff9. Signature move: la pestanya perforada amb el delta que s'encén en blau.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
