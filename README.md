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

<img width="637" height="348" alt="Capture d&#39;écran 2026-12-05 104324" src="https://github.com/user-attachments/assets/bfc415e0-e542-4865-9353-0e8e569c92ab" />

*Capture d'écran 2026-12-05 104324 – Services IntelliJ : les six programmes en cours d'exécution*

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

<img width="1845" height="887" alt="Capture d&#39;écran 2026-12-13 174918" src="https://github.com/user-attachments/assets/ce9cab0d-12c6-417d-9658-9c3d451bb9b7" />

*Capture d'écran 2026-12-13 174918 – Compilation du contrat calcul.proto (code généré)*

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

<img width="1917" height="522" alt="Capture d&#39;écran 2026-12-02 223728" src="https://github.com/user-attachments/assets/d26dfd39-dfa7-4ee6-b8df-d821d3a4130e" />

*Capture d'écran 2026-12-02 223728 – Config-service : localhost:9999/calcul-service/default (grpc.port et limite)*

**Vérification dans Eureka** : `CALCUL-SERVICE` est `UP (2)` (8083 et 8084), à côté de `CONFIG-SERVICE`, `GATEWAY-SERVICE` et `HISTORIQUE-SERVICE`.

<img width="1910" height="865" alt="Capture d&#39;écran 2026-12-02 225659" src="https://github.com/user-attachments/assets/ff8e883d-9704-4fbf-927d-d448810508e6" />

*Capture d'écran 2026-12-02 225659 – Tableau de bord Eureka : CALCUL-SERVICE UP (2)*

L'API REST de l'annuaire (`/eureka/apps/CALCUL-SERVICE`) montre, pour chaque instance, le bloc `<metadata>` contenant `grpc.port` : c'est exactement ce que lit `historique-service`.

<img width="1325" height="960" alt="Capture d&#39;écran 2026-12-02 225725" src="https://github.com/user-attachments/assets/a797d8a4-ef44-436f-a976-72e8117b36d6" />

*Capture d'écran 2026-12-02 225725 – Eureka : XML de CALCUL-SERVICE avec la métadonnée grpc.port*

**L'API REST est intacte** : Swagger UI de `calcul-service` répond toujours (`GET /calcul/somme?a=4&b=5` → `9`, `a=2&b=3` → `5`).

<img width="1823" height="943" alt="Capture d&#39;écran 2026-12-03 214138" src="https://github.com/user-attachments/assets/8af33a74-bf59-4b71-91fa-0b88cf980c50" />

*Capture d'écran 2026-12-03 214138 – REST : somme 2+3 = 5 (Swagger UI de calcul-service)*

<img width="1422" height="975" alt="Capture d&#39;écran 2026-12-03 133706" src="https://github.com/user-attachments/assets/e6d2b0da-0b45-4dc2-a5b6-9db86097cba9" />

*Capture d'écran 2026-12-03 133706 – REST : somme 4+5 = 9 (Swagger UI de calcul-service)*

### Test direct du serveur gRPC avec Postman (étape C.5)

Postman (mode gRPC, adresse `localhost:9093`, méthode `Calcul / Calculer` découverte par réflexion) :

| Message envoyé | Statut gRPC | Réponse |
|---|---|---|
| `{"operateur":"somme","a":8,"b":2}` | `0 OK` | `resultat: 10`, `port: 8083` |
| `{"operateur":"somme","a":10,"b":7}` | `0 OK` | `resultat: 17`, `port: 8083` |
| `{"operateur":"division","a":8,"b":0}` | `3 INVALID_ARGUMENT` | « Erreur : Division par 0 impossible » |
| `{"operateur":"racine","a":8,"b":0}` | `3 INVALID_ARGUMENT` | « Erreur : Operateur inconnu : racine » |

<img width="1217" height="906" alt="Capture d&#39;écran 2026-12-03 215114" src="https://github.com/user-attachments/assets/eb424912-74fb-42cd-8fa6-e3eeb72950a1" />

*Capture d'écran 2026-12-03 215114 – Postman gRPC : somme 8+2 = 10 (port 8083)*

<img width="1027" height="831" alt="Capture d&#39;écran 2026-12-03 220947" src="https://github.com/user-attachments/assets/55e37e83-3d77-4832-b1ca-cfa3e2928c8f" />

*Capture d'écran 2026-12-03 220947 – Postman gRPC : somme 10+7 = 17 (port 8083)*

<img width="935" height="841" alt="Capture d&#39;écran 2026-12-03 221244" src="https://github.com/user-attachments/assets/78a18509-ed94-405e-ab24-6bcd2197894b" />

*Capture d'écran 2026-12-03 221244 – Postman gRPC : division par zéro (INVALID_ARGUMENT)*

<img width="960" height="862" alt="Capture d&#39;écran 2026-12-03 221303" src="https://github.com/user-attachments/assets/0158988d-f534-4669-ada9-00fbfb811343" />

*Capture d'écran 2026-12-03 221303 – Postman gRPC : opérateur inconnu (INVALID_ARGUMENT)*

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

