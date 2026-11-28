<p align="center">
  <a href="https://www.edenya.net/">
    <img src="https://raw.githubusercontent.com/edenya/.github/main/profile/edenya-banniere.jpg" alt="Edenya. Un nouveau monde s'offre à vous. Saisissez cette seconde chance…" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://www.edenya.net/"><b>Jouer</b></a> ·
  <a href="https://www.edenya.net/presentation/">Découvrir le jeu</a> ·
  <a href="https://www.edenya.net/wiki/">Le wiki</a> ·
  <a href="https://discord.gg/7bP36cQ">Discord</a> ·
  <a href="https://www.edenya.net/credits/contribuer">Soutenir le jeu</a>
</p>

## Edenya

Edenya est un jeu de rôle par écrit, médiéval-fantastique, gratuit et en français, ouvert depuis 2002.
Les dieux y offrent une seconde chance aux âmes des morts. Vous en incarnez une à Vahal, ville de
ruelles animées, d'échoppes, de temples, de guildes et de tavernes, et vous y racontez des histoires
avec les autres joueurs. Les actions se résolvent aux dés, les combats aussi, et des maîtres
du jeu animent le monde.

Ni 3D ni logiciel à installer : un navigateur, de l'imagination, et une ou deux heures par semaine
suffisent.

## L'équipe de développement

Cette organisation réunit celles et ceux qui font tourner Edenya : le site, le jeu lui-même, le
back-office des maîtres du jeu, le wiki et les outils autour. La version 5, en ligne depuis le
26 novembre 2026, a modernisé le moteur et redessiné tout le site, du hors jeu au back-office.

**Sous le capot**

- PHP 8.2 à 8.5, sans framework ; MariaDB, avec un schéma versionné par migrations ; Apache.
- Faits maison : le moteur de gabarits, la couche de persistance, le moteur de dés et celui des combats.
- Le wiki : DokuWiki, avec son propre thème.
- Tout tourne dans Docker, outils compris. L'intégration continue passe les tests (PHPUnit),
  l'analyse statique (PHPStan) et le style (PHP-CS-Fixer, PHP_CodeSniffer) sur chaque demande de
  fusion, et tient le dépôt à zéro erreur.

**Comment nous travaillons**

- Le code s'écrit pour être lu par un développeur qui n'était pas là quand il a été écrit : des noms
  qui portent le sens, une méthode pour une tâche.
- Le français partout, jusque dans les tables, les classes et les méthodes : un `perso` reste un `perso`.
- Ce qu'un joueur remarque a sa ligne dans le journal des modifications, le jour même, en mots de joueur.
- Un texte qu'un joueur a écrit n'est jamais retouché.

## Nos dépôts publics

- [edenya-dokuwiki-theme](https://github.com/edenya/edenya-dokuwiki-theme) : le thème du wiki,
  accordé au site (clair ou sombre, sommaire, fil d'Ariane, table des matières).
- [edenya-map-distance](https://github.com/edenya/edenya-map-distance) : les distances et les temps de
  trajet à pied sur le plan de Vahal, par les rues, les places et les ponts, en application web et en
  ligne de commande.

Le code du jeu lui-même est privé.

## Donner un coup de main

Edenya vit aussi de ses joueurs : textes, illustrations, idées, relectures. La page
[Contribuer](https://www.edenya.net/credits/contribuer) dit comment aider. Vous développez et
l'aventure vous tente ? Écrivez-nous à **info@edenya.net**.

Un bogue en jeu se signale au staff, depuis la page [Nous contacter](https://www.edenya.net/credits/contact).
Une faille de sécurité ne se signale jamais en public : voir
[comment nous l'écrire](https://github.com/edenya/.github/blob/main/SECURITY.md).

<p align="center"><i>La Mort vous attend sur la Grand' Place de Vahal. Elle a mis de l'eau à chauffer.</i></p>
