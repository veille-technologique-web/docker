### 🐳 Définition de **Docker**

**Docker** est une plateforme open-source qui permet de **créer, déployer et exécuter des applications dans des conteneurs**.
Un **conteneur** est un environnement isolé qui regroupe tout ce dont une application a besoin pour fonctionner : le code, les dépendances, les bibliothèques et les configurations.

---

### ⚙️ En d’autres termes

Docker permet aux développeurs de :

* **Uniformiser** le comportement d’une application, quel que soit l’environnement (Windows, Linux, macOS, serveur…).
* **Isoler** chaque service dans un conteneur indépendant.
* **Automatiser** le déploiement et la mise à jour grâce à des fichiers de configuration (`Dockerfile`, `docker-compose.yml`).

---

### 🧩 Exemple simple

```bash
# Créer et exécuter un conteneur nginx
docker run -d -p 8080:80 nginx
```

👉 Cette commande lance un serveur web **nginx** accessible sur `http://localhost:8080`.

---

### 🧠 En résumé

| Concept        | Description                                   |
| -------------- | --------------------------------------------- |
| **Image**      | Modèle de conteneur (comme un blueprint)      |
| **Conteneur**  | Instance en cours d’exécution d’une image     |
| **Dockerfile** | Script décrivant comment construire une image |
| **Docker Hub** | Registre public d’images prêtes à l’emploi    |

> 💡 Docker facilite la portabilité, la cohérence et la rapidité du développement et du déploiement d’applications.
