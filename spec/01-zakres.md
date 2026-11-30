# Classification Manager

## Rola

Historyczna aplikacja modułowa NetBeans Platform do projektowania sieci. Korzysta z Anta i jest poza wykazem modułów w agregatorze Maven (materiał lokalny: `neurpheus/pom.xml`). Konfiguracja zestawu nadaje aplikacji nazwę „Neurpheus - Classification Manager” i określa branding, klastry i moduły platformy.

| Katalog | Zawartość | Rola w zestawie |
| --- | --- | --- |
| [classification-library](../classification-library/spec/01-modul.md) | Moduł biblioteczny NetBeans i JAR z klasyfikatorem, siecią i treningiem | Zależność edytora |
| [neural-network-designer](../neural-network-designer/spec/01-modul.md) | Edytor graficzny i obsługa dokumentów sieci | Moduł interfejsu |
| [classification](../classification/) | Licencja LGPL 2.1, plik lokalizacyjny w pakiecie `org.neurpheus.classification2` i kopia `classification.jar` | Fragment bez własnego deskryptora i wpisu w zestawie |
| [branding](../branding/), build (kopia lokalna) | Zasoby wyglądu i zapisane wyniki wcześniejszych kompilacji | Materiał do odtworzenia kontekstu aplikacji |

Przynależność modułów wynika z mapowania w project.properties (kopia lokalna). Pliki JAR z `classification`, katalogu modułu `classification-library` i jego `release/modules/ext` mają identyczny SHA-256. Właściwą ścieżkę używaną przy pakowaniu wskazuje [deskryptor modułu bibliotecznego](../classification-library/nbproject/project.xml).

## Powiązanie z pozostałymi projektami

[Samodzielny katalog edytora](https://github.com/Neurpheus/manalyser/blob/master/spec/workspace/neural-network-designer/spec/01-zakres.md) zawiera starszy wariant. [Machine Learning Manager](https://github.com/Neurpheus/manalyser/blob/master/spec/workspace/neurpheus-machine-learning-manager/spec/01-zakres.md) łączy kolejny wariant z biblioteką w przestrzeni `org.neurpheus.machinelearning`. Obecny [moduł uczenia maszynowego](https://github.com/Neurpheus/neurpheus-machine-learning/blob/master/pom.xml) ma źródła obsługiwane przez Maven. Na potrzeby modernizacji analizatora biblioteka i edytor z tego zestawu dokumentują genezę typów sieci i formatu XML.
