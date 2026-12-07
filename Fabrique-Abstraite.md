# Patron de conception : Fabrique abstraite (Abstract Factory)

## 1. Présentation

Le patron **Fabrique abstraite (Abstract Factory)** est un patron de conception créateur. Il permet de créer des familles d'objets reliés sans que le code appelant dépende directement de leurs classes concrètes.

Une fabrique abstraite définit une interface proposant plusieurs méthodes de création. Chaque fabrique concrète implémente ces méthodes pour produire une famille cohérente d'objets.

Dans la simulation du village du Père Noël, ce mécanisme permettrait notamment de créer les personnages et les bâtiments d'un même univers. Le code applicatif utiliserait les objets abstraits `Character` et `Building`, sans connaître directement les classes concrètes qui les représentent.

## 2. Fonctionnement général

Le patron repose sur quatre rôles :

- **La fabrique abstraite (Abstract Factory)** : définit les méthodes permettant de créer les différents types de produits.
- **Les fabriques concrètes (Concrete Factories)** : implémentent les méthodes de création d'une famille précise d'objets.
- **Les produits abstraits (Abstract Products)** : définissent une interface ou une classe commune, comme `Character` ou `Building`.
- **Les produits concrets (Concrete Products)** : représentent les classes spécifiques comme `Elf`, `Werewolf`, `House` ou `SantaHouse`.

Une fabrique doit produire des objets compatibles entre eux. Le code appelant utilise donc les fabriques et les produits abstraits, sans instancier directement les classes concrètes.

## 3. Utilisation dans la simulation

### 3.1. Création des personnages

La classe `Character` constitue un produit abstrait commun à tous les personnages du village. Sa hiérarchie comprend actuellement deux grandes catégories :

- les humanoïdes : `Elf`, `PostalElf`, `ChristmasFairy` et `VisitingChild`;
- les créatures : `Reindeer`, `Werewolf`, `LivingSnowman` et `NorthSpirit`.

Une fabrique abstraite peut centraliser leur création à partir des informations communes à tous les personnages :

- le nom;
- le genre;
- l'âge.

Les fabriques concrètes peuvent ainsi produire des familles de personnages adaptées à des univers différents.

### 3.2. Création des bâtiments

La classe `Building` représente le produit abstrait commun à tous les bâtiments. Le projet contient actuellement plusieurs produits concrets :

- `House`;
- `SantaHouse`;
- `ClockTower`.

Une fabrique abstraite peut fournir les méthodes nécessaires à la création de ces bâtiments :

- créer une maison;
- créer la maison du Père Noël;
- créer une tour de l'horloge.

Le code appelant demanderait simplement un bâtiment à la fabrique, sans connaître directement sa classe concrète.

### 3.3. Cohérence des familles d'objets

Une fabrique abstraite peut garantir que tous les objets créés appartiennent à une même famille.

Sans Fabrique abstraite, le code de création pourrait contenir directement de nombreux appels :

```java
Elf elf = new Elf("Bouton", Gender.MALE, 120);
Reindeer reindeer = new Reindeer("Fulgor", Gender.MALE, 8);
SantaHouse santaHouse =
        new SantaHouse(1, "Maison du Père Noël", Clean.BON);
```

Avec une Fabrique abstraite, le code demanderait les objets à une fabrique :

```java
VillageFactory factory = new ChristmasVillageFactory();

Character elf =
        factory.createElf("Bouton", Gender.MALE, 120);
Character reindeer =
        factory.createReindeer("Fulgor", Gender.MALE, 8);
Building santaHouse =
        factory.createSantaHouse(
                1, "Maison du Père Noël", Clean.BON);
```

## 4. Exemple d'implémentation en Java

Les extraits suivants illustrent une manière simple d'appliquer le patron au projet. Ils doivent être adaptés aux signatures finales des constructeurs et aux besoins de l'application.

### 4.1. Interface de la fabrique abstraite

```java
public interface VillageFactory {
    Character createElf(String name, Gender gender, int age);

    Character createReindeer(
            String name, Gender gender, int age);

    Building createHouse(
            Integer id, String name, Clean clean);

    Building createSantaHouse(
            Integer id, String name, Clean clean);

    Building createClockTower(
            Integer id, String name, Clean clean);
}
```

Cette interface définit les produits pouvant être créés, mais elle ne dépend pas directement de leurs implémentations.

