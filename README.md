# YouTube Playlist Manager

Aplicatie web statica pentru administrarea playlisturilor YouTube prin YouTube Data API v3 si Google OAuth.

## Publicare

Fisierul principal este index.html, in radacina repository-ului. Activeaza GitHub Pages din Settings → Pages → Build and deployment → Deploy from a branch, selecteaza main si /(root), apoi Save.

Adresa asteptata a aplicatiei:
https://rotaruemanuel26-afk.github.io/youtube-playlist-manager/

## Configurare Google Cloud

1. Creeaza un proiect in Google Cloud Console.
2. Activeaza YouTube Data API v3.
3. Creeaza o API key si restrictioneaz-o la YouTube Data API v3 si la referrerul site-ului.
4. Configureaza OAuth consent screen. Daca proiectul este in Testing, adauga contul Google la Test users.
5. Creeaza OAuth Client ID de tip Web application.
6. La Authorized JavaScript origins adauga exact: https://rotaruemanuel26-afk.github.io
7. Introdu Client ID si API key in aplicatie si apasa Salveaza local.
8. Conecteaza-te cu Google si aproba accesul YouTube.

Nu introduce parola Google sau Client Secret in aplicatie. Tokenul de acces ramane in memoria paginii. Cota API este limitata si cautarile consuma cota.

## Functionalitati

- Listare playlisturi
- Creare playlist cu vizibilitate privata, nelistata sau publica
- Cautare videoclipuri muzicale
- Adaugare manuala a videoclipului ales in playlist
- Cautari rapide pentru cele cinci piese de pornire

Nicio piesa nu este adaugata automat; verifica rezultatul inainte de adaugare.
