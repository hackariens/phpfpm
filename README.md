# Welcome to @hackariens/phpfpm 👋

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg?cacheSeconds=2592000)
![Documentation](https://img.shields.io/badge/documentation-yes-brightgreen.svg)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/hackariens/phpfpm/graphs/commit-activity)
![Continuous Integration](https://github.com/hackariens/phpfpm/actions/workflows/ci.yml/badge.svg?branch=develop)

> Templates pour la création d'un nouveau projet phpfpm

## 🏠 [Homepage](https://github.com/hackariens/phpfpm#readme)

<!-- ALL-CONTRIBUTORS-BADGE:START - Do not remove or modify this section -->
![All Contributors](https://img.shields.io/badge/all_contributors-4-orange.svg?style=flat-square)
<!-- ALL-CONTRIBUTORS-BADGE:END -->

## Prérequis

- [task](https://taskfile.dev/)
- [nodejs](https://nodejs.org/) (version indiquée dans `.nvmrc`, actuellement 24)
- [lampy](https://github.com/koromerzhin/lampy)
- Docker + Docker Swarm

Hôte par défaut : `phpfpm.traefik.me`

## Installation

```sh
git clone --recursive git@github.com:hackariens/phpfpm.git phpfpm
cd phpfpm
npm install
cp .env.example .env
```

Éditer `.env` selon l'environnement (voir `.env.example`).

## Lancement

```sh
task exec
```

Cette commande copie le SQL, télécharge les images, génère la configuration
Apache, déploie la stack et attend que les services soient prêts.

Commandes utiles :

- `task shell` : ouvre un shell dans le conteneur `www`
- `task cmd COMMAND="..."` : exécute une commande dans le conteneur `www`
- `task composer:install` : installe les dépendances Composer
- `task remove` : supprime la stack

## Tests

Les tests end-to-end Cypress sont dans `cypress/e2e/spec.cy.js` et ciblent `https://${SERVERNAME}`.

```sh
npx cypress run
```

Aucun test PHP n'est câblé (`apps/tests` et Behat sont vides). Le lint PHP
utilise `apps/phpcs.xml.dist` et `apps/phpmd.xml`.

## Lint

```sh
task lint:all
```

Exécute les linters YAML, Markdown, GitHub Actions et valide la configuration
Docker Compose.

Lint du style SCSS :

```sh
npm run lint:stylelint
```

## Structure

- `apps/` : squelette applicatif (gitignored, non versionné)
- `conf/` : configuration PHP et Apache
- `database_init/` : scripts SQL initiaux
- `cypress/` : tests end-to-end
- `taskfiles/` : submodule de tâches partagées

## Auteur

👤 **koromerzhin**

- Website: [https://www.letoullec.fr](https://www.letoullec.fr)
- Twitter: [@koromerzhin](https://twitter.com/koromerzhin)
- Github: [@koromerzhin](https://github.com/koromerzhin)
- LinkedIn: [@koromerzhin](https://linkedin.com/in/koromerzhin)

## 🤝 Contributing

Contributions, issues and feature requests are welcome!
Feel free to check
[issues page](https://github.com/hackariens/phpfpm/issues).

## Show your support

Give a ⭐️ if this project helped you!

## 📝 License

Copyright © 2019 [koromerzhin](https://github.com/koromerzhin).

This project is
[MIT](https://github.com/hackariens/phpfpm/blob/develop/LICENSE) licensed.

## ✨ Contributors

Thanks goes to these wonderful people
([emoji key](https://allcontributors.org/docs/en/emoji-key)):

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/koromerzhin"><img src="https://avatars0.githubusercontent.com/u/308012?v=4" width="100px;" alt=""/><br /><sub><b>Le TOULLEC Martial</b></sub></a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/apps/renovate"><img src="https://avatars.githubusercontent.com/in/2740?v=4" width="100px;" alt=""/><br /><sub><b>renovate[bot]</b></sub></a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/apps/dependabot"><img src="https://avatars.githubusercontent.com/in/29110?v=4" width="100px;" alt=""/><br /><sub><b>dependabot[bot]</b></sub></a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/apps/mend-bolt-for-github"><img src="https://avatars.githubusercontent.com/in/16809?v=4" width="100px;" alt=""/><br /><sub><b>mend-bolt-for-github[bot]</b></sub></a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

---

_This README was generated with ❤️ by
[readme-md-generator](https://github.com/kefranabg/readme-md-generator)_
