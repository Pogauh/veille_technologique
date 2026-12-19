# Veille Java / Architecture hexagonale / C4

> Flux RSS : https://pogauh.github.io/veille_technologique/feed.xml


## 2026-12-19

**Résumé du jour.** Journée calme (samedi) : le cycle de correctifs Spring du 17-18 décembre se poursuit. Spring Cloud 2026.0.1 corrige plusieurs failles (Config Server, Gateway) et Spring AI 2.1.1/2.0.4 traite trois CVE. Deux avis Spring non encore relayés : traversée de chemin FreeMarker (Framework) et fuite de cache dans Spring Cloud Gateway. Peu de signaux fiables sur le thème hexagonal et C4 aujourd'hui.


### Java

#### [Spring Tools 5.5 : donner aux agents de code une vue applicative de Spring](https://spring.io/blog/2026/12/17/spring-tools-for-all-your-agents)
*spring.io · publié le 2026-12-17 · confiance : élevée · action : lire*

Martin Lippert montre dix requêtes pour des agents de code (Claude Code, Copilot CLI, Codex, OpenCode) qui s'appuient sur Spring Tools : validation de configuration, migration vers Spring Boot 4.2, recherche de points d'entrée ou de beans. L'article signale aussi des limites, un agent n'affichant pas un diagnostic remonté aux autres.

**Pourquoi c'est important :** Piste concrète pour outiller les migrations Spring Boot avec des agents, article de l'éditeur donc partisan.


### Sécurité

#### [Spring Cloud 2026.0.1 : correctifs de sécurité Config Server et Gateway](https://spring.io/blog/2026/12/18/spring-cloud-2026-0-1-has-been-released)
*spring.io · publié le 2026-12-18 · confiance : élevée · action : migrer*

La release Spring Cloud 2026.0.1 (Paddington), construite sur Spring Boot 4.2.1, met à jour Commons, Config, Gateway, Consul et OpenFeign. Elle corrige un contournement de la vérification de signature des webhooks dans Config Server, une traversée de chemin dans la gestion gRPC de Gateway et un risque de déni de service lié à la mémoire. Les numéros de CVE ne sont pas détaillés ici.

**Pourquoi c'est important :** Les équipes qui utilisent Config Server ou Gateway doivent planifier la montée de version rapidement.

#### [Spring AI 2.1.1 et 2.0.4 : trois CVE corrigées et SDK mis à jour](https://spring.io/blog/2026/12/18/spring-ai-2-1-1-and-2-0-4-available-now)
*spring.io · publié le 2026-12-18 · confiance : élevée · action : migrer*

Spring AI 2.1.1 (sur Boot 4.2.1) et 2.0.4 (sur Boot 4.1.4) corrigent CVE-2026-59490, CVE-2026-59491 et CVE-2026-59493. Les versions mettent aussi à jour le SDK MCP Java, le SDK Anthropic Java 3.18.0 et le SDK Google GenAI 2.7.0, et corrigent plusieurs bugs de streaming et d'observabilité.

**Pourquoi c'est important :** Montée de version recommandée pour tout projet Spring AI en production à cause des trois CVE.

#### [CVE-2026-123896 : traversée de chemin via SpringTemplateLoader (FreeMarker)](https://spring.io/security/cve-2026-123896)
*spring.io · publié le 2026-12-17 · confiance : élevée · action : corriger*

Spring Framework, intégration FreeMarker : un contrôleur qui renvoie un nom de vue construit à partir d'une entrée non fiable permet à des séquences encodées en pourcentage de sortir du répertoire de templates. Gravité moyenne. Versions concernées : 7.1.0, 7.0.0 à 7.0.11, 6.2.x et antérieures ; correctifs OSS : 7.1.1 et 7.0.12 (les branches 6.x et 5.3 ne sont corrigées qu'en support entreprise).

**Pourquoi c'est important :** À vérifier si des noms de vues dépendent d'entrées utilisateur ; sinon l'application n'est pas touchée.

#### [CVE-2026-123901 : fuite de réponses du cache local de Spring Cloud Gateway](https://spring.io/security/cve-2026-123901)
*spring.io · publié le 2026-12-17 · confiance : élevée · action : corriger*

Le filtre de cache de réponse local de Spring Cloud Gateway peut renvoyer à un client une réponse générée pour un autre. Gravité moyenne. Versions concernées : 5.1.0, 5.0.0 à 5.0.5, 4.3.0 à 4.3.7 et 4.0.0 à 4.2.11 ; correctifs OSS : 5.1.1 et 5.0.6. Contournement : désactiver le cache sur les routes spécifiques à un client ou envoyer Cache-Control: no-store.

**Pourquoi c'est important :** Risque de fuite de données entre utilisateurs si le cache local est activé sur la passerelle.


## 2026-12-18

**Résumé du jour.** Vague d'avis de sécurité Spring publiée le 17 décembre : une faille critique dans spring-ldap-test (serveur LDAP embarqué exposé sur toutes les interfaces) et plusieurs failles HIGH (Spring Framework, Spring Integration, Spring Cloud Commons). Spring durcit aussi la gestion des en-têtes Forwarded / X-Forwarded-*. Rien de notable aujourd'hui sur l'architecture hexagonale ou C4 dans les sources primaires consultées.


### Java

#### [Spring renforce la gestion des en-têtes Forwarded et X-Forwarded-*](https://spring.io/blog/2026/12/17/forwarded-headers-safer-defaults)
*spring.io · publié le 2026-12-17 · confiance : élevée · action : migrer*

Suite à un signalement : de nombreux proxys ignorent l'en-tête Forwarded (RFC 7239), ce qui rend son traitement risqué. Spring Framework 7.1 permet de n'utiliser qu'un seul type d'en-tête, avec X-Forwarded-Prefix désactivé par défaut (rétroporté en 7.0.9). Spring Boot 4.2 regroupe les réglages sous server.request.header.forwarded et déprécie server.forward-headers-strategy.

**Pourquoi c'est important :** Il faut choisir explicitement le type d'en-tête et s'assurer que le proxy en bordure nettoie les en-têtes clients.

#### [Spring Batch 6.1.1 et 6.0.7 disponibles](https://spring.io/blog/2026/12/17/spring-batch-6)
*spring.io · publié le 2026-12-17 · confiance : élevée · action : surveiller*

Versions correctives de Spring Batch publiées sur Maven Central : 6.1.1 et 6.0.7. L'annonce se limite à mentionner des corrections de bugs, des améliorations, de la documentation et des mises à jour de dépendances ; le détail figure dans les notes de version GitHub.

**Pourquoi c'est important :** Mise à jour de routine pour les équipes utilisant Spring Batch 6.


### Sécurité

#### [CVE-2026-59455 : serveur LDAP embarqué de Spring LDAP exposé sur toutes les interfaces](https://spring.io/security/cve-2026-59455)
*spring.io · publié le 2026-12-17 · confiance : élevée · action : corriger*

