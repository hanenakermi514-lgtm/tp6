# TP6 gRPC : Microservices « Calculatrice » avec gRPC et Protocol Buffers

**Faculté des Sciences de Sfax – Département d'informatique et des Communications**
**Matière :** Architecture MicroServices – **Filière :** MPSRCC1 – **Année :** 2026-2027
**Enseignantes :** Corinne Amel ZAYANI, Amal ABID
**Étudiante :** Amal ABID *(à adapter)*

---

## 1. Objectif du TP

Ce TP prolonge le TP5 (Spring Cloud : Eureka, Gateway, Config Server, OpenFeign). Dans le TP5, `historique-service` appelait `calcul-service` en **REST** (OpenFeign, texte, HTTP/1.1). Ici, on remplace ce lien interne par **gRPC + Protocol Buffers** :

| Aspect | TP5 (REST + OpenFeign) | TP6 (gRPC) |
|---|---|---|
| Contrat | Implicite (annotations Spring MVC) | Explicite : `calcul.proto` |
| Format | Texte / JSON | Binaire Protobuf typé |
| Transport | HTTP/1.1 | HTTP/2 (canal persistant, multiplexé) |
| Client | `@FeignClient` | Stub `CalculBlockingStub` généré + `CalculGrpcClient` |
| Choix de l'instance | Spring Cloud LoadBalancer | `DiscoveryClient` + tour de rôle (round-robin) écrit à la main |
| Erreurs | `FeignException` (400, 503) | `StatusRuntimeException` (`INVALID_ARGUMENT`, `UNAVAILABLE`…) |

**Principe : « REST vers l'extérieur, gRPC à l'intérieur ».** La passerelle, Swagger UI et l'API REST de `calcul-service` ne changent pas : seul le trajet interne `historique-service → calcul-service` passe en gRPC.

---

## 2. Architecture réalisée

| Programme | Port REST | Port gRPC | Rôle |
|---|---|---|---|
| eureka-service | 8761 | – | Annuaire (reçoit aussi la métadonnée `grpc.port`) |
| config-service | 9999 | – | Serveur de configuration (dépôt Git `calculatrice-config-repo`) |
| gateway-service | 8888 | – | Passerelle, routes dynamiques, REST uniquement |
| calcul-service (instance 1) | 8083 | 9093 | REST + serveur gRPC |
| calcul-service (instance 2) | 8084 | 9094 | REST + serveur gRPC |
| historique-service | 8082 | – | Client gRPC de calcul-service |

> Les deux instances de `calcul-service` ont été lancées sur **8083** et **8084** (au lieu de 8081/8083 de l'énoncé), avec la convention port gRPC = port REST + 1010.

Les six programmes tournent simultanément dans IntelliJ (fenêtre *Services*) :

> 📷 **[CAPTURE : Capture_d_écran_2026-12-05_104324.png]** – Services IntelliJ

**Chemin d'une requête `POST /historique-service/operations` :**

1. Swagger UI → passerelle (8888) → l'annuaire donne les instances de `HISTORIQUE-SERVICE` → requête REST transmise.
2. `OperationController.creer` appelle `CalculGrpcClient.calculer(...)`.
3. `CalculGrpcClient` interroge `DiscoveryClient.getInstances("calcul-service")`, choisit une instance en tour de rôle, lit la métadonnée `grpc.port`, réutilise (ou crée) le canal HTTP/2 vers `hôte:port`.
4. Le stub sérialise `CalculRequest` en Protobuf et l'envoie au serveur gRPC de l'instance.
5. `CalculGrpcService.calculer` délègue à la classe `Calculatrice` (même logique métier que le contrôleur REST) et renvoie `CalculReponse`.
6. `historique-service` range le `resultat`, enregistre l'opération et répond **201**.

---

## 3. Travail réalisé

### Partie B : le contrat `calcul.proto`

Fichier `src/main/proto/calcul.proto`, présent dans `calcul-service` **et** `historique-service` (copie identique) :

```proto
syntax = "proto3";
option java_multiple_files = true;
option java_package = "com.exemple.calcul.grpc";
option java_outer_classname = "CalculProto";
package calcul;

service Calcul {
  rpc Calculer (CalculRequest) returns (CalculReponse);
}

message CalculRequest  { string operateur = 1; int32 a = 2; int32 b = 3; }
message CalculReponse  { string operateur = 1; int32 a = 2; int32 b = 3;
                         double resultat = 4; int32 port = 5; }
```

Dépendances ajoutées au `pom.xml` :
- `calcul-service` : `spring-grpc-server-spring-boot-starter`, `grpc-services` (réflexion + santé), BOM `spring-grpc-dependencies` 1.0.3.
- `historique-service` : `spring-grpc-client-spring-boot-starter`, même BOM.
- Les deux : plugin `io.github.ascopes:protobuf-maven-plugin` 4.0.3, qui lance `protoc` et `protoc-gen-grpc-java` à chaque `mvn compile` et génère `CalculGrpc`, `CalculRequest`, `CalculReponse`, `CalculProto` dans `target/generated-sources/protobuf`.

### Partie C : `calcul-service` devient serveur gRPC

- **`CalculGrpcService`** (`@GrpcService`, étend `CalculGrpc.CalculImplBase`) : lit la requête, vérifie la limite `calcul.max-operande` via l'`Environment` (relue à chaque appel, donc prise en compte après un `/actuator/refresh` sans `@RefreshScope`), appelle `Calculatrice`, puis `onNext` + `onCompleted`.
- **`CalculGrpcConfig`** : bean `GrpcExceptionHandler` qui traduit `ArithmeticException` et `IllegalArgumentException` en statut gRPC `INVALID_ARGUMENT` avec une description lisible.
- **Configuration :**
  - fichier **local** `application.properties` : `spring.grpc.server.port=9091` (propre à chaque instance, surchargé par `--spring.grpc.server.port=...` sur la 2ᵉ) ;
  - **dépôt Git** `calcul-service.properties` : `eureka.instance.metadata-map.grpc.port=${spring.grpc.server.port}` (commune à toutes les instances, résolue par chacune).

**Vérification dans config-service** (`localhost:9999/calcul-service/default`) : la propriété `eureka.instance.metadata-map.grpc.port` apparaît avec sa valeur non résolue `${spring.grpc.server.port}`, ainsi que `calcul.max-operande=2000`.

> 📷 **[CAPTURE : Capture_d_écran_2026-12-02_223728.png]** – Config server – calcul-service
> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_132940.png]** – Config server – calcul-service (après commit)

