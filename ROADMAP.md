[Français](LANGUAGES.md#fr) · [English](LANGUAGES.md#en) · [Русский](LANGUAGES.md#ru)

> **État courant / Current status / Текущее состояние · 2027-01-01.** [FR / EN / RU](STATUS.md)
> FR : LIMEN-01 : tests et compilation Windows réussis ; qualification graphique ouverte. VOX distinct. OFFICINA : 8 issues, PR #19 brouillon.
> EN: LIMEN-01 Windows tests and build passed; visual qualification pending. VOX separate. OFFICINA: 8 issues, draft PR #19.
> RU: Тесты и сборка Windows LIMEN-01 успешны; визуальная проверка впереди. VOX отдельно. OFFICINA: 8 задач, PR #19 черновик.
> Les états datés ci-dessous restent historiques. / Dated entries below remain historical. / Датированные записи ниже исторические.

<h1 align="center">FORUM · Roadmap publique</h1>

<p align="center"><strong>Une direction commune. Des systèmes spécialisés. Des résultats vérifiables.</strong><br><a href="README.md">← FORUM</a> · <a href="CONTRIBUTING.md">Contribuer</a> · <a href="PUBLICATION.md">Cadre de publication</a></p>

> Édition du 31 décembre 2026. Les états sont qualitatifs, sans estimation artificielle de progression ni promesse de délai.

## 🧭 Vue d'ensemble

| Système | État public | Direction |
| :--- | :---: | :--- |
| **ATRIUM** | 🟢 [Nouvelle vitrine Provence en ligne](https://ardoise-associes.ch/) ; [offres](https://ardoise-associes.ch/tarifs.html#packs-geres) | Simplification des parcours, accessibilité et vérification mobile |
| **VULCANUS** | 🟠 Développement interne | Renforcer fiabilité, maintenance réversible et reproductibilité des postes |
| **SIBYLLA** | 🟠 Recherche interne | Développer des usages locaux respectueux de la confidentialité |
| **PRÆTOR** | 🟠 Recherche privée | Étudier les diagnostics quantitativement vérifiables |
| **VOX** | 🟠 Recherche indépendante | Étudier la fiabilité vocale et les connecteurs IA documentés, sans intégration non autorisée |
| **LIMEN** | 🟠 Recherche non commerciale | Auditer l’îlot dynamique natif de WacOS et préparer des contributions ciblées, sans réutilisation hors licence |
| **OFFICINA** | 🟢 Laboratoire ouvert | Construire, tester et documenter des briques autonomes |

## 🎯 Trajectoire publique

```mermaid
flowchart LR
  A["01 · Socle<br/>vitrine et laboratoire"] --> B["02 · Qualifier<br/>interfaces et preuves"]
  B --> C["03 · Consolider<br/>utilisabilité et qualité"]
  C --> D["04 · Ouvrir<br/>les briques admissibles"]
  classDef done fill:#238636,color:#fff,stroke:#14532d
  classDef next fill:#b91f35,color:#fff,stroke:#24292f
  class A done
  class B next
```

| Horizon | Objectif publiable | Condition |
|---|---|---|
| **Actuel** | Maintenir ATRIUM et rendre OFFICINA accueillant | Site consultable, missions clairement décrites |
| **Prochain** | Améliorer interfaces, documentation et reproductions | Contrôles observables et revues indépendantes |
| **Ensuite** | Ouvrir des briques autonomes pertinentes | Provenance, licence, confidentialité et qualification vérifiées |
| **En continu** | Mesurer, corriger, simplifier | Aucune publication automatique de R&D privée |

## 🧪 Contribuer maintenant avec OFFICINA

Au 31 décembre 2026, huit tickets publics sont ouverts, dont un ticket de coordination. Une PR en brouillon reste à qualifier.

| Mission | Domaine |
|---|---|
| [#7 — reproductions multiplateformes](https://github.com/suvorovpravda/Forge-3967-Labs/issues/7) | Tests Windows/macOS |
| [#3 — interface accessible](https://github.com/suvorovpravda/Forge-3967-Labs/issues/3) | UX et accessibilité |
| [#11 — liaison WebAssembly](https://github.com/suvorovpravda/Forge-3967-Labs/issues/11) | Rust/WASM |
| [#14 — banc de mesure](https://github.com/suvorovpravda/Forge-3967-Labs/issues/14) | Performance reproductible |
| [#15 — preuves documentaires fictives](https://github.com/suvorovpravda/Forge-3967-Labs/issues/15) | Qualité des diagnostics |
| [#20 — dépendances et licences](https://github.com/suvorovpravda/Forge-3967-Labs/issues/20) | Provenance |
| [#21 — intégrité de fichiers fictifs](https://github.com/suvorovpravda/Forge-3967-Labs/issues/21) | Tests et intégrité |

[Programme de contribution #22](https://github.com/suvorovpravda/Forge-3967-Labs/issues/22) · [Roadmap détaillée OFFICINA](https://github.com/suvorovpravda/Forge-3967-Labs/blob/main/ROADMAP.md).

**Règle :** les jalons internes restent des objectifs de recherche, pas des produits déployés ni des promesses de performance. La recherche d'interopérabilité avec des interfaces tierces est distincte de toute distribution ou commercialisation ; chaque licence doit être respectée.

<details><summary>Historique des mises à jour</summary>

- 31/12/2026 : création de FORUM ; vitrine et feuille de route publiques.
- 31/12/2026 : OFFICINA conserve son dépôt historique et ses liens de contribution.
- 31/12/2026 : ATRIUM publie une nouvelle identité Provence, au service notamment des exploitations agricoles, viticoles, des élevages et des petites entreprises ; services à la carte et packs sur devis.

</details>


<a id="en-roadmap"></a>
# FORUM · Public roadmap — English

**One shared direction. Specialized systems. Verifiable results.** [FORUM](README.md) · [Contribute](CONTRIBUTING.md) · [Publication charter](PUBLICATION.md). Edition: 31 December 2026. Statuses are qualitative, without artificial progress estimates or promised timelines.

| System | Public status | Direction |
|---|---|---|
| ATRIUM | 🟢 [Provence website online](https://ardoise-associes.ch/); [offer](https://ardoise-associes.ch/tarifs.html#packs-geres) | Simplify journeys, improve accessibility and verify mobile |
| VULCANUS | 🟠 Internal development | Improve reliability, reversible maintenance and workstation reproducibility |
| SIBYLLA | 🟠 Internal research | Local, privacy-respecting AI use |
| PRÆTOR | 🟠 Private research | Quantitatively verifiable diagnostics |
| VOX | 🟠 Independent research | Voice reliability and documented AI connectors, no unauthorized integration |
| LIMEN | 🟠 Non-commercial research | Audit the native WacOS island; targeted contributions only, no reuse outside licence |
| OFFICINA | 🟢 Open laboratory | Build, test and document standalone components |

### Public trajectory

1. Foundation: website and laboratory; maintain accessible ATRIUM and welcoming OFFICINA with clearly described missions.
2. Qualification: improve interfaces, documentation and reproduction; observable checks and independent reviews.
3. Consolidation: usability and quality; release relevant standalone components after verifying provenance, licence, confidentiality and qualification.
4. Open eligible components; continually measure, correct and simplify. No automatic release of private R&D.

### Contribute now with OFFICINA

As of 31 December 2026, eight public issues were open, including coordination. One draft PR remained to be qualified.

| Mission | Area |
|---|---|
| [#7 Cross-platform reproduction](https://github.com/suvorovpravda/Forge-3967-Labs/issues/7) | Windows/macOS tests |
| [#3 Accessible interface](https://github.com/suvorovpravda/Forge-3967-Labs/issues/3) | UX and accessibility |
| [#11 WebAssembly binding](https://github.com/suvorovpravda/Forge-3967-Labs/issues/11) | Rust/WASM |
| [#14 Measurement bench](https://github.com/suvorovpravda/Forge-3967-Labs/issues/14) | Reproducible performance |
| [#15 Synthetic document evidence](https://github.com/suvorovpravda/Forge-3967-Labs/issues/15) | Diagnostic quality |
| [#20 Dependencies and licences](https://github.com/suvorovpravda/Forge-3967-Labs/issues/20) | Provenance |
| [#21 Synthetic file integrity](https://github.com/suvorovpravda/Forge-3967-Labs/issues/21) | Tests and integrity |

[Contribution programme #22](https://github.com/suvorovpravda/Forge-3967-Labs/issues/22) · [Detailed OFFICINA roadmap](https://github.com/suvorovpravda/Forge-3967-Labs/blob/main/ROADMAP.md).

Internal milestones are research objectives, not deployed products or performance promises. Interoperability research is distinct from distribution or commercial use; respect each licence.

Update history: 31/12/2026 — FORUM created (public overview and roadmap); OFFICINA retained its historic repository and contribution links; ATRIUM published the new Provence identity, notably serving agriculture, wine-growing, livestock and small businesses; individual services and managed packages are quoted separately.

<a id="ru-roadmap"></a>
# FORUM · Публичная дорожная карта — русский

**Единое направление. Специализированные системы. Проверяемые результаты.** [FORUM](README.md) · [Участие](CONTRIBUTING.md) · [Хартия публикации](PUBLICATION.md). Редакция от 31.12.2026. Статусы качественные, без искусственных процентов готовности и обещаний сроков.

| Система | Публичный статус | Направление |
|---|---|---|
| ATRIUM | 🟢 [Сайт Provence опубликован](https://ardoise-associes.ch/); [предложения](https://ardoise-associes.ch/tarifs.html#packs-geres) | Упростить пользовательские сценарии, улучшить доступность, проверить мобильные устройства |
| VULCANUS | 🟠 Внутренняя разработка | Повысить надёжность, обратимость обслуживания и воспроизводимость рабочих мест |
| SIBYLLA | 🟠 Внутренние исследования | Локальный ИИ с защитой конфиденциальности |
| PRÆTOR | 🟠 Закрытые исследования | Количественно проверяемая диагностика |
| VOX | 🟠 Независимые исследования | Надёжность голосового взаимодействия и документированные интеграции ИИ, без неразрешённых подключений |
| LIMEN | 🟠 Некоммерческие исследования | Аудит встроенной панели WacOS, целевые вклады в исходный проект, без использования вне лицензии |
| OFFICINA | 🟢 Открытая лаборатория | Разрабатывать, проверять и документировать автономные компоненты |

### Публичная траектория

1. Основа: сайт и лаборатория; поддерживать доступность ATRIUM и открытость OFFICINA, ясно формулировать задачи.
2. Проверка: улучшать интерфейсы, документацию и воспроизведение результатов; наблюдаемые проверки и независимый обзор.
3. Консолидация: удобство и качество; открывать подходящие автономные компоненты после проверки происхождения, лицензии, конфиденциальности и результатов испытаний.
4. Открывать допустимые компоненты; постоянно измерять, исправлять и упрощать. Никакой автоматической публикации закрытых исследований.

### Участие в OFFICINA

На 31.12.2026 было открыто восемь публичных issue, включая координационное. Один черновик PR ещё подлежит проверке.

| Задача | Область |
|---|---|
| [#7 Воспроизведение на разных платформах](https://github.com/suvorovpravda/Forge-3967-Labs/issues/7) | Тесты Windows/macOS |
| [#3 Доступный интерфейс](https://github.com/suvorovpravda/Forge-3967-Labs/issues/3) | UX и доступность |
| [#11 Связь с WebAssembly](https://github.com/suvorovpravda/Forge-3967-Labs/issues/11) | Rust/WASM |
| [#14 Измерительный стенд](https://github.com/suvorovpravda/Forge-3967-Labs/issues/14) | Воспроизводимая производительность |
| [#15 Синтетические документальные доказательства](https://github.com/suvorovpravda/Forge-3967-Labs/issues/15) | Качество диагностики |
| [#20 Зависимости и лицензии](https://github.com/suvorovpravda/Forge-3967-Labs/issues/20) | Происхождение |
| [#21 Целостность синтетических файлов](https://github.com/suvorovpravda/Forge-3967-Labs/issues/21) | Тесты и целостность |

[Программа участия #22](https://github.com/suvorovpravda/Forge-3967-Labs/issues/22) · [Подробная карта OFFICINA](https://github.com/suvorovpravda/Forge-3967-Labs/blob/main/ROADMAP.md).

Внутренние этапы — исследовательские цели, а не развёрнутые продукты или обещания производительности. Исследование совместимости с внешними интерфейсами отличается от распространения и коммерческого использования; соблюдайте каждую лицензию.

История: 31.12.2026 — создан FORUM (публичное представление и дорожная карта); OFFICINA сохранила исторический репозиторий и ссылки участия; ATRIUM опубликовал новую идентичность Provence, в частности для сельского хозяйства, виноградарства, животноводства и малого бизнеса; отдельные услуги и пакеты рассчитываются индивидуально.
