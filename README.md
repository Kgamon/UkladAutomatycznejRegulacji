# Symulator Układu Automatycznej Regulacji 

## Opis Projektu
Aplikacja okienkowa służąca do symulacji i analizy układów automatycznej regulacji. Projekt został zrealizowany w języku C++ z wykorzystaniem frameworka Qt. Narzędzie to pozwala na modelowanie obiektów dynamicznych, testowanie regulatorów PID oraz interaktywne rysowanie wykresów sygnałów w czasie rzeczywistym.

## Główne funkcjonalności
* **Modelowanie ARX:** Symulacja obiektów dyskretnych z wykorzystaniem parametrycznego modelu ARX.
* **Regulator PID:** Klasyczny algorytm regulacji proporcjonalno-całkująco-różniczkującej służący do sterowania badanym obiektem.
* **Generator Sygnałów:** Narzędzie do generowania sygnałów testowych, niezbędnych do badania odpowiedzi układu.
* **Zaawansowana Wizualizacja:** Rysowanie interaktywnych wykresów w czasie rzeczywistym dzięki integracji z biblioteką QCustomPlot.
* **Komunikacja Sieciowa:** Zaimplementowana obsługa sieci pozwalająca na przesyłanie i odbiór danych regulacyjnych w architekturze klient/serwer.

## Wykorzystane Technologie
* **Język:** C++
* **Biblioteka GUI i Sieci:** Qt Framework
* **Zależności zewnętrzne:** QCustomPlot

## Instrukcja kompilacji i uruchomienia
1. Sklonuj repozytorium.
2. Otwórz plik konfiguracyjny `ProjektGUI.pro` za pomocą środowiska **Qt Creator**.
3. Skonfiguruj projekt dla wybranego zestawu narzędzi (np. kompilatora MinGW lub MSVC).
4. Skompiluj projekt.
5. Uruchom wygenerowany plik z poziomu Qt Creatora.