Composant : spring-ldap-test (ApacheDS embarqué), gravité critique. Le serveur écoute sur toutes les interfaces avec accès anonyme, ce qui expose un annuaire pouvant contenir des données issues de la production. Versions touchées : 4.2.0, 4.1.0 à 4.1.3, 4.0.0 à 4.0.7 et lignes 3.x/2.4. Correctifs open source : 4.2.1, 4.1.4, 4.0.8 ; les lignes plus anciennes sont réservées au support entreprise. Contournement : filtrer le port par pare-feu.

**Pourquoi c'est important :** Un environnement de test ou de CI utilisant spring-ldap-test peut être accessible depuis le réseau : à corriger ou isoler rapidement.

#### [CVE-2026-123897 : déni de service dans Spring Framework via l'auto-croissance des collections](https://spring.io/security/cve-2026-123897)
*spring.io · publié le 2026-12-17 · confiance : élevée · action : corriger*

Composant : Spring Framework, gravité haute. Un DataBinder configuré en accès direct aux champs ne limite pas l'auto-croissance des tableaux et listes, ce qui permet d'épuiser le heap. Touchées : 7.0.0 à 7.0.10.1, 6.2.0 à 6.2.21 et lignes antérieures. Correctif open source : 7.0.11 ; les lignes 6.x et 5.x passent par le support entreprise. Désactiver autoGrowNestedPaths seul ne suffit pas.

**Pourquoi c'est important :** Vérifier les @InitBinder qui appellent initDirectFieldAccess() sur des données non fiables, puis monter en 7.0.11.

#### [CVE-2026-123882 : liste d'autorisation de désérialisation JSON contournable dans Spring Integration](https://spring.io/security/cve-2026-123882)
*spring.io · publié le 2026-12-17 · confiance : élevée · action : corriger*

Composant : Spring Integration (utilitaires Jackson), gravité haute. L'allowlist ne contrôle que la classe de base du type ID : les tableaux sont acceptés d'office et les types génériques ne sont pas vérifiés, ce qui permet d'instancier des classes exclues. Touchées : 7.2.0, 7.1.0-7.1.3, 7.0.0-7.0.8, 6.5.x, 6.4.x. Correctifs open source : 7.2.1, 7.1.4, 7.0.9.

**Pourquoi c'est important :** Concerne les équipes qui désérialisent du JSON typé via Spring Integration : mise à jour nécessaire.

#### [CVE-2026-123883 : l'allowlist d'environnement ne protège pas l'endpoint busenv de Spring Cloud Bus](https://spring.io/security/cve-2026-123883)
*spring.io · publié le 2026-12-17 · confiance : élevée · action : corriger*

Composant : Spring Cloud Commons, gravité haute. Le correctif précédent (CVE-2026-59284) a ajouté une allowlist pour /actuator/env, mais l'endpoint équivalent busenv de Spring Cloud Bus permet toujours de modifier l'environnement sans ce contrôle. Touchées : 5.1.0, 5.0.3 à 5.0.5, 4.3.4, 4.2.7, 3.1.11. Correctifs open source : 5.1.1 et 5.0.6.

**Pourquoi c'est important :** Les architectures utilisant Spring Cloud Bus doivent mettre à jour ou restreindre l'accès à busenv.


## 2026-12-11

**Résumé du jour.** Journée calme. Spring publie la seconde partie de sa série sur les secrets et certificats gérés avec Spring Vault (renouvellement automatique, SslBundle, mTLS). Aucune nouvelle alerte de sécurité repérée. Sources infoq.com et inside.java inaccessibles depuis la session : couverture JDK partielle.


### Java

#### [Spring Vault : certificats TLS gérés et renouvelés automatiquement](https://spring.io/blog/2026/12/10/vault-managed-certificates)
*spring.io · publié le 2026-12-10 · confiance : élevée · action : tester*

Mark Paluch présente ManagedCertificate et CertificateContainer, qui lient une demande de certificat à son rôle Vault et planifient le renouvellement avant expiration. Spring Cloud Vault expose des SslBundle configurables par propriétés, avec un seuil d'expiration réglable, et l'article illustre le mTLS avec Spring Security X.509.

**Pourquoi c'est important :** Permet d'automatiser la rotation des certificats TLS et mTLS dans les applications Spring Boot utilisant Vault.


## 2026-12-10

**Résumé du jour.** Alerte sécurité : CVE-2026-123885 (RCE via JMX, gravité haute) dans Spring Tools, corrigée par Spring Tools 5.5.0 et la version 2.5.0 pour VS Code. Spring Tools 5.5.0 enrichit aussi le support des agents IA. Côté Spring AI, un article détaille ModelGraphAgent, des agents modélisés comme graphes typés. Aucune actualité notable aujourd'hui sur l'architecture hexagonale ni C4.


### Java

#### [Spring Tools 5.5.0 : vue de structure logique et support des agents IA](https://spring.io/blog/2026/12/09/spring-tools-5-5-0-released)
*spring.io · publié le 2026-12-09 · confiance : élevée · action : migrer*

La version 5.5.0 enrichit la vue Logical Structure, qui montre les éléments des dépendances et met en évidence les changements, y compris ceux faits par un agent. Le plugin Claude Code progresse et des variantes existent pour Codex, Copilot CLI et OpenCode. La distribution passe à Eclipse 2026-12 et corrige la CVE-2026-123885.

**Pourquoi c'est important :** Version à installer en priorité pour le correctif de sécurité, avec des gains d'outillage au quotidien.

#### [Spring AI : ModelGraphAgent, des agents modélisés comme graphes typés](https://spring.io/blog/2026/12/09/spring-ai-modelgraphagent)
*spring.io · publié le 2026-12-09 · confiance : élevée · action : lire*

Eric Bottard présente ModelGraphAgent : nœuds (appels de modèle, outils, fonctions Java, sous-agents) et arêtes forment un graphe typé vérifié à la compilation. Parallélisme, hooks et checkpoints permettent la reprise après incident et les pauses avec validation humaine. L'auteur précise qu'un simple appel de code reste préférable quand le flux de contrôle n'est pas le difficile.

**Pourquoi c'est important :** Utile pour structurer proprement des workflows d'agents dans une application Spring.


### Sécurité

#### [CVE-2026-123885 : exécution de code à distance via JMX dans Spring Tools](https://spring.io/security/cve-2026-123885)
*spring.io · publié le 2026-12-09 · confiance : élevée · action : corriger*

Faille de gravité haute : exécution de code à distance via JMX lorsque des applications Spring Boot sont lancées depuis Spring Tools avec le mode d'informations en direct activé. Concerne Spring Tools pour Eclipse 5.4.1 et antérieures, et pour VS Code/Cursor/Theia 2.4.1 et antérieures. Correctifs : 5.5.0 et 2.5.0 ; contournement : désactiver le mode live information.

