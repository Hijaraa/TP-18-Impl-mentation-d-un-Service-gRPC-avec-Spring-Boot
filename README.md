# TP18 - Implémentation d'un Service gRPC avec Spring Boot

Ce projet implémente un service gRPC pour la gestion de comptes bancaires en utilisant Spring Boot.

## 📋 Description

Le service gRPC expose les fonctionnalités suivantes :
- **AllComptes** : Récupérer tous les comptes
- **CompteById** : Récupérer un compte par son ID
- **TotalSolde** : Obtenir les statistiques sur les soldes (nombre, somme, moyenne)
- **SaveCompte** : Créer un nouveau compte

## 🛠️ Technologies utilisées

- **Spring Boot 3.5.8**
- **Java 17**
- **gRPC** (Google Remote Procedure Call)
- **Protocol Buffers (protobuf)**
- **Spring Data JPA**
- **H2 Database** (base de données en mémoire)
- **Maven**

## 📁 Structure du projet

```
src/
├── main/
│   ├── java/ma/projet/grpc/
│   │   ├── controllers/CompteServiceImpl.java  # Implémentation du service gRPC
│   │   ├── entities/Compte.java                 # Entité JPA
│   │   ├── repositories/CompteRepository.java  # Repository Spring Data
│   │   ├── services/CompteService.java          # Service métier
│   │   └── Tp18Application.java                 # Classe principale
│   └── resources/
│       ├── CompteService.proto                  # Définition du service gRPC
│       └── application.properties                # Configuration
└── test/
    └── java/ma/projet/grpc/
        └── Tp18ApplicationTests.java
```

## 🚀 Installation et exécution

### Prérequis

- Java 17 ou supérieur
- Maven 3.6+ (ou utilisez le wrapper Maven inclus : `mvnw`)

### Compilation

```bash
# Utiliser le wrapper Maven
./mvnw clean compile

# Ou avec Maven installé
mvn clean compile
```

### Exécution

```bash
# Utiliser le wrapper Maven
./mvnw spring-boot:run

# Ou avec Maven installé
mvn spring-boot:run
```

L'application démarre sur le port **9090** pour le service gRPC.

### Génération des classes gRPC

Les classes Java sont générées automatiquement depuis le fichier `.proto` lors de la compilation Maven grâce au plugin `protobuf-maven-plugin`.

## 🔧 Configuration

Le fichier `application.properties` contient :
- Port gRPC : **9090**
- Base de données H2 en mémoire
- Configuration JPA/Hibernate

## 📡 Service gRPC

### Types de compte

- `COURANT` : Compte courant
- `EPARGNE` : Compte épargne

### Méthodes disponibles

1. **AllComptes** : Retourne la liste de tous les comptes
2. **CompteById** : Retourne un compte spécifique par ID
3. **TotalSolde** : Retourne les statistiques (nombre, somme totale, moyenne)
4. **SaveCompte** : Crée un nouveau compte avec un ID généré automatiquement (UUID)

## 🧪 Tests

```bash
./mvnw test
```

## 📝 Notes

- La base de données H2 est en mémoire, les données sont perdues au redémarrage
- Les IDs de compte sont générés automatiquement avec UUID
- Le service gRPC est accessible sur le port 9090

## 👤 Auteur

TP18 - Implémentation d'un Service gRPC avec Spring Boot

