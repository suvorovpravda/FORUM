# Organisation · Organization · Организация

**ARDOISE & ASSOCIÉS** · Architecture fonctionnelle / Functional architecture / Функциональная архитектура

**La Table ronde / The Round Table / Круглый стол** — nomenclature principalement arthurienne, avec Xenia et Oksana à la direction et à l’orchestration. Xenia dirige la coordination ; les prénoms désignent des rôles et les appellations latines restent les identifiants historiques des projets. / Mostly Arthurian-inspired role names, with Xenia and Oksana at direction and orchestration; the Latin labels remain historical identifiers. / Имена преимущественно вдохновлены артуровскими легендами; Ксения руководит, Оксана координирует; латинские названия остаются историческими идентификаторами.

[Français](#fr) · [English](#en) · [Русский](#ru) · [État / Status](STATUS.md)

```mermaid
flowchart TB
    U["Ardoise3967<br/>Décision · Decision · Решение"] --> X["XENIA<br/>Direction opérationnelle"]
    X --> C["OKSANA · CURSOR<br/>Orchestration"]
    C --> G["CARADOC · VIGIL<br/>Veille défensive"]
    C --> F["GAUVAIN · FABER<br/>Ingénierie"]
    C --> S["BÉDIVÈRE · SCRIBA<br/>Relève locale"]
    C --> P["Pôles · Projects · Проекты"]
    P --> A["GUENIÈVRE · ATRIUM<br/>Interfaces"]
    P --> V["LANCELOT · VULCANUS<br/>Qualification"]
    P --> B["MERLIN · SIBYLLA<br/>IA locale"]
    P --> L["GALAHAD · LIMEN<br/>Îlot"]
    P --> O["YVAIN · VOX<br/>Voix"]
    P --> R["PERCEVAL · PRÆTOR<br/>Recherche"]
    P --> K["BOHORT · OFFICINA<br/>Contributions"]
    C --> J["TALIESIN · FORUM<br/>Communication"]
    classDef direction fill:#314D36,color:#F7F1E5,stroke:#C99238,stroke-width:2px
    classDef transverse fill:#AAB59A,color:#263831,stroke:#314D36
    classDef product fill:#F7F1E5,color:#263831,stroke:#8A907F
    class U,X direction
    class C,G,F,S,J transverse
    class P,A,V,B,L,O,R,K product
```

<a id="fr"></a>
## Français — pourquoi cette organisation ?

Notre objectif est de rendre l'ingénierie numérique plus fiable et compréhensible : une mission a un responsable de coordination, un périmètre, un livrable et une preuve. Les rôles désignent des fonctions logicielles et de supervision, non des personnes ni des équipes indépendantes. Le propriétaire conserve les décisions et autorisations.

| Niveau | Nom | Poste et mission | Avantage |
|---|---|---|---|
| Direction | **XENIA / КСЕНИЯ** | Coordination opérationnelle, priorisation, revue indépendante et synthèse des résultats. | Un point de reprise cohérent. |
| Transversal | **Oksana / Оксана** · `CURSOR` | Orchestration sous la direction de Xenia : répartition des missions autorisées, suivi de leurs états et remise des résultats à Xenia pour validation. | Continuité, sans doublons. |
| Transversal | **Gauvain / Гавейн** · `FABER` | Développement, correctifs et tests dans un périmètre défini. | Travail reproductible, contrôlable. |
| Transversal | **Bédivère / Бедивер** · `SCRIBA` | Relève locale supervisée, synthèse et propositions de correctifs. | Moins de dépendance aux ressources distantes. |
| Transversal | **Caradoc / Карадок** · `VIGIL` | Veille défensive, signalement d'anomalies et contrôle de disponibilité. | Alertes utiles, respect de la confidentialité. |
| Pôle | **Guenièvre / Гвиневра** · `ATRIUM` | Site, interfaces, expérience utilisateur, accessibilité et direction artistique Provence. | Des outils lisibles, adaptés au terrain. |
| Pôle | **Lancelot / Ланселот** · `VULCANUS` | Qualification technique et maintenance réversible en laboratoire. | Détecter les régressions avant livraison. |
| Pôle | **Merlin / Мерлин** · `SIBYLLA` | Recherche IA privée et architecture local-first. | Maîtrise des données et portabilité. |
| Pôle | **Galahad / Галахад** · `LIMEN` | Recherche sur l'îlot dynamique et les interactions WacOS. | Accès unifié et rapide aux activités. |
| Pôle | **Yvain / Ивейн** · `VOX` | Recherche sur l'interface vocale, la transcription et le contrôle de confidentialité. | Interactions accessibles, contrôle utilisateur. |
| Pôle | **Perceval / Персиваль** · `PRÆTOR` | Recherche quantitative et diagnostics privés. | Évaluer avant de décider ; aucun service financier. |
| Pôle | **Bohort / Борс** · `OFFICINA` | Laboratoire public de composants autonomes et contributions. | Partage et validation reproductible. |
| Vitrine | **Taliesin / Талиесин** · `FORUM` | Présenter les travaux publics, leur état et les modalités de contribution. | Transparence sans divulgation privée. |

**Nomenclature :** les anciennes appellations restent des identifiants techniques ; les prénoms désignent des responsabilités fonctionnelles, non de nouveaux agents autonomes déjà déployés.

**Cycle de mission :** besoin → périmètre et critères → réalisation dans un environnement adapté → tests → revue indépendante → décision du propriétaire lorsque nécessaire → documentation. La bascule vers la relève locale est supervisée ; elle ne confère aucun accès supplémentaire. Les prototypes, les résultats vérifiés et les travaux en attente sont distingués. Aucune publication, fusion, modification sensible ni exécution financière automatique n'est impliquée par ce schéma. Les noms techniques, historiques et licences des dépôts restent inchangés.

<a id="en"></a>
## English — why this organization?

Our goal is reliable, understandable digital engineering: every task has a coordination owner, a scope, a deliverable and evidence. These names denote software and supervision functions, not people or independent teams. The owner retains decisions and authorizations.

| Level | Name | Role and mission | Benefit |
|---|---|---|---|
| Direction | **XENIA / КСЕНИЯ** | Operational coordination, prioritization, independent review and reporting. | One coherent point of continuity. |
| Cross-functional | **Oksana / Оксана** · `CURSOR` | Orchestrate under Xenia’s direction: distribute authorized bounded tasks, track status and submit results to Xenia for validation. | Continuity without duplication. |
| Cross-functional | **Gauvain / Гавейн** · `FABER` | Develop, fix and test within a defined scope. | Reproducible, reviewable work. |
| Cross-functional | **Bédivère / Бедивер** · `SCRIBA` | Supervised local fallback, summarization and fix proposals. | Less dependence on remote resources. |
| Cross-functional | **Caradoc / Карадок** · `VIGIL` | Defensive monitoring, anomaly reporting and availability checks. | Useful alerts and privacy. |
| Project | **Guenièvre / Гвиневра** · `ATRIUM` | Website, interfaces, UX, accessibility and Provence visual identity. | Readable tools built for real use. |
| Project | **Lancelot / Ланселот** · `VULCANUS` | Technical qualification and reversible maintenance in a laboratory. | Detect regressions before delivery. |
| Project | **Merlin / Мерлин** · `SIBYLLA` | Private AI research and local-first architecture. | Data control and portability. |
| Project | **Galahad / Галахад** · `LIMEN` | Research on WacOS dynamic island and interactions. | Fast, unified activity access. |
| Project | **Yvain / Ивейн** · `VOX` | Research on voice interfaces, transcription and privacy controls. | Accessible interactions with user control. |
| Project | **Perceval / Персиваль** · `PRÆTOR` | Private quantitative research and diagnostics. | Evaluate before deciding; no financial service. |
| Project | **Bohort / Борс** · `OFFICINA` | Public laboratory for standalone components and contributions. | Sharing and reproducible validation. |
| Showcase | **Taliesin / Талиесин** · `FORUM` | Present public work, status and contribution pathways. | Transparency without private disclosure. |

**Nomenclature:** previous labels remain technical identifiers; Role names denote functional responsibilities, not additional autonomous agents already deployed.

**Task lifecycle:** need → scope and criteria → implementation in an appropriate environment → tests → independent review → owner decision where required → documentation. Local fallback is supervised and grants no additional access. Prototypes, verified results and open work are kept distinct. This diagram does not authorize automatic publication, merging, sensitive changes or financial execution. Repository technical names, history and licenses remain unchanged.

<a id="ru"></a>
## Русский — зачем такая организация?

Цель — надёжная и понятная цифровая инженерия: у каждой задачи есть координатор, границы, результат и доказательства. Названия обозначают программные и контрольные функции, а не людей или независимые команды. Решения и разрешения остаются за владельцем.

| Уровень | Название | Роль и задача | Преимущество |
|---|---|---|---|
| Руководство | **XENIA / КСЕНИЯ** | Оперативная координация, приоритеты, независимая проверка и отчётность. | Единая точка управления. |
| Общая функция | **Oksana / Оксана** · `CURSOR` | Координация под руководством Ксении: распределение разрешённых ограниченных задач, отслеживание состояния и передача результатов Ксении на проверку. | Непрерывность без дублирования. |
| Общая функция | **Gauvain / Гавейн** · `FABER` | Разработка, исправления и тестирование в заданных границах. | Воспроизводимая и проверяемая работа. |
| Общая функция | **Bédivère / Бедивер** · `SCRIBA` | Контролируемый локальный резерв, анализ и предложения исправлений. | Меньшая зависимость от удалённых ресурсов. |
| Общая функция | **Caradoc / Карадок** · `VIGIL` | Защитный мониторинг, уведомления об аномалиях и проверка доступности. | Полезные уведомления и конфиденциальность. |
| Проект | **Guenièvre / Гвиневра** · `ATRIUM` | Сайт, интерфейсы, доступность и визуальный стиль Прованса. | Понятные инструменты для практики. |
| Проект | **Lancelot / Ланселот** · `VULCANUS` | Техническая проверка и обратимое обслуживание в лаборатории. | Поиск регрессий до выпуска. |
| Проект | **Merlin / Мерлин** · `SIBYLLA` | Исследования частного ИИ и локальной архитектуры. | Контроль данных и переносимость. |
| Проект | **Galahad / Галахад** · `LIMEN` | Исследование динамического острова и взаимодействий WacOS. | Быстрый единый доступ к действиям. |
| Проект | **Yvain / Ивейн** · `VOX` | Исследование голосового интерфейса, распознавания речи и конфиденциальности. | Доступность и контроль пользователя. |
| Проект | **Perceval / Персиваль** · `PRÆTOR` | Частные количественные исследования и диагностика. | Оценка до решения; не финансовая услуга. |
| Проект | **Bohort / Борс** · `OFFICINA` | Открытая лаборатория автономных компонентов и вкладов. | Обмен опытом и воспроизводимая проверка. |
| Витрина | **Taliesin / Талиесин** · `FORUM` | Публичное представление работ, статуса и способов участия. | Прозрачность без раскрытия частных данных. |

**Номенклатура:** прежние названия остаются техническими идентификаторами; имена обозначают функциональную ответственность, а не уже развёрнутых автономных агентов.

**Цикл задачи:** потребность → границы и критерии → реализация в подходящей среде → тесты → независимая проверка → решение владельца при необходимости → документация. Локальный резерв работает под контролем и не получает дополнительных прав. Прототипы, проверенные результаты и незавершённые работы разделены. Схема не разрешает автоматические публикации, слияния, чувствительные изменения или финансовые операции. Технические имена, история и лицензии репозиториев не изменяются.

## Noms de référence · Reference names · Имена

| Nom | Русский | Alias historique / Historical alias |
|---|---|---|
| Xenia | Ксения | Direction |
| Oksana | Оксана | CURSOR |
| Gauvain | Гавейн | FABER |
| Bédivère | Бедивер | SCRIBA |
| Caradoc | Карадок | VIGIL |
| Guenièvre | Гвиневра | ATRIUM |
| Lancelot | Ланселот | VULCANUS |
| Merlin | Мерлин | SIBYLLA |
| Galahad | Галахад | LIMEN |
| Yvain | Ивейн | VOX |
| Perceval | Персиваль | PRÆTOR |
| Bohort | Борс | OFFICINA |
| Taliesin | Талиесин | FORUM |

---

[FORUM](README.md) · [OFFICINA](https://github.com/suvorovpravda/Forge-3967-Labs) · [Charte de publication / Publication policy](PUBLICATION.md)