**Pourquoi c'est important :** Les postes de développement exécutant des applications depuis l'IDE sont exposés ; la mise à jour est rapide.


## 2026-12-09

**Résumé du jour.** Journée calme. Seule nouveauté vérifiée à la source : l'expérimentation spring-compose-html, qui permet de rendre du HTML côté serveur avec Spring à partir de fonctions Kotlin composables. Aucune alerte de sécurité nouvelle identifiée sur la fenêtre.


### Java

#### [spring-compose-html : rendu HTML serveur typé avec Spring et Compose HTML](https://spring.io/blog/2026/12/08/fullstack-rendering-with-spring-and-compose-html)
*spring.io · publié le 2026-12-08 · confiance : élevée · action : surveiller*

Sébastien Deleuze présente une intégration expérimentale entre Spring (MVC ou WebFlux) et Compose HTML pour produire du HTML côté serveur via des fonctions Kotlin composables, avec hydratation optionnelle côté client. Le reste de l'application peut rester en Java. Les bibliothèques ne sont pas publiées (0.1.0-SNAPSHOT à compiler soi-même) et les API vont évoluer ; les gains de performance annoncés face à Thymeleaf sont issus d'un benchmark de l'auteur.

**Pourquoi c'est important :** Piste de moteur de rendu alternatif aux templates classiques, à garder à l'œil mais trop précoce pour un usage en production.


## 2026-12-05

**Résumé du jour.** Samedi calme. Côté sécurité, la faille « Java4Shell » (CVE-2026-114938) est désormais documentée avec identifiant et versions correctives, mais seulement via des sources secondaires : à recouper avec l'avis Oracle. Côté Spring, un billet pratique sur la gestion des secrets dynamiques avec Spring Vault.


### Java

#### [Spring Vault : l'API ManagedSecret revisitée pour la rotation des secrets](https://spring.io/blog/2026/12/04/vault-managed-secrets-revisited)
*spring.io · publié le 2026-12-04 · confiance : élevée · action : lire*

Mark Paluch présente l'API ManagedSecret, apparue avec Spring Vault 4.1 : on y déclare un secret et le code appelé à chaque création ou rotation. Une extension UsernamePassword facilite les identifiants dynamiques de base de données. Le billet signale un piège au démarrage lié à l'import Config Data. Première partie d'une série de deux.

**Pourquoi c'est important :** Utile pour les équipes qui font tourner des identifiants de base de données sans redémarrer leurs applications Spring.


### Sécurité

#### [Java4Shell (CVE-2026-114938) : versions touchées et correctifs annoncés, à recouper](https://watchtowr.com/intelligence/java4shell-cve-2026-114938-faq/)
*watchtowr.com · publié le 2026-12-04 · confiance : faible · action : corriger*

Faille d'écriture hors limites dans le décodeur Base64 accéléré du JDK, pouvant mener à une exécution de code à distance (CVSS 3.1 de 8.1 selon les sources). Seraient touchés les JDK 17, 21, 25 et 27 ; correctifs annoncés : 17.0.21.1, 21.0.13.1, 25.0.5.1 et 27.0.1.1. Pas d'exploitation active signalée. Informations issues de sources secondaires, l'avis Oracle primaire n'a pas pu être consulté : confiance faible.

**Pourquoi c'est important :** Un JDK de production peut être concerné : il faut identifier les versions déployées et préparer la mise à jour dès confirmation Oracle.


## 2026-12-04

**Résumé du jour.** Journée calme. Le seul fait vérifié sur une source primaire est l'annonce de Spring AI Agent 0.8.0, un projet expérimental pour construire des agents typés en Java et Kotlin. Aucune alerte de sécurité nouvelle détectée sur Spring ni Jackson. Les sources OpenJDK, inside.java et InfoQ n'étaient pas joignables depuis cet environnement.


### Java

#### [Spring AI Agent 0.8.0 : fondations typées pour agents en Java et Kotlin](https://spring.io/blog/2026/12/03/spring-ai-agent-announcement)
*spring.io · publié le 2026-12-03 · confiance : élevée · action : surveiller*

L'équipe Spring présente Spring AI Agent 0.8.0, projet incubé dans spring-projects-experimental et bâti sur Spring AI 2.1. Il propose une abstraction Agent<I, O> typée, des graphes d'agents avec points d'interruption humaine, un support du protocole A2A et des extensions Kotlin. Une fusion dans Spring AI 3.0 est visée pour mai 2027.

**Pourquoi c'est important :** Premier aperçu de la direction que prendra Spring AI pour les agents ; à suivre avant tout choix d'architecture agentique.


## 2026-12-02

**Résumé du jour.** Journée calme. L'équipe Spring présente Stream-Source, une bibliothèque légère de streaming de données pensée pour les threads virtuels. Aucune nouvelle alerte de sécurité Spring n'a été publiée depuis le 19 novembre.


### Java

#### [Stream-Source : une bibliothèque de streaming de données adaptée aux threads virtuels](https://spring.io/blog/2026/12/01/stream-source-announcement)
*spring.io · publié le 2026-12-01 · confiance : élevée · action : surveiller*

L'équipe Spring annonce Stream-Source, une bibliothèque Java sans dépendance Spring (seulement JSpecify et SLF4J) qui fournit des briques de streaming adaptées aux threads virtuels. Elle exige Java 17 au minimum et en est à la version 0.8.0, avec une version 1.0 annoncée pour mai 2027.

**Pourquoi c'est important :** Une option à évaluer pour du streaming bloquant à grande échelle avec Loom, sans passer à une approche entièrement asynchrone.


## 2026-12-01

**Résumé du jour.** Journée calme. Spring AI 2.1 déprécie l'API ChatMemory au profit de la Session API, avec un guide de migration. Aucune nouvelle alerte de sécurité Spring publiée depuis le 19 novembre. Les sources inside.java et InfoQ étaient inaccessibles depuis cet environnement.


### Java

#### [Spring AI 2.1 : de ChatMemory vers la Session API](https://spring.io/blog/2026/11/30/spring-ai-chat-memory-to-session-api)
*spring.io · publié le 2026-11-30 · confiance : élevée · action : migrer*

Spring AI 2.1 déprécie ChatMemory, ses dépôts et MessageChatMemoryAdvisor, qui seront retirés en 3.0.0. La Session API conserve l'historique complet, appels d'outils compris, et ne présente au modèle qu'une vue compactée. Un identifiant de session devient obligatoire, les conversations existantes ne sont pas migrées et les sessions expirent après 60 jours par défaut.

**Pourquoi c'est important :** Les équipes utilisant la mémoire de conversation Spring AI doivent planifier la migration avant la 3.0.0.


## 2026-11-28

