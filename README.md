
<p align="center"><strong>FR · EN · RU</strong> — <a href="README.md">Français</a> · <a href="README.en.md">English</a> · <a href="README.ru.md">Русский</a></p>

> **État courant / Current status / Текущее состояние.** [FR / EN / RU](STATUS.md)
> Source unique actualisée / Single current source / Единый актуальный источник.

**[Organisation, hiérarchie et missions (FR/EN/RU)](ORGANISATION.md)**

**FR :** vitrine publique et accès aux projets. **EN:** public overview and project entry points. **RU:** публичное представление и ресурсы проектов.

<p align="center"><img src="assets/forum.svg" alt="FORUM · Ardoise & Associés" width="100%"></p>

<h1 align="center">FORUM</h1>
<p align="center"><strong>Construire. Qualifier. Livrer.</strong><br>Le point d'entrée public de l'écosystème Ardoise & Associés.</p>

<p align="center">
  <a href="https://ardoise-associes.ch/"><img alt="Site officiel" src="https://img.shields.io/badge/ARDOISE%20%26%20ASSOCIÉS-site%20officiel-24292f"></a>
  <a href="https://github.com/suvorovpravda/Forge-3967-Labs"><img alt="OFFICINA laboratoire public" src="https://img.shields.io/badge/OFFICINA-laboratoire%20public-b91f35"></a>
  <a href="ROADMAP.md"><img alt="Roadmap 31 décembre 2026" src="https://img.shields.io/badge/ROADMAP-31%20d%C3%A9cembre%202026-8250df"></a>
</p>
<p align="center"><a href="#vision">Vision</a> · <a href="#architecture">Les systèmes</a> · <a href="ROADMAP.md">Roadmap</a> · <a href="CONTRIBUTING.md">Contribuer</a> · <a href="PUBLICATION.md">Confidentialité</a></p>

---

<a id="vision"></a>

## Une ambition : des systèmes utiles, lisibles et vérifiables

Ardoise & Associés associe conseil numérique, ingénierie et recherche appliquée. Notre démarche privilégie des solutions maîtrisables, des parcours clairs, la protection des données et la qualification par des preuves.

**FORUM** est la vitrine publique du groupe. Il présente sa direction, son organisation et les portes d'entrée pour contribuer. Ce n'est pas un dépôt de code interne.

<a id="architecture"></a>

## L'écosystème

```mermaid
flowchart TB
    A["ARDOISE & ASSOCIÉS<br/>Direction commune"]
    A --> T["ATRIUM<br/>Site & interfaces"]
    A --> V["VULCANUS<br/>Socle technique"]
    A --> S["SIBYLLA<br/>IA privée"]
    A --> X["VOX<br/>Interopérabilité vocale"]
    A --> L["LIMEN<br/>Îlot dynamique"]
    A --> P["PRÆTOR<br/>Recherche privée"]
    A --> O["OFFICINA<br/>Laboratoire ouvert"]
    classDef group fill:#314D36,color:#F7F1E5,stroke:#C99238,stroke-width:3px
    classDef public fill:#AAB59A,color:#263831,stroke:#314D36
    classDef internal fill:#F7F1E5,color:#263831,stroke:#8A907F
    class A group
    class T,O public
    class V,S,P,X,L internal
```

| Système | Mission | Périmètre |
| :--- | :--- | :--- |
| **ATRIUM** | Concevoir des interfaces claires, accessibles et utiles ; nouvelle identité Provence en ligne. | [Site officiel](https://ardoise-associes.ch/) |
| **VULCANUS** | Développer la fiabilité, la maintenance réversible et la qualification des postes. | Recherche et développement internes |
| **SIBYLLA** | Rechercher l'intelligence artificielle locale et la confidentialité. | Recherche interne |
| **PRÆTOR** | Étudier les diagnostics et la recherche quantitative avec des preuves vérifiables. | Recherche privée, pas de service financier proposé |
| **VOX** | Étudier des interfaces vocales configurables et des choix de fournisseurs IA. | Recherche indépendante, non commercialisée |
| **LIMEN** | Étudier l’îlot dynamique natif de WacOS, ses activités et interactions. | Recherche non commerciale ; [contributions WacOS](https://github.com/suvorovpravda/WacOS/tree/limen/dynamic-island-research) |
| **OFFICINA** | Expérimenter et partager des composants logiciels indépendants. | [Laboratoire open source](https://github.com/suvorovpravda/Forge-3967-Labs) |

## Cap actuel

| Étape | Situation publique |
|---|---|
| **Site & interfaces** | [Vitrine accessible, offre actualisée](https://ardoise-associes.ch/tarifs.html#packs-geres)  ; identité Provence publiée, amélioration continue |
| **Recherche et ingénierie** | Développement interne ; validation avant toute ouverture |
| **Open source** | Socle public vérifiable, missions ouvertes et revue des contributions |
| **Documentation** | Roadmap publique et distinction entre résultats et objectifs |
| **Offres du cabinet** | Services à la carte et trois familles de matériel géré [sur devis](https://ardoise-associes.ch/tarifs.html#packs-geres) |

[**Voir la feuille de route →**](ROADMAP.md)

## Construisons avec OFFICINA

Vous aimez Rust, Python, WebAssembly, les interfaces, la qualité ou la documentation ? Des missions autonomes, des fixtures fictives et des critères explicites vous permettent de contribuer sans accès interne.

<p align="center"><a href="https://github.com/suvorovpravda/Forge-3967-Labs/issues/22"><strong>CHOISIR UNE MISSION →</strong></a> &nbsp;·&nbsp; <a href="https://github.com/suvorovpravda/Forge-3967-Labs"><strong>EXPLORER OFFICINA →</strong></a></p>

## Une frontière claire

FORUM présente. OFFICINA met à disposition ses propres briques open source. Les développements internes, leur code, leurs preuves et leurs données restent privés. Aucun système de recherche interne n'est présenté comme produit commercial disponible ou rentabilité démontrée. [Notre charte de publication](PUBLICATION.md).

<p align="center"><strong>ARDOISE &amp; ASSOCIÉS</strong><br><a href="https://ardoise-associes.ch/">Site officiel</a> · <a href="ROADMAP.md">Roadmap publique</a> · <a href="CONTRIBUTING.md">Contribution</a></p>