Les méthodes peuvent retourner les types abstraits `Character` et `Building`. Le code appelant manipule ainsi les objets par leurs responsabilités communes.

### 4.2. Fabrique concrète du village de Noël

```java
public class ChristmasVillageFactory
        implements VillageFactory {

    @Override
    public Character createElf(
            String name, Gender gender, int age) {
        return new Elf(name, gender, age);
    }

    @Override
    public Character createReindeer(
            String name, Gender gender, int age) {
        return new Reindeer(name, gender, age);
    }

    @Override
    public Building createHouse(
            Integer id, String name, Clean clean) {
        return new House(
                id,
                name,
                100,
                10,
                false,
                clean,
                new ArrayList<>(),
                0);
    }

    @Override
    public Building createSantaHouse(
            Integer id, String name, Clean clean) {
        return new SantaHouse(id, name, clean);
    }

    @Override
    public Building createClockTower(
            Integer id, String name, Clean clean) {
        return new ClockTower(id, name, clean);
    }
}
```

Cette classe regroupe les constructions propres à une famille d'objets du village de Noël.

### 4.3. Utilisation dans le code applicatif

```java
VillageFactory factory = new ChristmasVillageFactory();

Character elf =
        factory.createElf("Bouton", Gender.MALE, 120);

Character reindeer =
        factory.createReindeer("Fulgor", Gender.MALE, 8);

Building santaHouse =
        factory.createSantaHouse(
                1, "Maison du Père Noël", Clean.BON);
```

Le code applicatif utilise uniquement l'interface `VillageFactory` et les types abstraits `Character` et `Building`.

Les classes `Elf`, `Reindeer` et `SantaHouse` restent encapsulées dans la fabrique concrète.

Pour changer de famille d'objets, il suffirait de remplacer la fabrique :

```java
VillageFactory factory = new OtherVillageFactory();
```

Le reste du code pourrait alors rester identique, à condition que les deux fabriques implémentent la même interface.

## 5. Intérêt et limites pour le projet

### Avantages

- **Création centralisée :** les instanciations sont regroupées dans les fabriques concrètes.
- **Couplage réduit :** le code appelant dépend des classes abstraites plutôt que des classes concrètes.
- **Familles cohérentes :** une fabrique garantit la compatibilité des objets créés ensemble.
- **Évolutivité :** une nouvelle famille peut être ajoutée avec une nouvelle fabrique concrète.
- **Responsabilités séparées :** la création des objets est distincte de leur utilisation.

### Limites

- **Nombre élevé d'interfaces :** l'ajout d'un nouveau produit oblige à modifier la fabrique abstraite.
- **Maintenance plus importante :** toutes les fabriques concrètes doivent prendre en charge les nouveaux produits.
- **Complexité potentielle :** le patron peut être disproportionné si une seule famille existe.
- **Produits indisponibles :** une fabrique peut avoir besoin de rejeter un produit qui ne fait pas partie de sa famille.
- **Sur-modélisation :** le patron n'est pertinent que si plusieurs familles d'objets sont réellement nécessaires.

## 6. État actuel du projet

Le package `fr.amu.iut.santavillage.factory` existe déjà, mais aucune fabrique abstraite n'y est actuellement implémentée.

Les éléments nécessaires à une implémentation sont déjà présents :

- les produits abstraits `Character` et `Building`;
- les catégories `Humanoid` et `Creature`;
- plusieurs personnages concrets;
- plusieurs bâtiments concrets;
- un package destiné spécifiquement aux fabriques.

La fabrique pourra être implémentée comme une étape ultérieure de l'application.

## 7. Conclusion

Dans la simulation du village du Père Noël, la Fabrique abstraite permettrait de centraliser la création des personnages et des bâtiments.

Elle favoriserait une architecture extensible si plusieurs familles d'objets devaient être prises en charge. Chaque famille pourrait être représentée par une fabrique concrète implémentant une interface commune.

Dans l'état actuel du projet, le patron constitue une possibilité d'architecture. Son utilisation devra être justifiée par l'existence de plusieurs familles d'objets réellement distinctes.

## 8. Références

- [Refactoring.Guru – Abstract Factory](https://refactoring.guru/design-patterns/abstract-factory)
- [Documentation Java – Oracle](https://docs.oracle.com/en/java/)
- [Sfeir.dev – Fabrique abstraite](https://www.sfeir.dev/design-patterns/fabriques/)