**Résumé du jour.** Journée calme (samedi, semaine de Thanksgiving). Deux failles critiques de Spring Boot publiées le 19/11 n'étaient pas encore dans la veille : contournement d'autorisation sur les endpoints Actuator et désactivation de la sécurité par défaut sur Cloud Foundry. Corrigées en 4.0.10 et 4.1.3. Côté JVM, la JEP 545 (ZGC) cible JDK 28 pour accélérer le démarrage.


### Java

#### [Podcast Spring : l'IA et l'avenir des montées de version logicielles](https://spring.io/blog/2026/11/26/a-bootiful-podcast-cora-iberkleid)
*spring.io · publié le 2026-11-26 · confiance : élevée · action : lire*

Josh Long reçoit Cora Iberkleid pour discuter de l'impact de l'IA sur les mises à jour, les correctifs et la sécurité des logiciels. Sont abordés des outils déterministes comme OpenRewrite, la chaîne d'approvisionnement logicielle et les SBOM. Contenu d'opinion sous forme d'entretien.

**Pourquoi c'est important :** Alimente la réflexion sur l'automatisation des migrations de versions Spring et Java.

#### [JEP 545 : ZGC prépare la mémoire hors du chemin de démarrage dans JDK 28](https://www.infoq.com/news/2026/11/jep-545-jdk-28/)
*infoq.com · publié le 2026-11-23 · confiance : moyenne · action : surveiller*

Selon InfoQ, la JEP 545 confie la préparation de la mémoire du tas à des threads concurrents, plafonnés à 25 % du CPU, afin d'accélérer démarrage et warmup. Les gains annoncés (jusqu'à 38 % au démarrage) dépendent en partie d'une option de dimensionnement adaptatif du tas, désactivée par défaut. Chiffres relayés par une source secondaire, non vérifiés dans la JEP elle-même.

**Pourquoi c'est important :** Peut réduire sensiblement le temps de démarrage des services Spring conteneurisés lorsque JDK 28 sera disponible (GA prévue en mars 2027).


### Sécurité

#### [Spring Boot : contournement d'autorisation sur les chemins Actuator (CVE-2026-59414)](https://spring.io/security/cve-2026-59414/)
*spring.io · publié le 2026-11-19 · confiance : élevée · action : corriger*

Les request matchers EndpointRequest et PathRequest peuvent gérer de façon incohérente la normalisation des chemins, laissant des chemins non protégés. Gravité critique. Versions touchées : 4.1.0 à 4.1.2, 4.0.0 à 4.0.9, 3.5.0 à 3.5.17, 3.0 à 3.4.18 et 2.7.35 et antérieures. Correctifs OSS : 4.0.10 et 4.1.3 ; les branches 3.x et 2.7 ne sont corrigées que sous support commercial.

**Pourquoi c'est important :** Une application Spring Security protégeant Actuator via ces matchers peut exposer des endpoints sensibles sans authentification.

#### [Spring Boot sur Cloud Foundry : sécurité servlet par défaut désactivée (CVE-2026-59411)](https://spring.io/security/cve-2026-59411/)
*spring.io · publié le 2026-11-19 · confiance : élevée · action : corriger*

L'autoconfiguration Cloud Foundry désactive la sécurité web par défaut des applications servlet utilisant Actuator. Gravité critique. Versions touchées : 4.1.0 à 4.1.2, 4.0.0 à 4.0.9, 3.5.0 à 3.5.17. Correctifs OSS : 4.0.10 et 4.1.3 ; 3.5.18 réservé au support commercial.

**Pourquoi c'est important :** Concerne uniquement les déploiements Cloud Foundry sans configuration de sécurité personnalisée, mais l'impact y est direct.


## 2026-11-27

**Résumé du jour.** Journée calme. Seul élément notable dans la fenêtre : un article du blog Spring sur l'API DecisionModel de Spring AI 2.1. Aucune alerte de sécurité nouvelle sur la période (les avis Spring du 19 novembre sont déjà hors fenêtre). Les sites openjdk.org et inside.java étaient inaccessibles depuis l'environnement d'exécution.


### Java

#### [Spring AI 2.1 : DecisionModel pour classifier, filtrer et juger avec probabilités](https://spring.io/blog/2026/11/26/spring-ai-decision-models-guardrails-judges)
*spring.io · publié le 2026-11-26 · confiance : élevée · action : lire*

Christian Tzolov présente l'API DecisionModel de Spring AI 2.1, une abstraction typée hors dialogue qui renvoie une réponse oui/non, un choix ou un score accompagné de probabilités. Elle cible la classification, les garde-fous et les évaluations par modèle juge.

**Pourquoi c'est important :** Utile aux équipes qui intègrent des LLM dans des applications Spring et veulent des décisions typées et testables plutôt que du texte libre.


## 2026-11-25

**Résumé du jour.** Journée calme : un seul élément retenu dans la fenêtre de 24 h. Spring AI 2.1 permet de mettre en pause une boucle d'appels d'outils pour obtenir une validation humaine, puis de la reprendre après un redémarrage. Aucune nouvelle alerte de sécurité Spring publiée depuis le 19 novembre ; inside.java et InfoQ n'étaient pas accessibles depuis cet environnement.


### Java

#### [Spring AI 2.1 : validation humaine des appels d'outils, avec reprise après redémarrage](https://spring.io/blog/2026/11/24/spring-ai-tool-call-confirmation-park-resume)
*spring.io · publié le 2026-11-24 · confiance : élevée · action : lire*

Spring AI 2.1 permet de marquer certains outils comme nécessitant une confirmation : la boucle d'appels s'interrompt uniquement sur ces appels et les renvoie à l'application. L'extension communautaire Spring AI Session Extensions (version 0.11.0, première version) enregistre cette pause dans le journal de session, de sorte qu'une autre instance puisse reprendre avec une décision d'autorisation ou de refus.

**Pourquoi c'est important :** Utile aux équipes qui exposent des actions sensibles à des agents IA et veulent un circuit d'approbation durable.


## 2026-11-23

**Résumé du jour.** Week-end calme côté publications. Spring Security publie deux correctifs à priorité haute (WebAuthn et RSocket) et Spring Data Elasticsearch corrige une injection SpEL. Spring Boot 4.0.10 est disponible. Les dates indiquées sont celles des sources.


### Java

#### [Spring Boot 4.0.10 disponible](https://spring.io/blog/2026/11/20/spring-boot-4-0-10-available-now)
*spring.io · publié le 2026-11-20 · confiance : élevée · action : migrer*

La version corrective 4.0.10 regroupe 97 corrections de bugs, améliorations de documentation et montées de dépendances, et se trouve sur Maven Central. L'annonce ne mentionne aucun CVE ; le détail est dans les notes de version GitHub.

**Pourquoi c'est important :** Permet de rester sur la branche 4.0 à jour, en vérifiant que la version de Spring Security embarquée contient les correctifs de la semaine.


### Sécurité

