# Organisation · Organization · Организация

**ARDOISE & ASSOCIÉS** · Architecture fonctionnelle / Functional architecture / Функциональная архитектура

**XENIA / КСЕНИЯ** : direction opérationnelle. Les noms personnels sont des noms de fonction ; les titres latins historiques identifient les projets et fonctions. / Personal names label roles; historical Latin titles identify projects and functions. / Имена обозначают роли; исторические латинские названия — проекты и функции.

[Français](#fr) · [English](#en) · [Русский](#ru) · [État / Status](STATUS.md)

```mermaid
flowchart TB
    U["Ardoise3967<br/>Décision · Decision · Решение"] --> X["КСЕНИЯ · XENIA<br/>Direction opérationnelle"]
    X --> C["МАРК · CURSOR<br/>Orchestration"]
    X --> G["ВИКТОР · VIGIL<br/>Veille défensive"]
    C --> F["МАКСИМ · FABER<br/>Ingénierie"]
    C --> S["ПАВЕЛ · SCRIBA<br/>Relève locale"]
    C --> P["Pôles · Projects · Проекты"]
    P --> A["ЮЛИЯ · ATRIUM<br/>Interfaces"]
    P --> V["ВАЛЕРИЙ · VULCANUS<br/>Qualification"]
    P --> B["СЕРГЕЙ · SIBYLLA<br/>IA locale"]
    P --> L["АНТОН · LIMEN<br/>Îlot"]
    P --> O["КЛАВДИЯ · VOX<br/>Voix"]
    P --> R["КОНСТАНТИН · PRÆTOR<br/>Recherche"]
    P --> K["ЭМИЛИЯ · OFFICINA<br/>Contributions"]
    X --> J["НАТАЛИЯ · FORUM<br/>Communication"]
    classDef direction fill:#314D36,color:#F7F1E5,stroke:#C99238,stroke-width:2px
    classDef transverse fill:#AAB59A,color:#263831,stroke:#314D36
    classDef product fill:#F7F1E5,color:#263831,stroke:#8A907F
    class U,X direction
    class C,G,F,S,J transverse
    class P,A,V,B,L,O,R,K product
```

<a id="fr"></a>
## Français — pourquoi cette organisation ?

Notre objectif est de rendre l'ingénierie numérique plus fiable et compréhensible : une mission a un responsable de coordination, un périmètre, un livrable et une preuve. Les prénoms de rôle sont des formes russes de noms latins, à l'exception de Xenia, d'origine grecque. Les rôles désignent des fonctions logicielles et de supervision, non des personnes ni des équipes indépendantes. Le propriétaire conserve les décisions et autorisations.

| Niveau | Nom | Poste et mission | Avantage |
|---|---|---|---|
| Direction | **XENIA / КСЕНИЯ** | Coordination opérationnelle, priorisation, revue indépendante et synthèse des résultats. | Un point de reprise cohérent. |
| Transversal | **МАРК / Mark** · `CURSOR` | Orchestration des missions bornées, suivi de leurs états et remise des résultats en revue. | Continuité, sans doublons. |
| Transversal | **МАКСИМ / Maksim** · `FABER` | Développement, correctifs et tests dans un périmètre défini. | Travail reproductible, contrôlable. |
| Transversal | **ПАВЕЛ / Pavel** · `SCRIBA` | Relève locale supervisée, synthèse et propositions de correctifs. | Moins de dépendance aux ressources distantes. |
| Transversal | **ВИКТОР / Viktor** · `VIGIL` | Veille défensive, signalement d'anomalies et contrôle de disponibilité. | Alertes utiles, respect de la confidentialité. |
| Pôle | **ЮЛИЯ / Yulia** · `ATRIUM` | Site, interfaces, expérience utilisateur, accessibilité et direction artistique Provence. | Des outils lisibles, adaptés au terrain. |
| Pôle | **ВАЛЕРИЙ / Valéry** · `VULCANUS` | Qualification technique et maintenance réversible en laboratoire. | Détecter les régressions avant livraison. |
| Pôle | **СЕРГЕЙ / Sergueï** · `SIBYLLA` | Recherche IA privée et architecture local-first. | Maîtrise des données et portabilité. |
| Pôle | **АНТОН / Anton** · `LIMEN` | Recherche sur l'îlot dynamique et les interactions WacOS. | Accès unifié et rapide aux activités. |
| Pôle | **КЛАВДИЯ / Klavdia** · `VOX` | Recherche sur l'interface vocale, la transcription et le contrôle de confidentialité. | Interactions accessibles, contrôle utilisateur. |
| Pôle | **КОНСТАНТИН / Konstantin** · `PRÆTOR` | Recherche quantitative et diagnostics privés. | Évaluer avant de décider ; aucun service financier. |
| Pôle | **ЭМИЛИЯ / Emilia** · `OFFICINA` | Laboratoire public de composants autonomes et contributions. | Partage et validation reproductible. |
| Vitrine | **НАТАЛИЯ / Natalia** · `FORUM` | Présenter les travaux publics, leur état et les modalités de contribution. | Transparence sans divulgation privée. |

**Nomenclature :** les anciennes appellations restent des identifiants techniques ; les nouveaux prénoms désignent des responsabilités fonctionnelles, non de nouveaux agents autonomes déjà déployés.

**Cycle de mission :** besoin → périmètre et critères → réalisation dans un environnement adapté → tests → revue indépendante → décision du propriétaire lorsque nécessaire → documentation. La bascule vers la relève locale est supervisée ; elle ne confère aucun accès supplémentaire. Les prototypes, les résultats vérifiés et les travaux en attente sont distingués. Aucune publication, fusion, modification sensible ni exécution financière automatique n'est impliquée par ce schéma. Les noms techniques, historiques et licences des dépôts restent inchangés.

<a id="en"></a>
## English — why this organization?

Our goal is reliable, understandable digital engineering: every task has a coordination owner, a scope, a deliverable and evidence. Role names are Russian forms of Latin names, except Xenia, of Greek origin. These names denote software and supervision functions, not people or independent teams. The owner retains decisions and authorizations.

| Level | Name | Role and mission | Benefit |
|---|---|---|---|
| Direction | **XENIA / КСЕНИЯ** | Operational coordination, prioritization, independent review and reporting. | One coherent point of continuity. |
| Cross-functional | **МАРК / Mark** · `CURSOR` | Orchestrate bounded tasks, track status and submit results for review. | Continuity without duplication. |
| Cross-functional | **МАКСИМ / Maksim** · `FABER` | Develop, fix and test within a defined scope. | Reproducible, reviewable work. |
| Cross-functional | **ПАВЕЛ / Pavel** · `SCRIBA` | Supervised local fallback, summarization and fix proposals. | Less dependence on remote resources. |
| Cross-functional | **ВИКТОР / Viktor** · `VIGIL` | Defensive monitoring, anomaly reporting and availability checks. | Useful alerts and privacy. |
| Project | **ЮЛИЯ / Yulia** · `ATRIUM` | Website, interfaces, UX, accessibility and Provence visual identity. | Readable tools built for real use. |
| Project | **ВАЛЕРИЙ / Valéry** · `VULCANUS` | Technical qualification and reversible maintenance in a laboratory. | Detect regressions before delivery. |
| Project | **СЕРГЕЙ / Sergueï** · `SIBYLLA` | Private AI research and local-first architecture. | Data control and portability. |
| Project | **АНТОН / Anton** · `LIMEN` | Research on WacOS dynamic island and interactions. | Fast, unified activity access. |
| Project | **КЛАВДИЯ / Klavdia** · `VOX` | Research on voice interfaces, transcription and privacy controls. | Accessible interactions with user control. |
| Project | **КОНСТАНТИН / Konstantin** · `PRÆTOR` | Private quantitative research and diagnostics. | Evaluate before deciding; no financial service. |
| Project | **ЭМИЛИЯ / Emilia** · `OFFICINA` | Public laboratory for standalone components and contributions. | Sharing and reproducible validation. |
| Showcase | **НАТАЛИЯ / Natalia** · `FORUM` | Present public work, status and contribution pathways. | Transparency without private disclosure. |

**Nomenclature:** previous labels remain technical identifiers; new personal names denote functional responsibilities, not additional autonomous agents already deployed.

**Task lifecycle:** need → scope and criteria → implementation in an appropriate environment → tests → independent review → owner decision where required → documentation. Local fallback is supervised and grants no additional access. Prototypes, verified results and open work are kept distinct. This diagram does not authorize automatic publication, merging, sensitive changes or financial execution. Repository technical names, history and licenses remain unchanged.

<a id="ru"></a>
## Русский — зачем такая организация?

Цель — надёжная и понятная цифровая инженерия: у каждой задачи есть координатор, границы, результат и доказательства. Имена ролей — русские формы латинских имён, кроме Ксении, имени греческого происхождения. Названия обозначают программные и контрольные функции, а не людей или независимые команды. Решения и разрешения остаются за владельцем.

| Уровень | Название | Роль и задача | Преимущество |
|---|---|---|---|
| Руководство | **XENIA / КСЕНИЯ** | Оперативная координация, приоритеты, независимая проверка и отчётность. | Единая точка управления. |
| Общая функция | **МАРК / Mark** · `CURSOR` | Координация ограниченных задач, отслеживание состояния и передача результатов на проверку. | Непрерывность без дублирования. |
| Общая функция | **МАКСИМ / Maksim** · `FABER` | Разработка, исправления и тестирование в заданных границах. | Воспроизводимая и проверяемая работа. |
| Общая функция | **ПАВЕЛ / Pavel** · `SCRIBA` | Контролируемый локальный резерв, анализ и предложения исправлений. | Меньшая зависимость от удалённых ресурсов. |
| Общая функция | **ВИКТОР / Viktor** · `VIGIL` | Защитный мониторинг, уведомления об аномалиях и проверка доступности. | Полезные уведомления и конфиденциальность. |
| Проект | **ЮЛИЯ / Yulia** · `ATRIUM` | Сайт, интерфейсы, доступность и визуальный стиль Прованса. | Понятные инструменты для практики. |
| Проект | **ВАЛЕРИЙ / Valéry** · `VULCANUS` | Техническая проверка и обратимое обслуживание в лаборатории. | Поиск регрессий до выпуска. |
| Проект | **СЕРГЕЙ / Sergueï** · `SIBYLLA` | Исследования частного ИИ и локальной архитектуры. | Контроль данных и переносимость. |
| Проект | **АНТОН / Anton** · `LIMEN` | Исследование динамического острова и взаимодействий WacOS. | Быстрый единый доступ к действиям. |
| Проект | **КЛАВДИЯ / Klavdia** · `VOX` | Исследование голосового интерфейса, распознавания речи и конфиденциальности. | Доступность и контроль пользователя. |
| Проект | **КОНСТАНТИН / Konstantin** · `PRÆTOR` | Частные количественные исследования и диагностика. | Оценка до решения; не финансовая услуга. |
| Проект | **ЭМИЛИЯ / Emilia** · `OFFICINA` | Открытая лаборатория автономных компонентов и вкладов. | Обмен опытом и воспроизводимая проверка. |
| Витрина | **НАТАЛИЯ / Natalia** · `FORUM` | Публичное представление работ, статуса и способов участия. | Прозрачность без раскрытия частных данных. |

**Номенклатура:** прежние названия остаются техническими идентификаторами; новые имена обозначают функциональную ответственность, а не уже развёрнутых автономных агентов.

**Цикл задачи:** потребность → границы и критерии → реализация в подходящей среде → тесты → независимая проверка → решение владельца при необходимости → документация. Локальный резерв работает под контролем и не получает дополнительных прав. Прототипы, проверенные результаты и незавершённые работы разделены. Схема не разрешает автоматические публикации, слияния, чувствительные изменения или финансовые операции. Технические имена, история и лицензии репозиториев не изменяются.

## Noms de référence · Reference names · Имена

| Русский | Transliteration | Latin root / Form | Alias |
|---|---|---|---|
| Ксения | Xenia | Greek Xenia | Direction |
| Марк | Mark | Marcus | CURSOR |
| Максим | Maksim | Maximus | FABER |
| Павел | Pavel | Paulus | SCRIBA |
| Виктор | Viktor | Victor | VIGIL |
| Юлия | Yulia | Julia | ATRIUM |
| Валерий | Valéry | Valerius | VULCANUS |
| Сергей | Sergueï | Sergius | SIBYLLA |
| Антон | Anton | Antonius | LIMEN |
| Клавдия | Klavdia | Claudia | VOX |
| Константин | Konstantin | Constantinus | PRÆTOR |
| Эмилия | Emilia | Aemilia | OFFICINA |
| Наталия | Natalia | Natalia | FORUM |

---

[FORUM](README.md) · [OFFICINA](https://github.com/suvorovpravda/Forge-3967-Labs) · [Charte de publication / Publication policy](PUBLICATION.md)
