# Patron de conception : Observateur (Observer)

## 1. Présentation

Le patron **Observateur (Observer)** est un patron de conception comportemental. Il permet à un objet, appelé *sujet*, de prévenir automatiquement plusieurs autres objets, appelés *observateurs*, lorsqu'un événement se produit ou que son état change.

Les observateurs s'abonnent au sujet. Lorsqu'une notification est envoyée, chacun peut réagir selon son propre rôle. Le sujet n'a pas besoin de connaître le fonctionnement des observateurs : cela limite le couplage entre les classes.

Dans la simulation du village du Père Noël, ce mécanisme est pertinent lorsque plusieurs personnages ou composants doivent réagir à un même événement.

## 2. Fonctionnement général

Le patron repose sur deux rôles :

- **Le sujet (Subject)** : conserve la liste de ses observateurs et leur envoie des notifications. Il permet généralement de s'abonner, de se désabonner et de notifier les abonnés.
- **L'observateur (Observer)** : s'abonne à un sujet et définit ce qu'il doit faire lorsqu'il reçoit une notification.

Un sujet peut avoir plusieurs observateurs. Une notification peut aussi transmettre des informations sur l'événement, afin que les observateurs sachent à quoi réagir.

## 3. Utilisation dans la simulation

### 3.1. Les farces des lutins farceurs

Lorsqu'un lutin farceur réalise une farce, seuls les personnages qui la perçoivent doivent réagir. Leur réaction dépend de leur catégorie et, pour les humanoïdes, de leur activité :

- Un humanoïde qui ne travaille pas gagne légèrement de la magie de Noël.
- Un humanoïde au travail ne bénéficie pas de cette augmentation.
- Une créature perd légèrement de la magie de Noël.

Dans cette situation, l'événement « farce perçue » peut être diffusé aux personnages concernés. Ceux-ci reçoivent la notification et appliquent eux-mêmes la règle correspondant à leur catégorie.

Les farces étant en quantité illimitée et ne nécessitant pas de stockage, elles peuvent être représentées comme des événements ponctuels.

### 3.2. Les rencontres funèbres

Lorsqu'une rencontre funèbre aboutit à la disparition d'un humanoïde, les humanoïdes qui assistent à la scène perdent drastiquement de la magie de Noël.

L'événement peut notifier les témoins concernés. Chaque personnage applique alors la diminution prévue. Les personnages qui n'ont pas assisté à la scène ne sont pas notifiés et ne subissent donc pas cette conséquence.

### 3.3. Le niveau total de magie et la fin de partie

La tour de l'horloge comptabilise le niveau total de magie de Noël du village. Une autre utilisation possible du patron consiste à faire observer les changements de magie des personnages par la tour, ou par un composant chargé de tenir ce total à jour.

Après une modification, le composant observateur actualise le total. Le système de simulation peut ensuite vérifier les conditions de fin de partie :

- **Victoire :** le total dépasse le seuil fixé pour lancer la tournée du Père Noël.
- **Défaite :** le total devient inférieur au seuil minimal défini.

Il faut veiller à ne comptabiliser chaque modification qu'une seule fois. Une solution consiste à transmettre la variation de magie (différence entre l'ancienne et la nouvelle valeur), plutôt qu'à ajouter de nouveau la valeur complète du personnage.

### 3.4. Autres possibilités

Le même mécanisme pourrait aussi servir à signaler d'autres changements, par exemple l'état de fatigue d'un personnage, la propreté d'un bâtiment ou l'apparition d'un événement aléatoire. Ces utilisations ne sont pertinentes que si plusieurs composants ont réellement besoin d'être informés de ces changements.

## 4. Exemple d'implémentation en Java

Les extraits suivants illustrent une manière simple de mettre en place le patron. Ils sont génériques et doivent être adaptés aux classes et aux choix d'architecture du projet.

### 4.1. Interface de l'observateur

```java
public interface Observateur {
    void actualiser(EvenementVillage evenement);
}
```

### 4.2. Interface du sujet observable

```java
public interface SujetObservable {
    void ajouterObservateur(Observateur observateur);

    void retirerObservateur(Observateur observateur);

    void notifierObservateurs(EvenementVillage evenement);
}
```

### 4.3. Gestion des observateurs

Une classe qui joue le rôle de sujet peut conserver ses abonnés dans une collection et les prévenir lorsqu'un événement survient.

```java
private final List<Observateur> observateurs = new ArrayList<>();

public void ajouterObservateur(Observateur observateur) {
    observateurs.add(observateur);
}

public void retirerObservateur(Observateur observateur) {
    observateurs.remove(observateur);
}

public void notifierObservateurs(EvenementVillage evenement) {
    for (Observateur observateur : observateurs) {
        observateur.actualiser(evenement);
    }
}
```

La classe `EvenementVillage` représente ici les informations transmises lors d'une notification. Elle pourrait notamment préciser s'il s'agit d'une farce perçue, d'une rencontre funèbre ou d'une modification de magie.

### 4.4. Réaction d'un observateur

Un personnage abonné à un événement peut adapter son comportement en fonction de sa nature et de son état. Par exemple, il peut appliquer la règle de magie correspondant à une farce ou à une rencontre funèbre.

Le traitement précis dépend de la modélisation des personnages et des événements retenue dans le projet.

## 5. Intérêt et limites pour le projet

### Avantages

- **Couplage réduit :** le sujet notifie les observateurs sans avoir à connaître leurs classes concrètes.
- **Évolutivité :** de nouveaux observateurs peuvent être ajoutés sans modifier le sujet.
- **Centralisation des notifications :** un événement peut être communiqué à tous les objets concernés.
- **Responsabilités séparées :** chaque observateur décide de la réaction qui lui revient.

### Limites

- **Nombre de notifications :** un événement peut provoquer de nombreuses réactions si beaucoup d'objets y sont abonnés.
- **Débogage :** les conséquences d'une notification peuvent être réparties dans plusieurs classes.
- **Gestion des abonnements :** il faut retirer les observateurs qui ne doivent plus recevoir de notifications.
- **Ordre d'exécution :** si les réactions dépendent les unes des autres, l'ordre de notification doit être pris en compte.

## 6. Conclusion

Dans la simulation du village du Père Noël, le patron Observateur peut notamment servir à transmettre les événements aux personnages qui les perçoivent et à répercuter les changements de magie sur le total du village.

Il permet ainsi de séparer la production d'un événement des réactions qu'il déclenche. Son intérêt concret dépend toutefois de l'architecture réellement mise en place : les exemples présentés ici sont des possibilités de conception, à confirmer avec le code du projet.

## 7. Références

- [Refactoring.Guru – Observer](https://refactoring.guru/design-patterns/observer)
- [Documentation Java – Oracle](https://docs.oracle.com/en/java/)
- [Sfeir.dev - Observateur](https://www.sfeir.dev/back/design-patterns-comportementaux-observateur/)
- [chatgpt.com - Template Wiki](https://chatgpt.com/share/6b1afd9e-516c-83eb-9521-cc672584bb5c)