#### [Spring Data Elasticsearch : injection SpEL dans les requêtes @Query](https://spring.io/security/cve-2026-123886)
*spring.io · publié le 2026-11-19 · confiance : élevée · action : corriger*

CVE-2026-123886, gravité haute : dans les méthodes @Query en chaîne, les arguments sont insérés avant l'évaluation SpEL, ce qui permet d'exécuter du code avec une entrée non fiable. Versions touchées : 6.1.0 à 6.1.2 et 6.0.0 à 6.0.8. Correctifs : 6.1.3 et 6.0.9. À défaut, rejeter les entrées contenant #{ ou utiliser CriteriaQuery/NativeQuery.

**Pourquoi c'est important :** Exécution de code possible sur les applications qui passent des saisies utilisateur à des @Query Elasticsearch.

#### [Spring Security : le compteur de signature WebAuthn n'est pas contrôlé](https://spring.io/security/cve-2026-59330)
*spring.io · publié le 2026-11-19 · confiance : élevée · action : corriger*

CVE-2026-59330, gravité haute : un défaut interne empêche de transmettre le compteur stocké à la bibliothèque de vérification, si bien qu'un authentificateur cloné n'est pas détecté. Versions touchées : Spring Security 7.1.0 à 7.1.2 et 7.0.0 à 7.0.8. Correctifs open source : 7.1.3 et 7.0.9.

**Pourquoi c'est important :** Une passkey ou clé clonée pourrait continuer à authentifier un utilisateur sans être rejetée.

#### [Spring Security : déni de service via l'authentification Basic RSocket](https://spring.io/security/cve-2026-59331)
*spring.io · publié le 2026-11-19 · confiance : élevée · action : corriger*

CVE-2026-59331, gravité haute : BasicAuthenticationPayloadExchangeConverter alloue de la mémoire selon une longueur non validée, et une seule trame forgée peut épuiser la mémoire du serveur. Touche les applications utilisant le support RSocket avec le convertisseur par défaut. Correctifs open source : 7.1.3 et 7.0.9 ; les branches plus anciennes (6.x, 5.x) ne sont corrigées que pour le support entreprise.

**Pourquoi c'est important :** Seules les applications RSocket exposées sont concernées, mais l'attaque ne demande ni privilège ni interaction.


## 2026-11-22

**Résumé du jour.** Alerte critique : une faille d'exécution de code à distance (CVE-2026-59273) touche Spring Security via ELRequestMatcher ; mettre à jour vers 7.1.3 ou 7.0.9. Rien d'autre de vérifié aujourd'hui (dimanche).


### Sécurité

#### [Spring Security : exécution de code à distance via ELRequestMatcher (CVE-2026-59273)](https://spring.io/security/cve-2026-59273/)
*spring.io · publié le 2026-11-19 · confiance : élevée · action : corriger*

Faille critique (vecteur réseau, sans authentification) dans ELRequestMatcher de Spring Security : si une application lie une entrée externe à une propriété de ce type, elle est évaluée comme expression SpEL. Versions touchées : 7.1.0 à 7.1.2, 7.0.0 à 7.0.8, 6.5.0 à 6.5.12, 6.4.0 à 6.4.19, 5.8.0 à 5.8.28, 5.7.26 et antérieures. Correctifs open source : 7.1.3 et 7.0.9 ; les branches plus anciennes ne sont corrigées que via le support Enterprise.

**Pourquoi c'est important :** Risque d'exécution de code à distance : vérifier l'usage d'ELRequestMatcher et mettre à jour les projets Spring Security.


## 2026-11-21

**Résumé du jour.** Le 20 novembre, Spring publie Spring Cloud 2026.0.0 (base Spring Boot 4.2.0) et Spring AI 2.1.0, deux versions qui embarquent des correctifs de sécurité modifiant des comportements par défaut. Spring Boot 4.1.3 et 4.0.10 sont aussi disponibles. Rien de notable détecté côté architecture hexagonale ou C4 sur la fenêtre.


### Java

#### [Spring Boot 4.1.3 et 4.0.10 disponibles](https://spring.io/blog/2026/11/20/spring-boot-4-1-3-available-now)
*spring.io · publié le 2026-11-20 · confiance : élevée · action : migrer*

Spring Boot 4.1.3 regroupe 112 corrections de bugs, améliorations de documentation et mises à jour de dépendances. L'annonce ne mentionne ni CVE ni correctif de sécurité, et ne précise pas de notes de migration.

**Pourquoi c'est important :** Mise à jour de maintenance à intégrer dans le cycle normal de patch des branches 4.1 et 4.0.


### Sécurité

#### [Spring Cloud 2026.0.0 (Paddington) : correctifs de sécurité aux effets sur les comportements par défaut](https://spring.io/blog/2026/11/20/spring-cloud-2026-0-0-has-been-released)
*spring.io · publié le 2026-11-20 · confiance : élevée · action : tester*

La release train s'appuie sur Spring Boot 4.2.0 et intègre plusieurs correctifs de CVE qui changent les valeurs par défaut : le filtre WebSocket de Gateway impose désormais la même origine, et Config Server valide les clés d'hôte SSH des dépôts Git. Les numéros de CVE ne sont pas détaillés dans l'annonce : consulter les avis individuels.

**Pourquoi c'est important :** Ces changements de comportement peuvent casser des routes WebSocket ou des dépôts Git de configuration lors de la montée de version.

#### [Spring AI 2.1.0 : 13 CVE corrigées, MCP sans état, nouvelle API de sessions](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now)
*spring.io · publié le 2026-11-20 · confiance : élevée · action : corriger*

La version 2.1.0 (sur Spring Boot 4.2) corrige 13 CVE, reprises dans la 2.0.3 pour la branche 2.0. Certains correctifs changent le comportement depuis 2.0.2 ou antérieur : SemanticCacheScopeResolver requis, limite de 10 millions de caractères pour l'extraction Tika, échappement plus strict des filtres Typesense. Gravité et détail des CVE non précisés dans l'annonce.

**Pourquoi c'est important :** Les projets Spring AI doivent monter en 2.0.3 ou 2.1.0 et vérifier les changements de comportement.


## 2026-11-20

**Résumé du jour.** Journée dominée par la vague de releases Spring du 19 novembre. Spring Integration livre 12 correctifs de sécurité (7.0.8, 7.1.3, 7.2.0), dont plusieurs désérialisations non sûres : mise à jour prioritaire si vous utilisez FTP/SFTP, JDBC, MongoDB, Redis ou AMQP. Spring Batch 6.1 et Spring AMQP 4.2 sont aussi disponibles. Rien de notable détecté côté architecture hexagonale ou C4 sur la fenêtre.


### Java

#### [Spring Batch 6.1 GA : @JobParameter, PageableItemReader et gains de performance](https://spring.io/blog/2026/11/19/spring-batch-6-1-0-available-now)
*spring.io · publié le 2026-11-19 · confiance : élevée · action : migrer*

