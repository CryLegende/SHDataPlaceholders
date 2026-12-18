<div align="center">

<img src="assets/logo.png" alt="SkyHand" width="140">

# SHDataPlaceholders

*Valeurs numériques par joueur (add, take, set) exposées en placeholders %shdataplaceholders_<clé>%.*

<img src="https://img.shields.io/badge/Paper-26.3-f2a900?style=for-the-badge" alt="Paper 26.3"> <img src="https://img.shields.io/badge/Java-25-e76f00?style=for-the-badge" alt="Java 25"> <img src="https://img.shields.io/badge/SkyHand-Opale-3aa655?style=for-the-badge" alt="SkyHand Opale">

</div>

---

> **Archivé.** Ce plugin n'est plus installé : ses commandes, ses réglages et ses données vivent dans SHPlaceholderUtils (dépôt TopicflyOffi) depuis la version 2.6.0.

## Présentation

Valeurs numériques par joueur (add, take, set) exposées en placeholders %shdataplaceholders_<clé>%.

Utilisé sur : **Opale**.

## Dépendances

- Obligatoires : `PlaceholderAPI`

## Commandes

| Commande | Alias | Description | Permission |
|---|---|---|---|
| `/shdataplaceholders add <clé> <montant> <joueur>` | `/shdata`, `/statsdata` | Augmente la valeur d'un joueur. | `shdataplaceholders.admin.add` |
| `/shdataplaceholders take <clé> <montant> <joueur>` | `/shdata`, `/statsdata` | Réduit la valeur d'un joueur (l'ancien nom `remove` marche aussi). | `shdataplaceholders.admin.take` |
| `/shdataplaceholders set <clé> <montant> <joueur>` | `/shdata`, `/statsdata` | Fixe la valeur d'un joueur. | `shdataplaceholders.admin.set` |
| `/shdataplaceholders info <joueur> [clé]` | `/shdata`, `/statsdata` | Affiche une valeur ou toutes les valeurs d'un joueur, sans rien modifier. | `shdataplaceholders.admin.info` |
| `/shdataplaceholders reload` | `/shdata`, `/statsdata` | Relit `config.yml` et `messages.yml`, relance la sauvegarde automatique. Un fichier illisible ne change rien. | `shdataplaceholders.admin.reload` |

Sans argument, ou avec une sous-commande inconnue, une ligne d'usage ne liste que les sous-commandes permises à l'expéditeur. Toutes les sous-commandes marchent depuis la console.

## Permissions

| Permission | Description | Par défaut |
|---|---|---|
| `shdataplaceholders.admin` | Toute l'administration (parent des cinq nœuds suivants). | `op` |
| `shdataplaceholders.admin.add` | Augmenter une valeur. | `op` |
| `shdataplaceholders.admin.take` | Réduire une valeur (aussi `remove`). | `op` |
| `shdataplaceholders.admin.set` | Fixer une valeur. | `op` |
| `shdataplaceholders.admin.info` | Consulter les valeurs d'un joueur. | `op` |
| `shdataplaceholders.admin.reload` | Recharger la configuration. | `op` |

## Messages

Les textes sont dans `messages.yml`. Au premier démarrage, il est créé à partir du jar et reprend les textes de la section `messages` d'un `config.yml` qui en contient une.

## Configuration

Fichiers par défaut, avec des valeurs d'exemple. Cliquez sur un fichier pour l'ouvrir :

<pre>
plugins/SHDataPlaceholders/
├── <a href="src/main/resources/config.yml">config.yml</a>
└── <a href="src/main/resources/messages.yml">messages.yml</a>
</pre>

## Compilation

Java 25 et Maven :

```bash
mvn clean package
```

Le jar est généré dans `target/`.

---

<div align="center">

<sub>Développé par <b>Cry_Legende</b> pour le serveur <b>SkyHand</b> · Tous droits réservés</sub>

</div>
