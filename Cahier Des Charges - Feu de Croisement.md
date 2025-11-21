## Diagramme Bête à Corne

```mermaid
flowchart TB
    U(("Futurs Lycéens")):::upLeft
    A(("Enseignement")):::upRight
    P{{"Maquette de feu de croisement"}}:::center
    F[/"Apprendre"/]:::bottom
	%% Apprendre l'élétronique et l'informatique

    U --> P
    A --> P
    P --> F

    classDef upLeft fill:#eef
    classDef upRight fill:#eef
    classDef center fill:#ffe
    classDef bottom fill:#efe
```
## Diagramme pieuvre 

```mermaid
flowchart TB
    P{{"Maquette de feu de croisement"}}:::center

    FP1(("Apprendre"))
	FC1(("Volume"))
    FC2(("Sécurité"))
    FC3(("Évolution"))
    FC4(("Fonction contrainte 4"))

    P -- "FP1" --- FP1
    P -- "FC1" --- FC1
    P -- "FC2" --- FC2
    P -- "FC3" --- FC3
    P -- "FC4" --- FC4

    classDef center fill:#ffe
```


| Nom de la fonction | Intitulé de la fonction de service                                 |
| ------------------ | ------------------------------------------------------------------ |
| FP1                | Doit permettre l'apprentissage de l'électronique et l'informatique |
| FC1                | Doit ne pas être encombrant                                        |
| FC2                | Doit ne pas être dangereux                                         |
| FC3                | Doit être une maquette évolutive                                   |
| FC4                |                                                                    |