<img width="1827" height="896" alt="Capture d&#39;écran 2026-12-03 213829" src="https://github.com/user-attachments/assets/c7e3d59a-148a-4bf4-bd56-94336897dd7d" />

*Capture d'écran 2026-12-03 213829 – historique-service : POST /operations somme 8+2 (201)*

<img width="1917" height="945" alt="Capture d&#39;écran 2026-12-03 215933" src="https://github.com/user-attachments/assets/c0cda81d-4225-4463-9428-eed920e1643b" />

*Capture d'écran 2026-12-03 215933 – historique-service : GET /operations (liste des opérations)*

<img width="1855" height="952" alt="Capture d&#39;écran 2026-12-03 215400" src="https://github.com/user-attachments/assets/ba6bb366-f8f7-4190-a209-2917d058b989" />

*Capture d'écran 2026-12-03 215400 – historique-service : POST /operations somme 600+1 (201, résultat 601)*

<img width="1746" height="865" alt="Capture d&#39;écran 2026-12-03 215657" src="https://github.com/user-attachments/assets/d175adb9-8a83-4ab6-890b-0b92efe22f37" />

*Capture d'écran 2026-12-03 215657 – historique-service : POST /operations produit 60×1 (201)*

<img width="1822" height="961" alt="Capture d&#39;écran 2026-12-03 215726" src="https://github.com/user-attachments/assets/591e5c65-3151-4c9e-8ebb-28957aba6c62" />

*Capture d'écran 2026-12-03 215726 – historique-service : POST /operations division 7÷2 (201, 3.5)*

Les traces gRPC dans les consoles des deux instances alternent entre `[calcul-service:8083]` et `[calcul-service:8084]` : c'est la répartition de charge écrite à la main dans `CalculGrpcClient`.

### Partie E : à travers la passerelle et le dépôt de configuration

**E.1 – Rien n'a changé pour le client.** La passerelle (8888) route uniquement du HTTP. `/actuator/gateway/routes` liste les routes dynamiques `CALCUL-SERVICE`, `HISTORIQUE-SERVICE` et `CONFIG-SERVICE` (`lb://...`, filtre `RewritePath`) ; aucune ne mentionne un port gRPC.

<img width="1917" height="560" alt="Capture d&#39;écran 2026-12-03 214314" src="https://github.com/user-attachments/assets/78140c1b-6c15-4d95-91a5-87944fbd3d46" />

*Capture d'écran 2026-12-03 214314 – Passerelle : /actuator/gateway/routes*

Test via la passerelle : `POST /historique-service/operations` avec `{"operateur":"soustraction","a":10,"b":4}` → **201**, `id:6`, `resultat: 6`, puis `GET /historique-service/operations` liste bien les opérations 1 à 6.

> 📷 **<img width="1746" height="987" alt="Capture d&#39;écran 2026-12-03 215846" src="https://github.com/user-attachments/assets/e2981303-9df7-4382-a50f-f6e723a6cbdf" />
** – Requête soustraction
> 📷 **<img width="1796" height="952" alt="Capture d&#39;écran 2026-12-03 215851" src="https://github.com/user-attachments/assets/f5a105e8-72e6-4bc9-9a47-5c34018833f5" />
** – Réponse soustraction
> 📷 **<img width="1888" height="968" alt="Capture d&#39;écran 2026-12-03 215921" src="https://github.com/user-attachments/assets/2ceffa81-1a8a-40b1-a9b0-e73b31c0b962" />
** – GET operations via passerelle
> 📷 **<img width="1917" height="945" alt="Capture d&#39;écran 2026-12-03 215933" src="https://github.com/user-attachments/assets/778446ca-2777-4caa-ad83-5dbb36c7fead" />
** – Liste des opérations

**E.2 – Limite modifiée dans le dépôt Git.** Dans `calcul-service.properties` : `calcul.max-operande=500`, commit, puis `POST /actuator/refresh` sur une seule instance. Constat :

- l'instance rafraîchie applique la nouvelle limite aux appels **REST** comme **gRPC** : `600 + 1` → `INVALID_ARGUMENT` « Erreur : operande hors limite (max 500) » (Postman, port 9093) et **400** sur le Swagger de 8083 ;
- l'autre instance, non rafraîchie, garde l'ancienne limite (2000) : c'est pourquoi le `POST somme 600,1` via `historique-service` a répondu 201 / `601` (capture ci-dessus, requête routée vers l'instance non rafraîchie). **Toutes les instances doivent être rafraîchies** pour avoir un comportement cohérent.

<img width="1275" height="887" alt="Capture d&#39;écran 2026-12-03 215158" src="https://github.com/user-attachments/assets/b7492bcf-87f1-4aed-85a1-898103d91db1" />

*Capture d'écran 2026-12-03 215158 – Postman gRPC : somme 600+1 refusée (limite 500)*

<img width="1838" height="952" alt="Capture d&#39;écran 2026-12-03 215253" src="https://github.com/user-attachments/assets/9a57fef5-8f1d-4306-a4e3-d8e1e2aae530" />

*Capture d'écran 2026-12-03 215253 – REST (8083) : somme 600+1 refusée, erreur 400 (limite 500)*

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