**Vérification dans Eureka** : `CALCUL-SERVICE` est `UP (2)` (8083 et 8084), à côté de `CONFIG-SERVICE`, `GATEWAY-SERVICE` et `HISTORIQUE-SERVICE`.

> 📷 **[CAPTURE : Capture_d_écran_2026-12-02_225659.png]** – Tableau de bord Eureka

L'API REST de l'annuaire (`/eureka/apps/CALCUL-SERVICE`) montre, pour chaque instance, le bloc `<metadata>` contenant `grpc.port` : c'est exactement ce que lit `historique-service`.

> 📷 **[CAPTURE : Capture_d_écran_2026-12-02_225725.png]** – Eureka – XML des instances

**L'API REST est intacte** : Swagger UI de `calcul-service` répond toujours (`GET /calcul/somme?a=4&b=5` → `9`, `a=2&b=3` → `5`).

> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_133706.png]** – REST somme 4+5
> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_214138.png]** – REST somme 2+3

### Test direct du serveur gRPC avec Postman (étape C.5)

Postman (mode gRPC, adresse `localhost:9093`, méthode `Calcul / Calculer` découverte par réflexion) :

| Message envoyé | Statut gRPC | Réponse |
|---|---|---|
| `{"operateur":"somme","a":8,"b":2}` | `0 OK` | `resultat: 10`, `port: 8083` |
| `{"operateur":"somme","a":10,"b":7}` | `0 OK` | `resultat: 17`, `port: 8083` |
| `{"operateur":"division","a":8,"b":0}` | `3 INVALID_ARGUMENT` | « Erreur : Division par 0 impossible » |
| `{"operateur":"racine","a":8,"b":0}` | `3 INVALID_ARGUMENT` | « Erreur : Operateur inconnu : racine » |

> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_221041.png]** – Postman somme 8+2
> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_220947.png]** – Postman somme 10+7
> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_221244.png]** – Postman division par zéro
> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_221303.png]** – Postman opérateur inconnu

On remarque que le champ `port` de la réponse permet de savoir quelle instance a répondu, et qu'en cas d'erreur le client ne reçoit **aucun** `CalculReponse`, seulement un statut gRPC accompagné d'une description (lue par `e.getStatus().getDescription()`).

### Partie D : `historique-service` appelle `calcul-service` en gRPC

