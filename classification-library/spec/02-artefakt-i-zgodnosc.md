# Tożsamość i zgodność artefaktu

`nbproject/project.xml` wskazuje `release/modules/ext/classification.jar` jako wejście pakowania oraz `ext/classification.jar` jako ścieżkę uruchomieniową. `nbproject/project.properties` wskazuje kopię `classification.jar` z katalogu modułu jako `license.file`. Obie kopie oraz JAR z sąsiedniego fragmentu `classification` mają SHA-256 `ec6f6b4ac5dafdf3ee15a8abc91ddeb52a2f62940d235e19ec1fa03dc846c491`.

Manifest JAR wskazuje Ant 1.7.0 i JDK 1.6. Sprawdzenie nagłówka `XmlNeuralNetwork.class` daje wersję formatu 48. Stary pakiet Java `org.neurpheus.classification` odróżnia ten plik od biblioteki [neurpheus-machine-learning](https://github.com/Neurpheus/neurpheus-machine-learning/blob/master/pom.xml), której klasy sieci są w `org.neurpheus.machinelearning`. Bezpośrednia podmiana JAR wymagałaby także zmiany importów i zależności NetBeans.
