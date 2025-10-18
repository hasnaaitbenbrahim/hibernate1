# Hibernate1 - Projet Hibernate avec MySQL

Ce projet démontre l'utilisation d'Hibernate ORM avec une base de données MySQL pour gérer des entités JPA.

## 📋 Description

Le projet implémente un système de gestion de salles et de machines avec les fonctionnalités suivantes :
- **Entités JPA** : Salle et Machine avec relations One-to-Many
- **Services CRUD** : Opérations Create, Read, Update, Delete
- **Requêtes nommées** : Recherche de machines par date d'achat
- **Configuration Hibernate** : Connexion à MySQL avec mapping automatique

## 🏗️ Architecture

```
src/main/java/
├── dao/
│   └── IDao.java                 # Interface générique pour les opérations CRUD
├── entities/
│   ├── Salle.java               # Entité Salle avec relation One-to-Many
│   └── Machine.java             # Entité Machine avec relation Many-to-One
├── services/
│   ├── SalleService.java        # Service pour les opérations sur Salle
│   └── MachineService.java      # Service pour les opérations sur Machine
├── util/
│   └── HibernateUtil.java       # Utilitaire pour la gestion de SessionFactory
└── tests/projets/agiles/hibernate1/
    └── Hibernate1.java          # Classe principale de test
```

## 🚀 Technologies Utilisées

- **Java 17**
- **Maven 3.x**
- **Hibernate 5.6.9.Final**
- **MySQL 8.x**
- **JPA 2.2**
- **JUnit 4.13.2**

## 📦 Dépendances Maven

```xml
<dependencies>
    <!-- Hibernate Core -->
    <dependency>
        <groupId>org.hibernate</groupId>
        <artifactId>hibernate-core</artifactId>
        <version>5.6.9.Final</version>
    </dependency>
    <!-- MySQL Connector -->
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>8.0.29</version>
    </dependency>
    <!-- JPA API -->
    <dependency>
        <groupId>javax.persistence</groupId>
        <artifactId>javax.persistence-api</artifactId>
        <version>2.2</version>
    </dependency>
    <!-- JUnit pour les tests -->
    <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>4.13.2</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

## 🗄️ Base de Données

### Prérequis
- MySQL 8.x installé et en cours d'exécution
- Base de données `base` créée
- Utilisateur `root` avec mot de passe vide (configurable dans `hibernate.cfg.xml`)

### Structure des Tables

```sql
-- Table Salles
CREATE TABLE salles (
    id INT AUTO_INCREMENT PRIMARY KEY,
    code VARCHAR(255)
);

-- Table Machine
CREATE TABLE Machine (
    id INT AUTO_INCREMENT PRIMARY KEY,
    ref VARCHAR(255),
    dateAchat DATE,
    salle_id INT,
    FOREIGN KEY (salle_id) REFERENCES salles(id)
);
```

## ⚙️ Configuration

1. **Cloner le projet** :
   ```bash
   git clone https://github.com/hasnaaitbenbrahim/hibernate1.git
   cd hibernate1
   ```

2. **Configurer la base de données** :
   - Modifier `src/main/resources/hibernate.cfg.xml` si nécessaire
   - Créer la base de données MySQL `base`
   - Créer les tables (voir section Base de Données)

3. **Compiler le projet** :
   ```bash
   mvn clean compile
   ```

4. **Exécuter l'application** :
   ```bash
   mvn exec:java -Dexec.mainClass="tests.projets.agiles.hibernate1.Hibernate1"
   ```

## 🧪 Fonctionnalités

### Entités
- **Salle** : Représente une salle avec un code unique
- **Machine** : Représente une machine avec référence, date d'achat et salle associée

### Services
- **SalleService** : Gestion complète des salles (CRUD)
- **MachineService** : Gestion complète des machines + recherche par date

### Requêtes Spécialisées
- `findBetweenDate()` : Recherche des machines achetées entre deux dates

## 📝 Exemple d'Utilisation

```java
// Création d'une salle
SalleService salleService = new SalleService();
Salle salle = new Salle("A1");
salleService.create(salle);

// Création d'une machine
MachineService machineService = new MachineService();
Machine machine = new Machine("M123", new Date(), salle);
machineService.create(machine);

// Recherche par date
Date d1 = new Date(110, 0, 1); // 1er janvier 2010
Date d2 = new Date(); // Date actuelle
List<Machine> machines = machineService.findBetweenDate(d1, d2);
```

## 🔧 Développement

### Structure du Projet
- **DAO Pattern** : Interface générique pour les opérations CRUD
- **Service Layer** : Couche métier avec gestion des transactions
- **Entity Layer** : Entités JPA avec annotations Hibernate
- **Utility Layer** : Gestion centralisée de SessionFactory

### Bonnes Pratiques Implémentées
- Gestion des transactions avec rollback automatique
- Fermeture des sessions dans les blocs `finally`
- Gestion d'erreurs avec logging approprié
- Configuration externalisée dans `hibernate.cfg.xml`

## 📄 Licence

Ce projet est à des fins éducatives et de démonstration.

## 👨‍💻 Auteur

Projet développé dans le cadre d'un TP Hibernate/JPA.

---

**Note** : Assurez-vous que MySQL est en cours d'exécution et que la base de données `base` existe avant d'exécuter l'application.