- **`CalculGrpcClient`** (`@Service`) : `DiscoveryClient.getInstances("calcul-service")`, tour de rôle avec `AtomicInteger`, port gRPC lu dans `getMetadata().get("grpc.port")`, un `ManagedChannel` par adresse (`ConcurrentHashMap.computeIfAbsent` + `GrpcChannelFactory.createChannel`), appel via `CalculGrpc.newBlockingStub(canal).calculer(requete)`.
- **`OperationController`** : le `CalculClient` (OpenFeign) est remplacé par `CalculGrpcClient` ; `StatusRuntimeException` avec `INVALID_ARGUMENT` → **400**, autres codes (`UNAVAILABLE`…) → **503**, `IllegalStateException` (aucune instance) → **503**. Plus aucun `Double.parseDouble` : `reponse.getResultat()` est déjà un `double`.

**Tests sur le Swagger UI de `historique-service` (8082) :**

| Requête | Statut | Résultat |
|---|---|---|
| `POST /operations` `somme 8,2` | 201 | `id:1`, `resultat: 10` + en-tête `Location: .../operations/1` |
| `POST /operations` `somme 600,1` | 201 | `id:2`, `resultat: 601` (voir remarque E.2 ci-dessous) |
| `POST /operations` `produit 60,1` | 201 | `id:4`, `resultat: 60` |
| `POST /operations` `division 7,2` | 201 | `id:5`, `resultat: 3.5` |
| `GET /operations` | 200 | tableau JSON de toutes les opérations |

> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_213829.png]** – POST somme 8+2
> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_214041.png]** – GET operations
> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_215400.png]** – POST 600+1
> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_215657.png]** – POST produit
> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_215726.png]** – POST division

Les traces gRPC dans les consoles des deux instances alternent entre `[calcul-service:8083]` et `[calcul-service:8084]` : c'est la répartition de charge écrite à la main dans `CalculGrpcClient`.

### Partie E : à travers la passerelle et le dépôt de configuration

**E.1 – Rien n'a changé pour le client.** La passerelle (8888) route uniquement du HTTP. `/actuator/gateway/routes` liste les routes dynamiques `CALCUL-SERVICE`, `HISTORIQUE-SERVICE` et `CONFIG-SERVICE` (`lb://...`, filtre `RewritePath`) ; aucune ne mentionne un port gRPC.

> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_214314.png]** – Routes de la passerelle

Test via la passerelle : `POST /historique-service/operations` avec `{"operateur":"soustraction","a":10,"b":4}` → **201**, `id:6`, `resultat: 6`, puis `GET /historique-service/operations` liste bien les opérations 1 à 6.

> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_215846.png]** – Requête soustraction
> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_215851.png]** – Réponse soustraction
> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_215921.png]** – GET operations via passerelle
> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_215933.png]** – Liste des opérations

**E.2 – Limite modifiée dans le dépôt Git.** Dans `calcul-service.properties` : `calcul.max-operande=500`, commit, puis `POST /actuator/refresh` sur une seule instance. Constat :

- l'instance rafraîchie applique la nouvelle limite aux appels **REST** comme **gRPC** : `600 + 1` → `INVALID_ARGUMENT` « Erreur : operande hors limite (max 500) » (Postman, port 9093) et **400** sur le Swagger de 8083 ;
- l'autre instance, non rafraîchie, garde l'ancienne limite (2000) : c'est pourquoi le `POST somme 600,1` via `historique-service` a répondu 201 / `601` (capture ci-dessus, requête routée vers l'instance non rafraîchie). **Toutes les instances doivent être rafraîchies** pour avoir un comportement cohérent.

> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_215158.png]** – Postman – limite 500
> 📷 **[CAPTURE : Capture_d_écran_2026-12-03_215253.png]** – Swagger 8083 – 400 limite 500

Cela fonctionne en gRPC sans `@RefreshScope` car `CalculGrpcService` relit `calcul.max-operande` dans l'`Environment` à chaque appel (un bean proxifié par `@RefreshScope` ne peut pas être enregistré comme `BindableService`).

---

## 4. Réponses aux principales questions

**A.4-1 – Quel fichier joue le rôle de contrat ?** `calcul.proto`. Une incohérence est détectée **à la compilation** (les classes Java sont générées depuis le même fichier), alors qu'avec REST/Feign une faute dans l'URI n'apparaissait qu'à l'exécution (404).

**A.4-2 – Comment connaître le port gRPC ?** Eureka ne stocke que le port HTTP. Chaque instance publie `grpc.port` dans ses **métadonnées** ; `historique-service` les lit via `ServiceInstance.getMetadata()`. Sans cette publication, le client utiliserait la valeur de repli (9090) et l'appel échouerait en `UNAVAILABLE` (503).

