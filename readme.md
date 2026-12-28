# Infrastructure - Teleport

![Bannière Loutik](https://raw.githubusercontent.com/loutik/design-assets/main/banniere_loutik.png)

## Contexte

Ce dépôt contient les rôles Teleport utilisés pour gérer les droits d’accès aux serveurs de l’infrastructure Loutik. Les fichiers sont organisés par profil — administration (`adm`), audit (`aud`) et opérations (`ops`) — et par périmètre, par exemple `dev`, `prd` ou `backup`.

Les procédures d’exploitation Teleport sont documentées sur [docs.loutik.fr](https://docs.loutik.fr). Pour appliquer les groupes sur Teleport, suivez la [procédure de création des groupes d’utilisateurs Teleport](https://docs.loutik.fr/infrastructure/bastion/procedures/creation-groupes-utilisateurs-teleport/).

-----

## Structure du dépôt

```text
.
├── .github/
│   ├── workflows/
│   │   └── fuseline.yml
│   └── pull_request_template.md
├── groupes/
│   ├── grp-adm-*.yaml
│   ├── grp-aud-*.yaml
│   └── grp-ops-*.yaml
├── LICENSE.md
└── readme.md
```

- **`groupes/`** : définitions YAML des rôles Teleport, réparties par profil (`adm`, `aud`, `ops`) et périmètre.
- **`.github/workflows/fuseline.yml`** : déclenche le contrôle de sécurité partagé lors des pull requests et des mises à jour de `main`.
- **`.github/pull_request_template.md`** : modèle de description et de vérification des pull requests.
- **`LICENSE.md`** : licence du dépôt.

-----

## Utilisation de ce dépôt

### 1. Cloner le dépôt localement

```bash
git clone https://github.com/loutik/infrastructure-teleport.git
cd infrastructure-teleport
```

### 2. Modifier un rôle

Choisissez le fichier correspondant au profil et au périmètre concernés dans `groupes/`. Conservez le format et la version de ressource utilisés par les rôles existants. Faites relire toute modification des autorisations avant de la proposer.

### 3. Proposer et appliquer les changements

Ouvrez une pull request pour faire vérifier les changements. Après validation, appliquez les groupes en suivant la [procédure officielle](https://docs.loutik.fr/infrastructure/bastion/procedures/creation-groupes-utilisateurs-teleport/). Les autres procédures d’exploitation sont disponibles sur [docs.loutik.fr](https://docs.loutik.fr).

-----

## Bonnes pratiques et sécurité

1. **Appliquer le moindre privilège** : n’accordez que les accès strictement nécessaires au profil et au périmètre concernés.
2. **Faire relire les changements** : vérifiez les permissions, les périmètres et les effets sur les accès avant toute application.
3. **Protéger les informations sensibles** : ne placez aucun secret, identifiant ou donnée confidentielle dans les fichiers du dépôt.
4. **Suivre les procédures documentées** : appliquez les rôles uniquement selon la documentation d’exploitation Teleport.

-----

## 👨‍💻 Mainteneurs

- **Louis MEDO** | [LinkedIn](https://www.linkedin.com/in/louismedo/) | [Portfolio](https://louis.loutik.fr/) | [GitHub](https://github.com/FireToak) | [louis.medo@loutik.fr](mailto:louis.medo@loutik.fr)

-----

<div align="center">
<br>
<small><i>Dernière mise à jour : 28 décembre 2026</i></small>
</div>
