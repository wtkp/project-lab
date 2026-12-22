# Project Lab — v1.0

Pierwszy projekt: renowacja drewnianego rowerka biegowego.

## Publikacja
1. Utwórz osobne publiczne repozytorium GitHub, np. project-lab.
2. Umieść wszystkie pliki z tego folderu w katalogu głównym gałęzi main.
3. W ustawieniach repozytorium wybierz Pages, publikowanie z gałęzi main, katalog / (root).
4. Po udanej publikacji otwórz adres Pages wyświetlony w ustawieniach. Na Androidzie wybierz instalację lub dodanie do ekranu głównego w Chrome.
5. Pierwsze otwarcie online przygotowuje instalację i działanie offline.

Dane użytkownika, w tym zdjęcia, zostają w lokalnej pamięci przeglądarki; nie są wysyłane do GitHuba. Kopia zapasowa JSON obejmuje cały projekt i zdjęcia (zmniejszone). Nie publikuj kopii JSON ani rodzinnych zdjęć w publicznym repozytorium. Zachowaj oryginalne fotografie osobno.

## Lokalne uruchomienie
Uruchom w katalogu repozytorium polecenie `python -m http.server 8000` i otwórz http://localhost:8000. Otwarcie samego index.html może pokazać aplikację, ale bez działającej instalacji/service workera.

## Rozwój
- project.js: treść projektu, instrukcje i checklisty (interfejs jest przygotowany na renderowanie etapów z danych; obecnie aktywny jest jeden projekt).
- app.js: UI, stan, dziennik, zdjęcia, zakupy i kopie zapasowe.
- manifest.webmanifest oraz sw.js: mechanizmy PWA.
- Po zmianie zasobów podnieś wersję CACHE w sw.js, aby zaktualizować pamięć offline.