**A.4-3 – Un client REST est-il affecté ?** Non : `calcul-service` répond à deux protocoles sur deux ports, l'API REST et la passerelle sont inchangées. Un protocole interne peut évoluer sans impacter les clients : c'est un avantage de l'architecture microservices.

**A.4-4 – Où placer le port gRPC ?** Le port gRPC est propre à chaque instance → fichier **local** (comme `server.port`). La ligne `metadata-map.grpc.port=${spring.grpc.server.port}` est commune → **dépôt Git**.

**B.1 – Compatibilité Protobuf.** Seul le **numéro** de champ circule sur le réseau : changer un numéro casse les anciens clients ; renommer un champ en gardant son numéro ne casse rien ; on peut ajouter des champs avec de nouveaux numéros. Règle : *ne jamais modifier ni réutiliser un numéro de champ*.

**B.2 – Risque de la copie du `.proto`.** Les deux copies peuvent diverger. Solution : un module Maven `calcul-api` contenant uniquement le `.proto` et le plugin, dont dépendent les deux microservices.

**C.1 – `CalculController` vs `CalculGrpcService`.** Les deux sont une porte d'entrée vers la même `Calculatrice` ; ils diffèrent par le format (JSON/texte vs Protobuf), les erreurs (HTTP 400 vs statut gRPC) et l'outil de test (Swagger UI vs Postman). La logique de calcul n'est pas dupliquée ; la vérification de limite et le choix d'opérateur le sont, et gagneraient à être placés dans une classe de service commune.

**C.2 – Où passe le message d'erreur en gRPC ?** Dans la **description du statut** (trailers) ; le client le lit avec `e.getStatus().getDescription()`.

**C.3 – Réflexion.** Le serveur expose un service de réflexion qui décrit ses services et messages ; Postman l'interroge sans avoir le `.proto`. En production, il vaut mieux la désactiver (`spring.grpc.server.reflection.enabled=false`) pour ne pas exposer le contrat.

**D.3 – Différences avec le TP4.** Remplacement du client Feign par `CalculGrpcClient`, des imports `FeignException` par `Status`/`StatusRuntimeException`, et de la méthode `calculer`. La conversion `Double.parseDouble` a disparu car la réponse est typée (`double`).

**D.4 (amélioration) – Fenêtre d'erreurs 503 à l'arrêt d'une instance.** Réessayer sur une autre instance quand le code est `UNAVAILABLE`, et activer le contrôle de santé côté client. Spring Cloud LoadBalancer faisait cela de façon transparente.

**E.1 – gRPC à travers la passerelle ?** Pas avec cette configuration (la passerelle ne route que du HTTP/REST) ; il faudrait gRPC-Web ou un proxy HTTP/2 compatible comme Envoy.

**E.2 – `@Value` + `@RefreshScope` vs `Environment`.** Avec `@RefreshScope` la valeur est relue à la reconstruction du bean après un refresh ; avec `Environment` elle est relue à chaque appel et le bean n'a pas besoin d'être proxifié. Inconvénient de la 2ᵉ approche : surcoût de lecture pour une propriété lue des milliers de fois par seconde.

**Conclusion REST vs gRPC :** REST/JSON reste adapté aux clients externes (navigateurs, partenaires, debug facile) ; gRPC s'impose pour les appels internes fréquents entre microservices (contrat strict, format compact, HTTP/2, streaming).

---

## 5. Difficultés / remarques

- Les instances ont été lancées sur 8083/8084 (ports gRPC 9093/9094). Dans la capture du XML Eureka, l'instance 8084 affichait `grpc.port=9091` alors que la route de la passerelle indique `grpc.port=9094` : la valeur publiée doit toujours correspondre à `spring.grpc.server.port` de l'instance.
- Après un changement dans le dépôt de configuration, il faut faire `POST /actuator/refresh` sur **chaque** instance.
- Si `CalculGrpc` apparaît en rouge dans IntelliJ après compilation : *Reload Maven*.

## 6. Captures complémentaires à ajouter (demandées par le sujet)

- [ ] Sortie de `mvn clean compile` montrant `protobuf:generate`
- [ ] `CalculGrpc.java` ouvert sur `CalculImplBase`
- [ ] Postman : liste des méthodes par réflexion
- [ ] Consoles des instances montrant `Tomcat started on port` + `gRPC Server started, listening on`
- [ ] Consoles montrant l'alternance des traces gRPC et les lignes `gRPC -> ...:9093 / :9094`
- [ ] Étape D.5 : statuts pendant/après l'arrêt d'une instance
- [ ] Sortie de `git log --oneline` du dépôt `calculatrice-config-repo`
