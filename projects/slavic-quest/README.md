# Slavic Quest — jak dodawać zdjęcia

Folder `assets/` jest podzielony na kategorie (etapy strony):
koncept, modele, tekstury, postacie, swiat, klimat, ui, proces, wideo.

1. Wrzuć plik (najlepiej JPG, szerokość ok. 900–1200 px) do właściwego folderu, np. `assets/tekstury/mur.jpg`.
2. Otwórz `content.js` i dopisz wiersz w `g:[...]` odpowiedniego etapu:
   `["assets/tekstury/mur.jpg","Podpis pod zdjęciem"]`
3. Film: `["video","assets/wideo/film.mp4","Podpis"]` (najlepiej MP4 H.264, kilka MB).
4. `git add . && git commit -m "nowe zdjecia" && git push`
