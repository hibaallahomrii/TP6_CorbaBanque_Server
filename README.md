# TP 6 : Service Banque en CORBA — Partie Serveur

**Faculté des Sciences de Sfax – Département d'Informatique et des Communications**

**Matière :** Développement d'applications réparties

**Auditoire :** LSI 3

**Année universitaire :** 2026 – 2027

**Étudiante :** Hiba Allah Omri

**Dépôt du client :** https://github.com/hibaallahomrii/TP6_CorbaBanque_Client

---

## Objectif

Réaliser une application répartie client-serveur en Java avec le middleware **CORBA**. Le serveur gère un ensemble de comptes bancaires, chacun identifié par un **code** et un **solde**. Les clients peuvent, à distance :

- créer un compte avec une somme initiale ;
- verser une somme sur un compte ;
- retirer une somme d'un compte ;
- consulter un compte ;
- consulter la liste de tous les comptes ;
- convertir un montant d'euros (€) en dinars tunisiens (DT).

## Environnement

- JDK 1.8 (outils CORBA `idlj` et `tnameserv` inclus)
- IntelliJ IDEA
- Git / GitHub

---

## Architecture

```mermaid
flowchart LR
    subgraph C["Projet Client"]
        BC["BanqueClient"]
        ST["Stub<br/>_IBanqueRemoteStub"]
        BC --> ST
    end

    subgraph NS["Naming Service"]
        TN["tnameserv<br/>iiop://localhost:900<br/>nom : BK"]
    end

    subgraph S["Projet Serveur"]
        BS["BanqueServer"]
        POA["RootPOA<br/>Skeleton IBanqueRemotePOA"]
        IMPL["Servant<br/>BanqueImpl"]
        BS --> POA --> IMPL
    end

    BS -- "1. rebind(BK)" --> TN
    BC -- "2. lookup(BK)" --> TN
    ST <-- "3. Appels distants (IIOP / ORB)" --> POA
```

### Déroulement d'un appel

```mermaid
sequenceDiagram
    participant Client as BanqueClient
    participant Stub as Stub
    participant NS as tnameserv
    participant POA as POA / Skeleton
    participant Impl as BanqueImpl

    Note over POA,Impl: Au démarrage, BanqueServer enregistre le servant sous le nom BK
    Client->>NS: lookup("BK")
    NS-->>Client: référence CORBA
    Client->>Stub: IBanqueRemoteHelper.narrow(ref)
    Client->>Stub: verser(200, 1)
    Stub->>POA: requête IIOP
    POA->>Impl: verser(200, 1)
    Impl-->>POA: OK
    POA-->>Stub: réponse
    Stub-->>Client: retour de l'appel
```

## Structure du projet

```
TP6_CorbaBanque_Server/
└── src/
    ├── Banque.idl                     # interface IDL du service
    ├── jndi.properties                # adresse du Naming Service
    ├── corbaBanque/                   # classes générées par idlj
    ├── service/BanqueImpl.java        # servant (code métier)
    └── corbaServer/BanqueServer.java  # programme serveur
```

---

## Étape 1 : Préparation de l'espace de travail

- Création du répertoire `HibaAllahOmri_LSI3_DevAppReparties`, utilisé comme workspace.
- Vérification du JDK avec `java -version` (version 1.8).
- Sélection du SDK 1.8 dans IntelliJ (**File > Project Structure > SDK**).

Le JDK 1.8 est indispensable : c'est la dernière version qui fournit encore les outils CORBA (`idlj`, `tnameserv`) et les packages `org.omg.*`.

---

## Étape 2 : Développement du Serveur

### 2.1 Interface IDL : `Banque.idl`

```idl
module corbaBanque {

    struct Compte {
        long code;
        float solde;
    };

    typedef sequence<Compte> tabComptes;

    interface IBanqueRemote {
        void creerCompte(in Compte cpte);
        void verser(in float mt, in long code);
        void retirer(in float mt, in long code);
        Compte getCompte(in long code);
        tabComptes getComptes();
        double conversion(in float mt);
    };
};
```

