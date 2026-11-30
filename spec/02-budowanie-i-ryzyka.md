# Budowanie i stan zestawu

- [build.xml](../build.xml) importuje wygenerowaną konfigurację NetBeans. Zestaw wymaga Anta, zgodnego NetBeans Harness i klastrów z platform.properties (kopia lokalna). W prywatnych ustawieniach widoczna jest ścieżka do konfiguracji NetBeans 8.1.
- [Edytor](../neural-network-designer/nbproject/project.properties) deklaruje źródła Java 7. W źródłach widać ślady niedokończonego przejścia z XML MultiView na `MultiDataObject`. Szczegóły opisuje [specyfikacja edytora](../neural-network-designer/spec/02-stan-i-weryfikacja.md).
- W build/cluster/modules (kopia lokalna) znajduje się wcześniej spakowany moduł biblioteczny. Artefakt dokumentuje wcześniejszy wynik Anta. Stan bieżącej kompilacji zestawu pozostaje niezweryfikowany.
- Katalog `classification-manager` ma własne repozytorium Git. Bieżące ustawienia Anta i NetBeans trzeba rozpatrywać z uwzględnieniem zmian w tym repozytorium.

## Użycie podczas modernizacji

Modernizację silnika sieci należy oprzeć na źródłach projektu Maven. Przy badaniu kompatybilności historycznych plików wejściowych można zestawić klasy `XmlNeuralNetwork` obu generacji i sprawdzić odczyt tego samego pliku `.ann`. Przywrócenie edytora ma osobne kryterium odbioru obejmujące start aplikacji NetBeans oraz zapis i ponowne otwarcie prawidłowej architektury z zachowaniem typów warstw, połączeń i parametrów.
