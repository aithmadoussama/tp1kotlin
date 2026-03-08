# Kotlin Basics Lab – Arithmetic Operations and Variables

## Description

Ce laboratoire introduit les bases de la programmation en Kotlin à travers des exemples simples :

- opérations arithmétiques
- utilisation des variables
- calcul de score total
- calcul de moyenne
- utilisation des nombres décimaux
- formatage de sortie

Ce programme simule un petit système de calcul de scores de niveaux dans un jeu.

---

## Opérations arithmétiques

Kotlin permet d'effectuer des opérations mathématiques classiques :

| Opérateur | Description |
|-----------|-------------|
| + | addition |
| - | soustraction |
| * | multiplication |
| / | division |

Exemples :

```
123 + 456 * 789
1 + 2 * 3 + 4 * 5 + 6 * 7 + 8 * 9
(1 + 2) * 3 + 4 * 5 + 6 * (7 + 8) * 9
```

Les parenthèses permettent de modifier la priorité des opérations.

---

## Gestion des scores

Le programme définit les scores de trois niveaux :

```
scoreLevel1 = 79
scoreLevel2 = 92
scoreLevel3 = 86
```

Le score total est la somme des trois scores.

```
totalScore = scoreLevel1 + scoreLevel2 + scoreLevel3
```

---

## Calcul de la moyenne

Deux types de moyenne sont calculés.

Moyenne entière :

```
averageScore = totalScore / 3
```

Cette division produit un entier.

Moyenne décimale :

```
averageScoreDouble = totalScore / 3.0
```

Ici on obtient une valeur décimale.

---

## Formatage de sortie

Pour afficher une valeur avec deux décimales, Kotlin permet :

```
"%.2f".format(averageScoreDouble)
```

Exemple :

```
Average score = 85.67
```

---

# #Bonus Score

Le programme applique un multiplicateur de score :

```
boostMultiplier = 4
scoreBoost = totalScore * boostMultiplier
finalBoostedScore = totalScore + scoreBoost
```

Cela simule un bonus de score dans un jeu.

---

## Programme complet

```kotlin
fun main() {
    println(123 + 456 * 789)
    println(1 + 2 * 3 + 4 * 5 + 6 * 7 + 8 * 9)
    println((1 + 2) * 3 + 4 * 5 + 6 * (7 + 8) * 9)
    println(13530.0 / 1.23)

    val scoreLevel1 = 79
    val scoreLevel2 = 92
    val scoreLevel3 = 86

    val totalScore = scoreLevel1 + scoreLevel2 + scoreLevel3
    val averageScore = totalScore / 3

    println(totalScore)
    println(averageScore)

    val averageScoreDouble = totalScore / 3.0
    println("Total score = $totalScore")
    println("Average score = %.2f".format(averageScoreDouble))

    val boostMultiplier = 4
    val scoreBoost = totalScore * boostMultiplier
    val finalBoostedScore = totalScore + scoreBoost

    println("Final boosted score = $finalBoostedScore")
}
```

---

## Exemple de sortie


<img width="815" height="419" alt="lab1" src="https://github.com/user-attachments/assets/2b485275-ee59-42ef-a1e4-a7fc8f5d7860" />



---

# Objectifs pédagogiques

Après ce laboratoire, l’étudiant doit être capable de :

- utiliser les opérations arithmétiques
- déclarer des variables
- effectuer des calculs simples
- comprendre la différence entre entier et décimal
- formater une sortie numérique

---

# Technologies

- Kotlin
- Application console
- Calculs arithmétiques

---

