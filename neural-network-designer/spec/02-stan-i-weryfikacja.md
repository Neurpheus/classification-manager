# Ograniczenia edytora graficznego

`NeuralNetworkDataObject` rozszerza `MultiDataObject`. Wewnętrzna klasa `GraphView` rozszerza `DesignMultiViewDesc` z XML MultiView bez odpowiedniego importu. Część operacji plikowych zgłasza `UnsupportedOperationException`, a `GraphView.createElement()` zwraca `null`. [NeuralNetworkDataObject.java](../src/org/neurpheus/classification/neuralnet/designer/ann/NeuralNetworkDataObject.java)

`NeuralNetworkModelSynchronizer` pisze XML do `StringWriter`. Przekazanie treści do pamięci podręcznej dokumentu jest zakomentowane. Oba szablony zawierają tekst zastępczy, a manifest wskazuje także loader architektury bez odpowiadającego mu źródła w module. [NeuralNetworkModelSynchronizer.java](../src/org/neurpheus/classification/neuralnet/designer/ann/NeuralNetworkModelSynchronizer.java), [manifest](../manifest.mf)

Użyteczność edytora należy sprawdzić na rzeczywistym pliku `.ann`. Test powinien objąć otwarcie formatu, zmianę połączenia, zapis i ponowny odczyt wyglądu oraz danych modelu. Wynik kompilacji i testu uruchomieniowego tego wariantu pozostaje niezweryfikowany.