Spring Batch 6.1 s'appuie sur Spring Framework 7.1.0 et Spring Data 2026.1.0. Il introduit l'annotation @JobParameter, un PageableItemReader typé, la prise en charge de JSON Lines et des DAO JDBC migrés vers JdbcClient. Il apporte aussi des changements incompatibles (types de retour des builders, constructeurs DAO supprimés) et déprécie Derby.

**Pourquoi c'est important :** Une migration depuis 6.0 nécessite de revoir les builders et DAO personnalisés.

#### [Spring AMQP 4.2.0 : messages différés natifs RabbitMQ 4.4 et correctifs de 3 CVE](https://spring.io/blog/2026/11/19/spring-amqp-4-2-0-available)
*spring.io · publié le 2026-11-19 · confiance : élevée · action : corriger*

La version 4.2.0 prend en charge la livraison différée native des quorum queues RabbitMQ 4.4+ via setDeliveryTime, et déclare plusieurs exchanges, queues et bindings en un appel. Elle apporte aussi un batching par listener et une vérification de nom d'hôte TLS automatique. Les patchs 4.1.3 et 4.0.7 corrigent CVE-2026-59395, CVE-2026-59403 et CVE-2026-59404 (détails non précisés dans l'annonce).

**Pourquoi c'est important :** Les correctifs de sécurité justifient la mise à jour des projets utilisant Spring AMQP.


### Sécurité

#### [Spring Integration : 12 CVE corrigées dans les versions 7.0.8, 7.1.3 et 7.2.0](https://spring.io/blog/2026/11/19/spring-integration-7-2-0-available)
*spring.io · publié le 2026-11-19 · confiance : élevée · action : corriger*

Les correctifs touchent les adaptateurs SFTP/FTP/FTPS, MQTT, AMQP, XMPP et les message stores JDBC, MongoDB et Redis. On y trouve des contournements de liste d'autorisation de désérialisation (CVE-2026-59383, CVE-2026-59438), une désérialisation Java non sûre côté Redis (CVE-2026-59444), une injection de commande FTP (CVE-2026-59416) et un défaut de vérification de certificat FTPS (CVE-2026-59364). Les versions affectées et la gravité par CVE ne sont pas détaillées dans l'annonce : consulter les avis individuels. Correctifs : 7.0.8, 7.1.3 ou 7.2.0.

**Pourquoi c'est important :** Toute application utilisant Spring Integration avec ces adaptateurs ou message stores est potentiellement exposée.


## 2026-11-19

**Résumé du jour.** Oracle a publié le 17 novembre son Critical Patch Update pour Java SE (11 failles annoncées, builds corrigés dont 27.0.1.1, 25.0.5.1, 21.0.13.1, 17.0.21.1). Une faille baptisée « Java4Shell » circule et est jugée sérieuse par l'équipe Spring, mais ses détails ne sont pas confirmés par une source primaire accessible : à surveiller.


### Sécurité

#### [« Java4Shell » : faille Java jugée sérieuse, détails à confirmer](https://research.jfrog.com/post/java4shell-vulnerability/)
*research.jfrog.com · publié le 2026-11-18 · confiance : faible · action : surveiller*

Le billet hebdomadaire de Spring du 18 novembre appelle à mettre à jour les JVM et qualifie le CVE « Java4Shell » de préoccupant, en renvoyant vers une analyse de JFrog. Des médias secondaires évoquent une exécution de code à distance dans OpenJDK 17 avec un identifiant CVE et un score non recoupés. Aucun identifiant, version ni correctif n'a pu être vérifié : information à confirmer.

**Pourquoi c'est important :** Possible RCE côté JDK : il faut suivre les avis des éditeurs de JDK et appliquer le CPU en attendant.

#### [Oracle CPU de novembre 2026 : 11 failles Java SE et nouveaux builds corrigés](https://www.oracle.com/security-alerts/cspunov2026.html)
*oracle.com · publié le 2026-11-17 · confiance : moyenne · action : corriger*

Oracle annonce pour le 17 novembre 2026 des correctifs pour 11 vulnérabilités de Java SE, selon les relais secondaires toutes exploitables à distance sans authentification (score max rapporté : 8.1 en CVSS 3.1). Builds corrigés rapportés : 8u513, 11.0.33.1, 17.0.21.1, 21.0.13.1, 25.0.5.1 et 27.0.1.1. La page Oracle n'a pas pu être lue directement (403) : détails à confirmer.

**Pourquoi c'est important :** Tous les JDK Oracle en production (8 à 27) sont concernés ; les versions précédentes ne doivent plus être utilisées.


## 2026-11-18

**Résumé du jour.** Une seule information notable dans la fenêtre : la newsletter Spring du 18 novembre signale une nouvelle faille Java surnommée « Java4Shell » et appelle à mettre à jour les JVM. Aucun identifiant CVE ni version affectée n'a pu être vérifié (le write-up JFrog est inaccessible depuis cet environnement). Spring Boot 4.2 et Framework 7.1 sont annoncés pour le 19 novembre mais pas encore publiés.


### Sécurité

#### [Alerte « Java4Shell » : la newsletter Spring appelle à mettre à jour les JVM](https://spring.io/blog/2026/11/18/this-week-in-spring-november-18th-2026)
*spring.io · publié le 2026-11-18 · confiance : faible · action : surveiller*

La newsletter hebdomadaire de Spring mentionne une nouvelle vulnérabilité Java surnommée « Java4Shell », jugée sérieuse, et recommande de mettre à jour les JVM. Elle renvoie vers une analyse de JFrog. Information à confirmer : ni CVE, ni versions touchées, ni correctif n'ont pu être vérifiés dans une source primaire.

**Pourquoi c'est important :** Une faille de type exécution de code sur la JVM concernerait tous nos services ; il faut suivre les avis Oracle/OpenJDK et préparer une mise à jour.


## 2026-11-11

**Résumé du jour.** Journée calme. Spring annonce le transfert du projet Spring for Apache Pulsar vers la fondation Apache : les équipes qui l'utilisent devront changer de coordonnées Maven et de packages pour recevoir les futures évolutions. Aucun nouvel avis de sécurité Spring publié depuis le 20 août 2026.


### Java

#### [Spring for Apache Pulsar déménage chez Apache Pulsar](https://spring.io/blog/2026/11/10/spring-pulsar-new-home-asf)
*spring.io · publié le 2026-11-10 · confiance : élevée · action : surveiller*

Le projet Spring for Apache Pulsar devient un sous-projet d'Apache Pulsar, sous le nom Apache Pulsar support for Spring. Spring ne publiera plus de mises à jour après la version 2.0.8 (starter Boot) et après le binder Spring Cloud Stream 5.1.0. Les applications existantes continuent de fonctionner avec ces versions.