### 2.2 Compilation de l'IDL

Dans le dossier `src` :

```
idlj -fall -v Banque.idl
```

L'option `-fall` génère à la fois le côté client et le côté serveur, dans le package `corbaBanque` :

| Classe générée | Rôle |
|---|---|
| `_IBanqueRemoteStub` | **Stub** : représente l'objet distant côté client |
| `IBanqueRemotePOA` | **Skeleton** : reçoit les requêtes côté serveur |
| `IBanqueRemoteOperations` | signatures des méthodes à implémenter |
| `IBanqueRemote` | interface CORBA du service |
| `IBanqueRemoteHelper` | conversion de référence (`narrow`) |
| `IBanqueRemoteHolder`, `CompteHolder`, `tabComptesHolder` | passage de paramètres |
| `Compte`, `CompteHelper`, `tabComptesHelper` | type `Compte` et tableau de comptes |

### 2.3 Servant : `service.BanqueImpl`

`BanqueImpl` hérite de `IBanqueRemotePOA` et implémente toutes les méthodes de `IBanqueRemoteOperations` :

- les comptes sont stockés dans une `TreeMap<Integer, Compte>` (triée par code) ;
- les méthodes sont `synchronized`, car plusieurs clients peuvent appeler le serveur en même temps ;
- les cas d'erreur (compte inexistant, compte déjà existant, montant négatif, solde insuffisant) lèvent une exception CORBA `BAD_PARAM`, transmise au client ;
- `conversion` applique un taux de **1 € = 3,4 DT**.

### 2.4 Configuration JNDI : `jndi.properties`

```
java.naming.factory.initial = com.sun.jndi.cosnaming.CNCtxFactory
java.naming.provider.url = iiop://localhost:900
```

### 2.5 Serveur : `corbaServer.BanqueServer`

Le serveur :

1. initialise l'**ORB** : `ORB.init(args, null)` ;
2. récupère le **RootPOA** et active son **POAManager** ;
3. crée un `InitialContext` JNDI (lu depuis `jndi.properties`) ;
4. crée le servant `BanqueImpl` ;
5. obtient sa référence avec `servant_to_reference` et l'enregistre dans l'annuaire sous le nom **`BK`** (`ctx.rebind`) ;
6. lance `orb.run()` pour attendre les requêtes des clients.

---

## Étape 3 : Développement du Client

Le client est dans un dépôt séparé : https://github.com/hibaallahomrii/TP6_CorbaBanque_Client

Il reprend `Banque.idl` et `jndi.properties`, recompile l'IDL, puis appelle le service via le Stub.

---

## Étape 4 : Exécution

L'ordre de lancement est obligatoire : **Naming Service → Serveur → Client**.

1. Lancer l'annuaire, dans un cmd :
   ```
   tnameserv
   ```
2. Lancer la classe `corbaServer.BanqueServer`.
3. Lancer la classe `corbaClient.BanqueClient` (dépôt client).

Sortie attendue côté serveur :

```
Serveur Banque prêt, en attente des clients...
[Serveur] Compte créé : 1 (solde = 1000.0)
[Serveur] Compte créé : 2 (solde = 500.0)
[Serveur] Compte créé : 3 (solde = 250.5)
[Serveur] Versement de 200.0 sur le compte 1
[Serveur] Retrait de 100.0 du compte 2
```

---

## Conclusion

Ce TP montre le fonctionnement complet d'une application CORBA :

- l'**IDL** décrit le contrat indépendamment du langage ;
- `idlj` génère automatiquement le Stub et le Skeleton ;
- le **POA** gère le cycle de vie du servant ;
- le **Naming Service** (`tnameserv`), consulté via JNDI, permet au client de trouver l'objet distant par son nom.

Le client appelle ainsi des méthodes distantes comme s'il s'agissait d'appels locaux.
