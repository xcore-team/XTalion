# Intégration Talion dans XCore

Ce document explique comment configurer et intégrer le plugin **Talion** (API Gateway & Load Balancer) au sein de l'écosystème **XCore**.

## 📋 Prérequis

*   **XCore Framework** : version 2.1.2 ou supérieure.
*   **Python** : 3.10+
*   **Dépendances** : `httpx` doit être installé dans l'environnement du framework.

---

## 🛠️ Configuration du Plugin (`plugin.yaml`)

Le fichier `plugin.yaml` définit comment le plugin interagit avec XCore.

### 1. Mode d'exécution
Talion doit fonctionner en mode `trusted` pour accéder aux services du noyau (Cache, RBAC).

```yaml
execution_mode: trusted
entry_point: src/main.py
framework_version: "2.1.2"
```

### 2. Permissions requises
Le plugin nécessite les permissions suivantes pour fonctionner correctement :

```yaml
permissions:
  - resource: "cache.*"
    actions: ["read", "write", "delete"]
    effect: allow
  - resource: "talion.*"
    actions: ["*"]
    effect: allow
```

---

## ⚙️ Variables d'Environnement (`env`)

La configuration des backends se fait via la section `env` du `plugin.yaml` ou via les variables d'environnement XCore.

| Variable | Description | Valeurs possibles | Défaut |
| :--- | :--- | :--- | :--- |
| `urls` | Mapping des services vers leurs URLs de backend | JSON/Dict | `{}` |
| `algorithm` | Algorithme de répartition de charge | `round_robin`, `weighted`, `least_connections` | `round_robin` |
| `proxy_timeout` | Timeout maximal vers les backends | float | `30.0` |
| `proxy_max_retries` | Nombre de tentatives en cas d'échec | int | `2` |

**Exemple de configuration des URLs :**
```yaml
env:
  urls:
    auth: ["http://auth-service:8000"]
    user: ["http://user-1:9000", "http://user-2:9000"]
  algorithm: "round_robin"
```

---

## 🚀 Utilisation de la Gateway

Une fois chargé, Talion expose automatiquement un routeur FastAPI.

### Routage Proxy
Le routage se fait selon le pattern : `/{service}/{path}`.

*   **Exemple** : Une requête vers `GET /user/profile` sera transmise à l'un des nœuds configurés pour le service `user`.
*   **Authentification** : Talion utilise `get_current_user` de XCore. Toute requête doit inclure un header d'authentification valide reconnu par XCore.

### En-têtes Transmis
Le proxy filtre les headers "Hop-by-Hop" et transmet le reste aux backends.

---

## 📡 Interface IPC (Inter-Process Communication)

Les autres plugins XCore peuvent interagir avec Talion via des appels IPC.

| Action | Description |
| :--- | :--- |
| `talion.health` | Récupère l'état de santé des services et des nœuds. |
| `talion.services` | Liste les services enregistrés et la configuration actuelle. |
| `xflow.integration` | Retourne le contrat d'intégration XFlow du plugin. |

---

## 💾 Gestion de l'état (Stateless)

Talion est conçu pour être **totalement stateless**. Il utilise le service `cache` de XCore (généralement Redis) pour :
1.  Stocker la liste des nœuds sains.
2.  Suivre les connexions actives (pour `least_connections`).
3.  Synchroniser l'état entre plusieurs instances de Talion.