**Pourquoi c'est important :** Les équipes utilisant Pulsar avec Spring doivent prévoir le changement de dépendances et d'imports pour continuer à recevoir correctifs et nouveautés.


## 2026-11-10

**Résumé du jour.** Journée calme. Seule nouveauté notable dans la fenêtre : Spring AI 2.1.0-RC2 (9 novembre), construite sur Spring Boot 4.2.0-RC2, avec plusieurs ruptures à anticiper pour les équipes qui utilisent Anthropic ou Bedrock. Aucune alerte de sécurité nouvelle repérée.


### Java

#### [Spring AI 2.1.0-RC2 : nouvelle API DecisionModel et points de migration](https://spring.io/blog/2026/11/09/spring-ai-2-1-0-RC2-available-now)
*spring.io · publié le 2026-11-09 · confiance : élevée · action : tester*

Deuxième release candidate de Spring AI 2.1 avant la GA, alignée sur Spring Boot 4.2.0-RC2. Elle ajoute l'API DecisionModel (réponses typées oui/non, choix, score), le streaming des arguments d'appels d'outils et un serveur MCP « modern ». Les notes de migration signalent des ruptures côté Anthropic (paramètres temperature/topP/topK rejetés, clé API en en-tête Bearer) et Typesense.

**Pourquoi c'est important :** Les équipes utilisant Spring AI avec Anthropic, Bedrock ou Typesense doivent tester cette RC avant la GA pour anticiper les changements incompatibles.


## 2026-11-07

**Résumé du jour.** Journée calme. Spring Boot 4.2.0-RC2 est disponible, dernière étape avant la version finale attendue en novembre. Aucune alerte de sécurité nouvelle repérée sur les sources accessibles.


### Java

#### [Spring Boot 4.2.0-RC2 disponible sur Maven Central](https://spring.io/blog/2026/11/06/spring-boot-4-2-0-RC2-available-now)
*spring.io · publié le 2026-11-06 · confiance : élevée · action : tester*

Le deuxième release candidate de Spring Boot 4.2 regroupe 99 améliorations, mises à jour de dépendances et corrections. Parmi les changements cités : prise en charge de l'en-tête X-Forwarded-Prefix avec Reactor Netty et application de spring.data.redis.database aux connexions Redis maître/réplica.

**Pourquoi c'est important :** Permet de tester dès maintenant la compatibilité de nos applications avant la sortie finale de la 4.2.


## 2026-11-06

**Résumé du jour.** Journée calme. Seule nouveauté notable dans la fenêtre : la deuxième release candidate de Spring Cloud 2026.0.0, alignée sur Spring Boot 4.2.0-RC2. Aucune alerte de sécurité critique repérée sur le JDK, Spring, Log4j ou Jackson.


### Java

#### [Spring Cloud 2026.0.0-RC2 (Paddington) disponible](https://spring.io/blog/2026/11/05/spring-cloud-2026-0-0-RC2-has-been-released)
*spring.io · publié le 2026-11-05 · confiance : élevée · action : tester*

La deuxième release candidate du train Spring Cloud 2026.0.0 est publiée. La plupart des modules (Gateway, Config, OpenFeign, Stream, Circuitbreaker, Kubernetes…) passent en 5.1.0-RC2, et le train repose sur Spring Boot 4.2.0-RC2.

**Pourquoi c'est important :** Permet de tester dès maintenant la compatibilité des applications Spring Cloud avec Spring Boot 4.2 avant la version finale.


## 2026-10-30

**Résumé du jour.** Journée calme : aucune annonce Java, C4 ou sécurité vérifiable dans la fenêtre de 24 h. Seule retenue, un article de fond récent : Spring Modulith 2.2 RC1, utile pour les équipes qui appliquent une architecture modulaire ou hexagonale.


### Hexagonal

#### [Spring Modulith 2.2 RC1 : dépendances de modules, événements et tests](https://spring.io/blog/2026/10/23/spring-modulith-2-2-rc1-2-1-2-2-0-9-and-1-4-14-released)
*spring.io · publié le 2026-10-23 · confiance : élevée · action : lire*

La première release candidate de Spring Modulith 2.2 assouplit la déclaration des dépendances autorisées entre modules, ajoute l'état « abandonné » pour les publications d'événements et exécute la complétion dans la transaction du listener. Elle vise Spring Boot 4.2 et ArchUnit 1.5.1. Les versions 2.1.2, 2.0.9 et 1.4.14 corrigent le registre de publications ; la 1.4.14 est la dernière de la branche 1.x.

**Pourquoi c'est important :** Utile pour vérifier les frontières de modules ; les équipes encore en 1.x doivent planifier la migration vers la 2.x.


## 2026-10-29

**Résumé du jour.** Journée calme. Spring AI 2.1 (candidate à la release RC1) se précise avec deux articles du 28 octobre : un modèle de messages en parties ordonnées pour conserver le raisonnement des modèles, et la possibilité d'enregistrer ses propres embeddings. Aucune alerte de sécurité Spring nouvelle sur la période.


### Java

#### [Spring AI 2.1 : des messages en parties pour préserver le raisonnement des modèles](https://spring.io/blog/2026/10/28/spring-ai-message-parts-reasoning-replay)
*spring.io · publié le 2026-10-28 · confiance : élevée · action : surveiller*

Spring AI 2.1 remplace le modèle chaîne de texte plus listes annexes par une liste ordonnée de parties de message, afin de renvoyer à l'identique les blocs de raisonnement et les signatures des fournisseurs. Cela concerne les principaux modèles de chat, et une mémoire de session persiste ces parties, tandis que ChatMemory devient obsolète. La version 2.1.0-RC1 était disponible à la publication.

**Pourquoi c'est important :** Les équipes qui utilisent ChatMemory devront prévoir une migration vers la mémoire de session.

#### [Spring AI 2.1 : stocker ses propres embeddings avec upsert](https://spring.io/blog/2026/10/28/spring-ai-upsert-own-embeddings)
*spring.io · publié le 2026-10-28 · confiance : élevée · action : tester*

Spring AI 2.1 ajoute une méthode upsert pour enregistrer des documents avec des vecteurs déjà calculés (image, audio, vidéo) sans passer par le modèle d'embedding du store. Une surcharge de similaritySearch accepte aussi un vecteur de requête précalculé. Disponible en 2.1.0-RC1 pour PGvector, Redis, Elasticsearch, Qdrant et OpenSearch.

**Pourquoi c'est important :** Permet des cas d'usage multimodaux ou de réutiliser des embeddings existants sans recalcul.


## 2026-10-26

**Résumé du jour.** Week-end calme : l'actualité se limite aux publications Spring du 23 octobre. Spring AI 2.1.0-RC1 apporte la mémoire de session et la confirmation des appels d'outils, avec des dépréciations à anticiper. Spring Boot 4.0.9 et Spring Cloud 2025.1.4 sont des versions de maintenance. Aucune alerte de sécurité vérifiée dans la fenêtre.


