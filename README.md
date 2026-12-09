# El meu entrenament — PWA

App de seguiment d'entrenament. Funciona sense connexió i es pot instal·lar
a la pantalla d'inici del mòbil.

## Desplegar a GitHub Pages

1. Crea un repositori nou (pot ser públic o privat amb Pages activat segons el teu pla).
2. Puja aquests fitxers a l'arrel del repositori:
   index.html · manifest.webmanifest · sw.js · icon-192.png · icon-512.png · icon-512-maskable.png
3. Settings → Pages → Source: *Deploy from a branch* → branch `main`, carpeta `/ (root)`.
4. Espera un minut i obre l'URL que et dona (https://<usuari>.github.io/<repo>/).

## Instal·lar al mòbil

- **iPhone (Safari)**: obre l'URL → botó Compartir → "Afegeix a la pantalla d'inici".
- **Android (Chrome)**: obre l'URL → menú ⋮ → "Instal·la l'aplicació".

## Dades

Es desen al propi telèfon (IndexedDB), incloses les fotos dels exercicis,
que es redimensionen a 720 px abans de guardar-se.

Fes còpia de tant en tant: ⚙ → "Exporta còpia" genera un .json amb tot
(rutina, registres, notes i imatges). "Importa còpia" el restaura.

## Actualitzar l'app

El service worker guarda una còpia en memòria cau. Quan canviïs el codi,
puja també `sw.js` amb la versió pujada (`entrenament-v1` → `entrenament-v2`)
perquè els telèfons agafin la versió nova.
