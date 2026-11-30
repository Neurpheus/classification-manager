# Moduł biblioteczny klasyfikacji

`classification-library` to komponent zestawu NetBeans o identyfikatorze `org.neurpheus.classification/1`. Ma własny [skrypt Ant](../build.xml), a [suite.properties](../nbproject/suite.properties) wskazuje katalog nadrzędny. [Deskryptor](../nbproject/project.xml) udostępnia pakiety klasyfikacji, interfejsy i implementacje sieci, typy XML, trening i interfejs treningu.

Działanie pochodzi z [classification.jar](../release/modules/ext/classification.jar). Kod modułu ogranicza się do [zasobu lokalizacyjnego](../src/org/neurpheus/classification/Bundle.properties). Lista wpisów JAR obejmuje 52 pliki klas, w tym `Classifier`, `NeuralNetwork`, `Trainer` i `XmlNeuralNetwork`. Ostatnia klasa udostępnia odczyt i zapis XML oraz model zmiennych, warstw, synaps i identyfikatorów warstw wejściowej i wyjściowej.
