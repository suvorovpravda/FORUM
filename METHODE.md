# La méthode Ardoise — Vision, organisation et feuille de route
# The Ardoise method — Vision, organization and roadmap
# Метод Ardoise — Видение, организация и план развития

**Ardoise & Associés · Recherche et développement · 2 janvier 2027**  
[Organisation et rôles / Organization and roles / Организация и роли](ORGANISATION.md) · [État vérifié / Verified status / Подтверждённое состояние](STATUS.md) · [Feuille de route / Roadmap / План](ROADMAP.md) · [Charte de publication / Publication policy / Правила публикации](PUBLICATION.md)

[FR](#fr) · [EN](#en) · [RU](#ru)

> **Un projet ne devient pas opérationnel parce qu'un agent l'annonce. Il le devient lorsque son résultat est contrôlé, reproductible et utile.** Notre vision est publique ; nos preuves sont présentées avec leur portée et leurs limites.

<a id="fr"></a>
## Français

### 1. Notre ambition : une ingénierie numérique humaine, indépendante et utile

Ardoise veut rapprocher l'intelligence artificielle des besoins concrets des indépendants, des petites entreprises et des métiers de terrain. Notre approche associe sobriété des interfaces, maîtrise des données, réparabilité et documentation. Elle ne cherche pas à multiplier les systèmes : elle cherche à faire coopérer les outils existants, à rendre leurs résultats vérifiables et à réduire le travail répétitif. L'utilisateur garde la décision, la propriété de ses données et la possibilité de reprendre la main.

### 2. Le Conseil Ardoise : des responsabilités, pas une promesse d'autonomie illimitée

| Fonction | Rôle | Contribution |
|---|---|---|
| Direction | **Xenia** | Priorisation, arbitrage, contrôle indépendant, synthèse et continuité |
| Coordination | **Oksana** | Clarification des missions, remontée de leur état, transmission des résultats |
| Ingénierie et relève | **Maksim, Pavel** | Développement contrôlé et aide locale aux travaux documentaires et techniques |
| Qualité et laboratoire | **Viktor, Alexeï** | Observation défensive, qualification en environnement de test, réversibilité |
| Produits et interfaces | **Alina, Dmitri, Ilya, Vera** | ATRIUM, SIBYLLA, LIMEN, VOX : interfaces accessibles, IA privée, interactions et voix |
| Recherche et ouverture | **Nikolaï, Boris, Sofia** | PRÆTOR : recherche privée ; OFFICINA : contributions ; FORUM : présentation et documentation |

Les rôles détaillés figurent dans [l'organisation du Conseil](ORGANISATION.md). Ces noms désignent des fonctions, pas treize salariés ou treize agents déjà autonomes et déployés.

### 3. Comment nous travaillons et nous améliorons

1. **Comprendre le besoin** : définir une mission bornée et un résultat observable ; refuser une demande ambiguë ou sans preuve de réussite.
2. **Choisir les ressources adaptées** : privilégier les outils locaux pour les tâches compatibles et les ressources distantes autorisées lorsqu'elles apportent une valeur mesurable. Éviter la saturation et les doublons.
3. **Construire sur une copie de travail** : tenir compte des travaux amont et des contributions existantes ; préserver l'historique, les licences et les fichiers de référence.
4. **Vérifier** : distinguer test statique, simulation, essai natif et validation d'usage. Un résultat absent, un échec ou une donnée inconnue ne valent pas une réussite.
5. **Décider et documenter** : une revue indépendante précède l'intégration. La mise en ligne n'intervient qu'après qualification du périmètre et autorisation appropriée.
6. **Apprendre** : documenter les défauts, mesurer les limitations, améliorer un point à la fois et vérifier la non-régression. Un blocage est un signal à traiter, pas une raison de gonfler le nombre de tâches.

Nous visons un suivi de l'activité compréhensible : mission, état, durée, résultat, erreur et prochaine action. Ce suivi doit se fonder sur des événements observés, jamais sur une activité supposée.

### 4. Ce qui est démontré aujourd'hui

- Des missions documentaires ont produit des résultats effectivement relus ; des résultats incomplets ont été refusés.
- Un essai local de lecture de carte a renvoyé un résultat exact. La clôture automatique et l'enchaînement général restent à qualifier.
- Des tests privés d'application et de retour arrière de correctifs d'interface ont été effectués ; ils ne constituent pas une validation graphique générale ni un déploiement.
- Les contributions de localisation WacOS sont construites sur l'amont et soumises avec les preuves disponibles ; leur acceptation dépend du mainteneur.
- Un tableau de suivi d'activité local a été ouvert et sa configuration inspectée ; un flux de traces complet reste à démontrer.

Voir [l'état courant](STATUS.md), [OFFICINA](https://github.com/suvorovpravda/Forge-3967-Labs) et [le fork de contribution WacOS](https://github.com/suvorovpravda/WacOS). Nous ne revendiquons ni autonomie permanente, ni revenu financier, ni disponibilité d'un service non qualifié.

### 5. Vers quoi nous allons — feuille de route prospective

**Toutes les lignes ci-dessous sont des objectifs ou des travaux internes. Aucun service futur n'est annoncé comme disponible.**

| Chantier | Objectif et raison | Approche envisagée | Condition avant publication |
|---|---|---|---|
| Coordination | Des travaux utiles et traçables sans relance permanente | Clarifier les responsabilités et les dépendances, tester la reprise et mesurer le débit réel | Résultats vérifiés, erreurs explicites, reprise et absence de doublons démontrées |
| Suivi visuel | Rendre compréhensible l'activité réelle des agents | Tableau local, état des missions et mesures de durée/erreur ; notification synthétique ; pas de diffusion de traces privées | Événements réels, fiabilité des alertes, confidentialité et lisibilité qualifiées |
| IA locale / SIBYLLA | Choisir le bon modèle selon la mission, limiter le coût et préserver les données | Bancs comparatifs sur matériels représentatifs, tâches multilingues et critères identiques | Exactitude, consommation, latence, intégration et limites documentées |
| ATRIUM | Services et interfaces accessibles aux métiers de terrain | Parcours devis lisibles, design responsive, accessibilité et mesures d'usage respectueuses des données | Recette sur appareils et résolutions représentatifs, aucun recouvrement critique |
| VULCANUS | Un laboratoire de qualification reproductible | Copies de test, compilations, contrôles et retours arrière documentés | Reproduction indépendante et séparation des environnements vérifiées |
| LIMEN / VOX / WacOS | Améliorer l'usage des interfaces, la localisation et les interactions vocales | Contributions ciblées respectant l'amont ; choix utilisateur du fournisseur IA et validation des interfaces officielles | Compilation, essais natifs, accessibilité, consentement et acceptation amont lorsque requis |
| OFFICINA / FORUM | Partager ce qui fonctionne et ce qui reste à faire | Guides FR/EN/RU, fiches de contribution, statut et exemples publics non sensibles | Sources, licence, portée et résultats vérifiés ; pas de secrets |
| PRÆTOR | Comprendre les contraintes économiques en recherche privée | Simulation et contrôles des coûts, des inconnues et de la conservation du capital | Preuves économiques suffisantes avant toute décision humaine ; aucune commercialisation ni promesse de rendement |
| Infrastructure future | Élargir la disponibilité et séparer les environnements de R&D | Étude d'un VPS chez **Infomaniak**, architecture sobre, sauvegardes et suivi des coûts | Revenus durables suffisants, budget approuvé, tests de confidentialité, récupération et exploitation |

Le VPS Infomaniak est **prévu, non provisionné**. L'hébergement à distance devra apporter une utilité réelle, sans sacrifier notre principe local-first. Il dépend des revenus de l'activité et d'une décision budgétaire responsable. Nous avançons par jalons de qualité, non par dates artificielles.

### 6. Public par principe, privé par nécessité

Nous publions la vision, l'organisation, les méthodes, les objectifs, les limites, les contributions et les résultats non sensibles qui peuvent être reproduits. Pour protéger les personnes et les projets, restent privés les identifiants, les données personnelles ou clients, les traces brutes, les fonds et données financiers privés, les informations de sécurité sensibles et les éléments soumis à des droits ou engagements de confidentialité. Cette séparation rend la démarche contrôlable sans mettre en danger l'exploitation.

---

<a id="en"></a>
## English

### Vision and organization

Ardoise & Associés aims to make digital engineering and private AI useful to independent professionals, small businesses and field-based occupations. We value accessible interfaces, ownership of data, repairability, predictable costs and reproducible evidence. We build on existing tools rather than multiplying them unnecessarily. People retain control and decision-making authority.

The [Ardoise Council](ORGANISATION.md) is a functional organization: Xenia coordinates and reviews; Oksana organizes bounded tasks and collects results; Maksim and Pavel support engineering and local review; Viktor and Alexeï support defensive observation and qualification; Alina, Dmitri, Ilya and Vera cover interfaces, private AI, Dynamic Island and voice; Nikolaï, Boris and Sofia cover private research, open contributions and public documentation. These names represent responsibilities, not a claim that thirteen independent agents are deployed.

### How we work and improve

Define a bounded task and measurable result; select appropriate authorized local or remote resources; work on reversible copies; distinguish static checks, simulations, native tests and user acceptance; independently review outcomes; publish only the validated scope. Failures and unknowns remain visible. We seek observable task states, timing, results and errors, not an impression of activity.

### Evidence and limits today

Documentary outputs have been reviewed, incomplete receipts rejected, and an exact local task-reading result demonstrated. General autonomous execution, automatic closure and recovery are not established. Reversible interface patches have passed static checks without general graphical qualification or deployment. WacOS localization contributions respect upstream and available evidence. A local activity dashboard has been opened and inspected; end-to-end live tracing is still to be demonstrated. See [verified status](STATUS.md).

### Prospective roadmap — not yet deployed

| Workstream | Why and intended approach | Release gate |
|---|---|---|
| Coordination | Clear responsibilities, dependencies, recovery tests and measured throughput | Verified results and recovery without duplicate work |
| Visible monitoring | Local task states, durations, errors and summary alerts | Accurate live events, alert delivery, privacy and usability |
| SIBYLLA / local AI | Compare models on equivalent multilingual tasks and representative hardware | Accuracy, latency, resource requirements and integration verified |
| ATRIUM | Accessible responsive interfaces and clear quote workflows | Native device and viewport acceptance |
| VULCANUS | Reproducible isolated qualification and reversible test copies | Independent reproduction and environment separation |
| LIMEN / VOX / WacOS | Targeted upstream-compatible interface, localization and voice research | Build, native tests, accessibility, consent and upstream approval where required |
| OFFICINA / FORUM | Trilingual guides, evidence and contribution records | Verified scope, attribution, licensing and non-sensitive content |
| PRÆTOR | Private economic research and simulation, preserving unknowns and capital constraints | Sufficient evidence before a human decision; no commercial offering or return guarantee |
| Future infrastructure | Explore an **Infomaniak VPS** for useful remote workloads, backups and cost control | Sustainable revenues, approved budget, privacy and recovery qualification |

The VPS is **planned, not provisioned**. Remote infrastructure is conditional on sustainable business income, not a prerequisite for the local-first approach. We will publish validated deliverables when they are ready, without arbitrary dates.

### Public by default, private by necessity

We share the vision, organization, methods, intentions, limits, contributions and non-sensitive reproducible findings. Credentials, personal or client data, raw private traces, private financial details, sensitive security information and material subject to confidentiality or third-party rights remain private. We do not claim a financial return, production availability, or autonomous execution without evidence.

---

<a id="ru"></a>
## Русский

### Видение и организация

Ardoise & Associés стремится сделать цифровую инженерию и частный ИИ полезными для независимых специалистов, малых предприятий и работников практических отраслей. Наши принципы: доступные интерфейсы, контроль данных, ремонтопригодность, разумные расходы и воспроизводимые доказательства. Мы используем существующие инструменты, сохраняя контроль и право решения за человеком.

[Совет Ardoise](ORGANISATION.md) — функциональная организация: Ксения координирует и проверяет; Оксана организует ограниченные задачи и собирает результаты; Максим и Павел помогают инженерии и локальной проверке; Виктор и Алексей отвечают за защитное наблюдение и квалификацию; Алина, Дмитрий, Илья и Вера работают над интерфейсами, частным ИИ, динамическим островом и голосом; Николай, Борис и София отвечают за частные исследования, открытые вклады и публичную документацию. Имена обозначают обязанности, а не утверждение о тринадцати развёрнутых автономных агентах.

### Как мы работаем и совершенствуемся

Определяем ограниченную задачу и измеримый результат; выбираем подходящие разрешённые локальные или удалённые ресурсы; работаем на обратимых копиях; различаем статическую проверку, моделирование, нативные испытания и приёмку; независимо проверяем результаты и публикуем лишь подтверждённый объём. Ошибки и неизвестные остаются видимыми. Нам нужны реальные состояния задач, время, результаты и ошибки, а не иллюзия активности.

### Сегодняшние доказательства и ограничения

Документальные результаты прочитаны и приняты, неполные подтверждения отклонены; локальное чтение карточки дало точный результат. Общая автономность, автоматическое завершение и восстановление пока не доказаны. Обратимые исправления интерфейса прошли статические проверки, но не общую графическую квалификацию и развёртывание. Вклады в локализацию WacOS учитывают оригинальный проект и имеющиеся доказательства. Локальная панель наблюдения открыта и проверена; полный поток событий ещё предстоит подтвердить. См. [подтверждённое состояние](STATUS.md).

### Перспективный план — не является развёрнутым сервисом

| Направление | Цель и предполагаемый подход | Условие публикации |
|---|---|---|
| Координация | Ясные обязанности, зависимости, испытания восстановления и измерение производительности | Подтверждённые результаты и восстановление без дублирования |
| Наблюдение | Локальные состояния, длительность, ошибки и краткие уведомления | Реальные события, доставка уведомлений, конфиденциальность и удобство |
| SIBYLLA / локальный ИИ | Сравнение моделей на одинаковых многоязычных задачах и типовом оборудовании | Точность, задержка, ресурсы и интеграция проверены |
| ATRIUM | Доступные адаптивные интерфейсы и понятные запросы предложений | Нативная проверка устройств и размеров экрана |
| VULCANUS | Воспроизводимая изолированная квалификация и обратимые тестовые копии | Независимое воспроизведение и разделение сред |
| LIMEN / VOX / WacOS | Совместимые с оригинальным проектом улучшения интерфейса, локализации и голоса | Сборка, нативные испытания, доступность, согласие и приёмка оригинального проекта при необходимости |
| OFFICINA / FORUM | Трёхъязычные руководства, доказательства и история вкладов | Проверены объём, авторство, лицензия и открытость данных |
| PRÆTOR | Частные экономические исследования и моделирование с сохранением неизвестных и ограничений капитала | Достаточные доказательства перед решением человека; без коммерческого предложения и обещаний доходности |
| Будущая инфраструктура | Изучение VPS **Infomaniak** для полезных удалённых задач, резервного копирования и контроля расходов | Устойчивый доход, утверждённый бюджет, проверка конфиденциальности и восстановления |

VPS **запланирован, но не создан**. Удалённая инфраструктура зависит от устойчивого дохода деятельности и не отменяет локальный подход. Проверенные результаты будут опубликованы по готовности, без искусственных сроков.

### Открытость по умолчанию, конфиденциальность по необходимости

Мы показываем видение, организацию, методы, планы, ограничения, вклады и воспроизводимые открытые результаты. Учётные данные, личная и клиентская информация, необработанные закрытые журналы, частные финансовые сведения, чувствительные сведения о безопасности и материалы с ограничениями прав остаются закрытыми. Мы не заявляем доходность, доступность сервиса или автономность без доказательств.

### Qualification locale / Local qualification / Локальная проверка (2027-01-02)

- **FR :** un essai fictif GenUI a affiché les deux valeurs attendues (2 et 3, total 5). OpenTelemetry a enregistré 17 événements de cette exécution de neuf secondes, sans erreur, dans son stockage local. Cette preuve valide l'affichage et la traçabilité d'un essai borné, pas l'autonomie de l'ensemble de la chaîne. Le raccord navigateur reste à qualifier dans un environnement séparé, sans compte personnel.
- **EN:** a synthetic GenUI trial displayed the expected values (2 and 3, total 5). OpenTelemetry recorded 17 events for the nine-second execution, with no error, in local storage. This establishes the display and trace of a bounded trial, not full pipeline autonomy. Browser integration remains to be qualified in a separate environment without personal accounts.
- **RU:** синтетическое испытание GenUI отобразило ожидаемые значения (2 и 3, сумма 5). OpenTelemetry записал 17 событий девятисекундного выполнения без ошибок в локальном хранилище. Это подтверждает отображение и трассировку ограниченного испытания, но не автономность всей цепочки. Интеграцию браузера ещё предстоит проверить в отдельной среде без личных аккаунтов.

---

[FORUM](README.md) · [OFFICINA](https://github.com/suvorovpravda/Forge-3967-Labs) · [WacOS](https://github.com/suvorovpravda/WacOS) · [Organisation](ORGANISATION.md) · [STATUS](STATUS.md)
