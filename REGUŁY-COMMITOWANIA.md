Na początek, by uniknąć kolizji oznaczeń należy pobrać puste repozytorium z 'forka' (klikamy jedynkę!) w prawym górnym rogu - Zbyszkopt/Scrum. Dane repo posiada puste pliki które ustaliliśmy od początku. Repozytorium również posiada plik .gitignore , który wyklucza przy komitowaniu pliki tworzone przez Debuger. Różne ścieżki naszych repozytorium na różnych komputerach powodowałyby wiele merge conflict'ów. 

By móc używać naszych zewnętrznych bibliotek SDL musimy umieścić je z właściwą ścieżką na dysku D:/Dev/ i je tam wypakowujemy

Należy pamiętać również o właściwym opisywaniu każdego commita - w opisie powinny znaleźć się nazwa pliku z implementacją/deklaracją wraz ze skrótowym opisem funkcjonalności. Umawiamy się, że commitujemy tylko kompilujące się funkcjonalności.
