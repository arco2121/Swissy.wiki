# Installation

This page explains how to get Swissy running locally. Replace any TODOs below with the project-specific build tool and commands used in this repository.

Prerequisites
- Java Development Kit (JDK) 11 or higher (adjust according to project requirements)
- Git
- Gradle 

Clone the repository
```
git clone https://github.com/arco2121/Swissy.git
cd Swissy
```

Build with Maven
```
# If the project uses Maven
mvn clean package
# Artifact will be in target/ (e.g. target/swissy-<version>.jar)
```

Run the packaged application
```
# Example (adjust the jar name)
java -jar target/swissy-<version>.jar
```

Or just download the android installation package