### Java

#### [Spring AI 2.1.0-RC1 : mémoire de session, confirmation des outils et dépréciations](https://spring.io/blog/2026/10/23/spring-ai-2-1-0-RC1-available-now)
*spring.io · publié le 2026-10-23 · confiance : élevée · action : tester*

La première release candidate de Spring AI 2.1.0 introduit une API de session stockant les conversations sous forme de journal d'événements, avec un dépôt JDBC, ainsi qu'une confirmation avant exécution des outils. L'API ChatMemory est dépréciée pour suppression en 3.0.0, et BedrockChatOptions.requestParameters change de type. La version corrective 2.0.2 est publiée en parallèle.

**Pourquoi c'est important :** Les équipes utilisant ChatMemory ou Bedrock doivent planifier la migration et tester la RC avant la version finale.

#### [Spring Boot 4.0.9 : version corrective avec 99 corrections de bugs](https://spring.io/blog/2026/10/23/spring-boot-4-0-9-available-now)
*spring.io · publié le 2026-10-23 · confiance : élevée · action : migrer*

Spring Boot 4.0.9 est disponible sur Maven Central avec 99 corrections de bugs, des améliorations de documentation et des montées de version de dépendances. L'annonce ne mentionne aucun CVE.

**Pourquoi c'est important :** Mise à jour de routine à appliquer sur les projets en branche 4.0, dont le support open source se termine fin 2026 selon les sources secondaires.

#### [Spring Cloud 2025.1.4 (Northfields) publiée, basée sur Spring Boot 4.0.9](https://spring.io/blog/2026/10/23/spring-cloud-2025-1-4-has-been-released)
*spring.io · publié le 2026-10-23 · confiance : élevée · action : migrer*

La release train Spring Cloud 2025.1.4 est disponible, construite sur Spring Boot 4.0.9 et compatible avec Boot 4.1.2. Elle corrige des bugs dans l'ensemble des projets, avec par exemple Config 5.0.6 et Function 5.0.5, la plupart des autres modules passant en 5.0.4.

**Pourquoi c'est important :** À aligner avec la mise à jour de Spring Boot 4.0.9 pour garder des versions cohérentes dans le BOM.


## 2026-10-24

**Résumé du jour.** Journée calme côté Java : la publication du 23 octobre de Spring Boot 4.2.0-RC1 et de la correction 4.1.2 est l'essentiel à retenir. Aucune alerte de sécurité nouvelle vérifiée. Rien de notable sur l'architecture hexagonale ni sur C4 dans la fenêtre.


### Java

#### [Spring Boot 4.2.0-RC1 : builder Buildpacks Ubuntu 26.04 et démarrage accéléré](https://spring.io/blog/2026/10/23/spring-boot-4-2-0-RC1-available-now)
*spring.io · publié le 2026-10-23 · confiance : élevée · action : tester*

Première release candidate de Spring Boot 4.2 avec 113 améliorations. Le builder Buildpacks par défaut passe sur Ubuntu 26.04, le migrateur de propriétés peut faire échouer l'application en cas d'erreur ou d'avertissement, et la recherche de classes et ressources dans les jars exécutables est plus rapide.

**Pourquoi c'est important :** Permet d'anticiper la migration vers 4.2 et de tester l'impact sur les images conteneur et le démarrage.

#### [Spring Boot 4.1.2 et 4.0.9 : versions correctives publiées](https://spring.io/blog/2026/10/23/spring-boot-4-1-2-available-now)
*spring.io · publié le 2026-10-23 · confiance : élevée · action : migrer*

Spring Boot 4.1.2 apporte 126 corrections de bogues, mises à jour de documentation et de dépendances ; 4.0.9 est publiée le même jour. L'annonce ne mentionne aucun correctif de sécurité ni CVE ; le détail se trouve dans les notes de version GitHub.

**Pourquoi c'est important :** Mise à jour de routine à intégrer dans les branches 4.1 et 4.0 en production.

#### [Spring Cloud 2026.0.0-RC1 (Paddington) et 2025.1.4 disponibles](https://spring.io/blog/2026/10/23/spring-cloud-2026-0-0-RC1-has-been-released)
*spring.io · publié le 2026-10-23 · confiance : moyenne · action : surveiller*

Le train de versions Spring Cloud 2026.0.0 atteint sa première release candidate, en parallèle de la version corrective 2025.1.4 (Northfields). Le contenu détaillé n'a pas été relu en profondeur : se référer à l'annonce.

**Pourquoi c'est important :** À suivre pour les équipes utilisant Spring Cloud, en lien avec Spring Boot 4.2.


## 2026-10-23

**Résumé du jour.** Journée calme : seule nouveauté vérifiée en source primaire, la sortie de Spring Batch 6.1.0-RC1 et du correctif 6.0.6. Le CPU Oracle d'octobre (Java SE) a déjà été publié dans une édition précédente.


### Java

#### [Spring Batch 6.1.0-RC1 et 6.0.6 disponibles sur Maven Central](https://spring.io/blog/2026/10/22/spring-batch-6)
*spring.io · publié le 2026-10-22 · confiance : élevée · action : tester*

La RC1 de Spring Batch 6.1 apporte l'annotation @JobParameter, un PageableItemReader basé sur Pageable de Spring Data, un support JSON indépendant de la bibliothèque (JsonLineAggregator) et des DAO JDBC passés à JdbcClient, dont les constructeurs sans argument disparaissent. Moins de requêtes SQL au redémarrage de jobs ; une partie de ces gains figure aussi dans le correctif 6.0.6.

**Pourquoi c'est important :** Les projets batch peuvent tester la RC1 et anticiper la rupture sur les constructeurs des DAO JDBC.


## 2026-10-21

**Résumé du jour.** Oracle a publié le 20 octobre 2026 sa mise à jour critique trimestrielle, avec 55 correctifs pour Java SE. Aucune autre nouveauté notable n'a pu être vérifiée dans la fenêtre de veille.


### Sécurité

#### [Oracle Critical Patch Update d'octobre 2026 : 55 correctifs pour Java SE](https://www.oracle.com/security-alerts/cpuoct2026.html)
*oracle.com · publié le 2026-10-20 · confiance : moyenne · action : corriger*

Le CPU d'octobre 2026 corrige 55 vulnérabilités dans Java SE, dont 49 exploitables à distance sans authentification, avec un score CVSS v3.1 maximal de 7.5 (aucune faille critique). Les branches 8, 11, 17, 21, 25 et 27 sont concernées. Les numéros de build exacts diffèrent selon les sources consultées (l'advisory et les notes de version cloud) : page non ouverte directement, chiffres à confirmer.

**Pourquoi c'est important :** Les JDK en production doivent être mis à jour vers les builds d'octobre ; les chiffres sont à confirmer sur la page Oracle.

