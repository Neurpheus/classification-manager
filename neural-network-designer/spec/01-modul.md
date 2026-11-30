# Edytor sieci w Classification Manager

Moduł `org.neurpheus.classification.neuralnet.designer` należy do zestawu Classification Manager i zależy od [classification-library](../../classification-library/spec/01-modul.md), Visual Library, palety i API NetBeans. [Skrypt Ant](../build.xml) korzysta z konfiguracji zestawu.

- `NueralNetworkDesignerTopComponent` osadza `DesignScene` w przewijanym widoku i udostępnia paletę przez `Lookup`.
- `DesignScene` tworzy widżety wejścia, wyjścia, synaps i warstw aktywacji. Łączenie tworzy graficzny `ConnectionWidget` między widżetami. Kod sceny operuje na elementach widoku.
- `layer.xml` deklaruje akcje i pliki szablonów, a resolvery rozpoznają rozszerzenia `.ann` i `.nnarchitecture`. `NeuralNetworkDataLoader` tworzy `NeuralNetworkDataObject` dla MIME dokumentu `.ann`.

Kod i konfiguracja edytora są w [pakiecie designer](../src/org/neurpheus/classification/neuralnet/designer/).
