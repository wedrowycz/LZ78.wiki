Program należy uruchomić z wiersza poleceń podając wymagane parametry.
Wywołanie ma postać : 
Lz78.exe -f <nazwa pliku wejściowego> -o [nazwa pliku wejściowego]   
<-c|-d> [-r0|1|2] [-h] [-v]
Gdzie :
-h wyświetla składnię wywołania niezależnie od wypełnionych parametrów.
-v (verbose) – powoduje wyświetlenie informacji rozszerzonej o procesie kodowania
-r0|1|2.. – parametr opcjonalny, oznacza metodę utrzymania słownika (domyślnie r0 – kasowanie słownika po przepełnieniu)
-c lub -d – oznacza zadanie c- kompresję , d- dekompresję, wywołanie obydwu jest błędem.
W przypadku gdy nazwy plików zawierają ścieżkę należy ująć je w cudzysłów np. „c:\moje pliki\plik.txt”
Po uruchomieniu program wyświetli informacje o wybranych parametrach, postępie kodowania lub dekodowania ewentualnie pomoc.

W przypadku błędnie podanej nazwy pliku wejściowego lub wyjściowego program wyświetli komunikat „brak pliku wejściowego”.
W przypadku błędnie podanej nazwy pliku wyjściowego program wyświetli komunikat : „brak możliwości zapisu do pliku <nazwa pliku>”
W przypadku próby dekompresji błędnego pliku lub podania błędnej metody możliwe jest albo uzyskanie niepoprawnego pliku pierwotnego oraz ewentualnie komunikat o błędzie :
Błąd nr 1 – błędna struktura , plik nie zakończył się prawidłowym elementem 
Błąd nr 2 – wybrana nieprawidłowa metoda lub błędny plik , niepoprawne odwołanie do słownika


