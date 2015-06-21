### Przykład automatyzacji przetwarzania danych

Załóżmy, że mamy dużo, dużo plików do przetworzenia i bardzo nie chce nam się robić tego ręcznie. Programowanie przychodzi z pomocą! W każdym języku programowania spotkamy konstrukt nazywany pętlą. Pętla `for` pozwala wielokrotnie powtarzać pewne instrukcje zmieniając tylko jakiś jeden parametr. W naszym wypadku tym parametrem będzie plik, na którym wykonujemy pewne operacje. Ale po kolei:

#### *Sprawdzamy jakie pliki są w folderze*
Aby wykonać pewne operacje dla wielu plików najpierw musimy sprawdzić jakie to pliki. Załóżmy że pliki znajdują się w folderze `C:\DATA\exp01`. Funkcja `dir` pomaga nam zczytać nazwy plików i folderów znajdujących się w danym folderze:
```matlab
PTH = 'C:\DATA\exp01';
fls = dir(PTH);
```
Zobaczmy co dostaliśmy od funkcji `dir` - to cała kartoteka plików i folderów. Każda karta zawiera informację o nazwie (`name`) elementu, ale także np. o rozmiarze elementu (`bytes`) oraz tym czy element jest folderem (`isdir`):
```
>> fls(5)

ans = 

       name: 'wronski_10_B.fdt'
       date: '22-paź-2014 12:19:15'
      bytes: 22662120
      isdir: 0
    datenum: 7.3589e+05


>> fls(5).name

ans =

wronski_10_B.fdt
```

Aby kolejno wyświetlić nazwy wszystkich elementów w kartotece `fls` możemy skorzystać z pętli `for` w taki sposób:
```matlab
for f = 1:length(fls)
    fls(f).name
end
```

Interesują nas jednak tylko pliki `.set`, musimy więc dodać stwierdzenia warunkowe `if` które upewnia się, że dany element nie jest folderem (`~fls(f).isdir`) oraz że cztery ostatnie elementy jego nazwy to `'.set'` (`fls(f).name(end-3:end) == '.set'`):
```matlab
for f = 1:length(fls)
    if ~fls(f).isdir && fls(f).name(end-3:end) == '.set'
        fls(f).name
    end
end
```

Załóżmy, że mamy funkcję `process_data`, która przyjmuje dane eeg. Możemy korzystajć z powyższej pętli `for` obarczonej stwierdzeniami warunkowymi `if` wczytywać kolejne pliki `.set` do pamięci, przepuszczać je przez funkcję `process_data` oraz zapisywać na dysku w jakimś folderze wyjściowym:
```matlab
% definiujemy folder zapisu
outpth = 'D:\DATA\exp01\przetworzone';

% jeżeli folder zapisu nie istnieje, tworzymy go:
if ~isdir(outpth)
    mkdir(outpth);
end

% jedziemy pętlą przez dane
for f = 1:length(fls)
    if ~fls(f).isdir && fls(f).name(end-3:end) == '.set'
        % wczytujemy dane za pomocą pop_loadset
        EEG = pop_loadset('filename', fls(f).name, 'filepath', PTH);

        % przepuszczamy dane przez funkcje process_data
        EEG = process_data(EEG);

        % zapisujemy dane
        pop_saveset(EEG, 'filename', fls(f).name, 'filepath', outpth);
    end
end
```