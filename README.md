# BLOK 4: ECHO

Horror z pierwszej osoby. Czarnobyl, 1986. Sam albo w grupie do czterech osób, na Windows i Androidzie.

![Korytarz Bloku 4 w świetle latarki](zrzut.jpg)

## Pobierz

**[Najnowsza wersja](https://github.com/knapewno739-lgtm/blok4-echo/releases/latest)**

- **Windows:** pobierz `Blok4.exe` i uruchom. Niczego nie trzeba instalować. Plik nie ma płatnego podpisu wydawcy, więc Windows może pokazać ostrzeżenie: „Więcej informacji”, potem „Uruchom mimo to”.
- **Android 7.0 lub nowszy (64-bitowy):** pobierz `Blok4.apk`, otwórz go i pozwól na instalację.

Od wersji 1.7.0 gra sama pokazuje w menu, że jest nowa wersja.

## Co jest w grze

- Kampania: 4 akty, 22 misje i 13 miejsc na mapie strefy. Sam wybierasz, dokąd jechać najpierw. Dwa zakończenia.
- Baza z mieszkańcami, rozmowy z wyborem odpowiedzi i scenki z polskimi głosami.
- Pięć zadań pobocznych z nagrodami na resztę gry. Gra zapisuje się sama.
- Sześć potworów. Każdy poluje inaczej i na każdego działa inna przynęta.
- Miernik hałasu. Potwory słyszą kroki, a po włączeniu mikrofonu także twój prawdziwy głos.
- Kampania w grupie albo szybka ucieczka, przez internet i w sieci Wi-Fi, komputery i telefony razem.
- Ekipa do czterech towarzyszy sterowanych przez grę (komenda `team` w konsoli).
- Trzy role: Fizyk, Inżynier i Echo, czyli gracz sterujący potworem.
- Śledzenie promieni na kartach NVIDIA RTX.

Sterowanie i zasady: [INSTRUKCJA.txt](INSTRUKCJA.txt)

## Mikrofon a prywatność

Mikrofon jest domyślnie wyłączony. Gra sprawdza tylko, jak głośno jest w danej chwili. Niczego nie nagrywa, nie zapisuje i nie wysyła.

## Gra przez internet a prywatność

Gdy zakładasz grę w internecie, na publiczne serwery HiveMQ i EMQX trafia nazwa hosta, poziom i liczba graczy. Widzi je każdy, kto ma tę samą wersję gry. Adresy potrzebne do połączenia są zaszyfrowane, a sama rozgrywka idzie bezpośrednio między graczami. Internet w grze można wyłączyć w ustawieniach.

---

Gra korzysta z silnika Godot Engine. Licencje: [LICENCJE.txt](LICENCJE.txt)

Głosy postaci są syntetyczne: program [Piper](https://github.com/rhasspy/piper), polskie głosy darkman, gosia i mc_speech.
