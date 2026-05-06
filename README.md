# Dev10-Sonarqube
Sonarqube
# DevOps Experiment – Maven + Jenkins + SonarQube Integration

## Step 1: Create Maven Project

Run the following command:

```bash
mvn archetype:generate \
-DgroupId=com.example \
-DartifactId=demo-project \
-DarchetypeArtifactId=maven-archetype-quickstart \
-DinteractiveMode=false
```

---

## Step 2: Build Project

```bash
cd demo-project
mvn clean install
```

---

## Step 3: Modify `pom.xml`

Add the following inside the existing `<properties>` tag:

```xml
<properties>
    <sonar.host.url>http://localhost:9000</sonar.host.url>
</properties>
```

Add the following inside the `<build>` tag before `<pluginManagement>`:

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.sonarsource.scanner.maven</groupId>
            <artifactId>sonar-maven-plugin</artifactId>
            <version>3.9.1.2184</version>
        </plugin>
    </plugins>
</build>
```

---

# Complete `pom.xml`

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>demo-project</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>

        <!-- SonarQube URL -->
        <sonar.host.url>http://localhost:9000</sonar.host.url>
    </properties>

    <build>
        <plugins>

            <!-- SonarQube Plugin -->
            <plugin>
                <groupId>org.sonarsource.scanner.maven</groupId>
                <artifactId>sonar-maven-plugin</artifactId>
                <version>3.9.1.2184</version>
            </plugin>

        </plugins>
    </build>

</project>
```

---

## Step 4: Push Code to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin YOUR_GITHUB_REPO_URL
git push -u origin main
```

---

# Jenkins Setup

## Step 5: Install Required Jenkins Plugins

Go to:

```text
Manage Jenkins → Plugins
```

Install:

* Git Plugin
* Maven Integration Plugin
* SonarQube Scanner Plugin

---

## Step 6: Configure SonarQube in Jenkins

Go to:

```text
Manage Jenkins → Configure System
```

### Add SonarQube Server

```text
Name: SonarQube
URL: http://localhost:9000
```

### Add Token

```text
Kind: Secret Text
Secret: <your-sonarqube-token>
ID: sonar-token
```

Click **Save**

---

## Step 7: Configure Maven

Go to:

```text
Manage Jenkins → Tools
```

Add Maven:

```text
Name: Maven
Install automatically OR provide Maven path
```

Click **Save**

---

# Create Jenkins Job

## Step 8: Create Freestyle Project

```text
New Item → Enter Project Name → Freestyle Project → OK
```

---

## Step 9: Configure Git

Go to:

```text
Source Code Management → Git
```

Add:

```text
Repository URL: YOUR_GITHUB_REPO_URL
Branch: main
```

---

## Add Build Steps

### Build Step 1

```text
Add Build Step → Top Level Maven Targets
```

Goals:

```bash
clean install
```

---

### Build Step 2

```text
Add Build Step → Top Level Maven Targets
```

Goals:

```bash
clean verify sonar:sonar \
-Dsonar.projectKey=demo-project \
-Dsonar.host.url=http://localhost:9000 \
-Dsonar.login=YOUR_TOKEN
```

---

## Step 10: Build the Project

Click:

```text
Build Now
```

---

# SonarQube Dashboard

## Step 11: Open SonarQube

```text
http://localhost:9000
```

---

# Introduce Errors for Testing

## Step 12: Modify `App.java`

Replace code with:

```java
public class App {

    public static void main(String[] args) {

        int x = 10 / 0; // Bug

        if (true) { // Code smell
            System.out.println("Hello");
        }

        String password = "12345"; // Vulnerability
    }
}
```

---

## Step 13: Commit and Push Changes

```bash
git add .
git commit -m "Added code issues for SonarQube testing"
git push origin main
```

---

## Step 14: Rebuild in Jenkins

Click:

```text
Build Now
```

---

## Step 15: Verify in SonarQube

Open:

```text
http://localhost:9000
```

Check for:

* Bugs
* Vulnerabilities
* Code Smells
* Quality Gate Status

---

# Commands Summary

## Maven Commands

```bash
mvn clean install
mvn clean verify sonar:sonar
```

---

## Git Commands

```bash
git init
git add .
git commit -m "message"
git push origin main
```

---

# Technologies Used

* Java
* Maven
* Jenkins
* SonarQube
* GitHub

