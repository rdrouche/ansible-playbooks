# 🐳 Maintenance Docker — Playbook Ansible

Playbook générique de redémarrage nocturne des conteneurs Docker, piloté via **Semaphore**.  
Un seul fichier de playbook pour tous les serveurs — la configuration de chaque hôte est externalisée dans ses `host_vars`.

---

## 📁 Structure du projet

```
inventory/
├── hosts.yml
└── host_vars/
    ├── s-dck-app-1.yml
    ├── s-dck-app-2.yml
    ├── s-dck-app-4.yml
    └── s-dck-app-dmz-1.yml

playbooks/
└── maintenance_docker.yml
```

---

## ⚙️ Fonctionnement

Le playbook s'exécute en **4 phases** dans l'ordre :

| Phase | Description |
|---|---|
| **1. Audit** | Détecte les dossiers contenant plusieurs fichiers compose en conflit |
| **2. Stacks prioritaires** | Redémarrage séquentiel garanti (`docker_stacks_priority`) avec options avancées |
| **3. Stacks standard** | Vérifie quelles stacks tournent, ne redémarre que celles actives (`docker_stacks`) |
| **4. Nettoyage** | `docker system prune --all --force` après une pause de 10s |

---

## 🗂️ Configuration par hôte (`host_vars`)

Toute la configuration est portée par le fichier `host_vars/<hostname>.yml`.  
Le playbook ne contient aucune liste de stacks en dur.

### Deux listes disponibles

| Variable | Rôle |
|---|---|
| `docker_stacks_priority` | Stacks traitées **en premier**, dans l'ordre défini, avec options spéciales |
| `docker_stacks` | Stacks traitées **en second**, uniquement si elles sont actives au moment de l'exécution |

### Options disponibles par stack

| Option | Type | Obligatoire | Description |
|---|---|---|---|
| `path` | string | ✅ | Chemin absolu du dossier contenant le fichier compose |
| `compose_files` | liste | ❌ | Multi-fichiers : génère `-f f1.yml -f f2.yml ...` |
| `compose_scale` | map | ❌ | Scale de services : génère `--scale svc=N` |
| `post_down_cmds` | liste | ❌ | Commandes shell exécutées **après** le `down`, avant le `up` |
| `extra_sleep` | int | ❌ | Pause en secondes après le `up` (défaut : `5`) |

---

## 📝 Exemple de `host_vars`

```yaml
# host_vars/s-dck-app-4.yml

# Stacks avec traitement spécial — exécutées en premier, dans l'ordre
docker_stacks_priority:

  - path: /containers/nexus3
    extra_sleep: 30

  - path: /containers/gitlab
    extra_sleep: 30
    post_down_cmds:
      - "rm -f /containers/gitlab/logs/nginx/*.log"
      - "rm -f /containers/gitlab/logs/gitaly/*.u"
      - "rm -f /containers/gitlab/logs/sidekiq/*.u"
      - "rm -f /containers/gitlab/logs/gitlab-workhorse/*.u"

  # Multi-fichiers compose
  - path: /containers/openboard
    compose_files:
      - docker-compose.yml
      - etherpad.yml
      - whiteboard.yml

  # Scale de workers
  - path: /containers/monapp
    compose_scale:
      worker: 2

  # Combinaison complète
  - path: /containers/autreapp
    compose_files:
      - docker-compose.yml
      - override.yml
    compose_scale:
      worker: 3
      beat: 1
    post_down_cmds:
      - "rm -f /containers/autreapp/tmp/*.pid"
    extra_sleep: 15

# Stacks standard — redémarrées uniquement si actives
docker_stacks:
  - path: /containers/traefik
  - path: /containers/zabbix-agent2
  - path: /containers/apt-cache-ng
  - path: /containers/erugo-ptf
```

---

## 🔍 Détection des fichiers compose

Docker Compose détecte automatiquement les fichiers dans cet ordre de priorité :

```
1. compose.yaml        ← prioritaire
2. compose.yml
3. docker-compose.yaml
4. docker-compose.yml  ← dernier recours
```

> ⚠️ Si un dossier contient **plusieurs fichiers compose** (ex: `compose.yml` + `docker-compose.yml`),
> Docker utilisera le plus prioritaire **sans avertissement**.  
> Le playbook détecte ces doublons et affiche un warning en début d'exécution.

Pour auditer manuellement les doublons sur un serveur :

```bash
find /containers -maxdepth 2 \( \
  -name "compose.yml" -o -name "compose.yaml" \) \
  -execdir sh -c '
    dir=$(pwd)
    has_old=false
    [ -f docker-compose.yml ] && has_old=true
    [ -f docker-compose.yaml ] && has_old=true
    $has_old && echo "DOUBLON: $dir"
  ' \;
```

---

## 🚀 Utilisation avec Semaphore

Un **seul template** suffit pour tous les serveurs :

| Champ Semaphore | Valeur |
|---|---|
| **Playbook** | `playbooks/maintenance_docker.yml` |
| **Inventory** | `inventory/hosts.yml` |
| **Limit** | `s-dck-app-1` *(adapter par serveur)* |
| **Schedule** | Cron nuit ex: `0 2 * * *` |

Chaque serveur dispose de son propre template Semaphore avec son `Limit` respectif,  
tous pointant sur le **même playbook**.

---

## 🐛 Dépannage fréquent

### `no such file or directory: \1`

Erreur de `regex_replace` avec backreférence `\\1`.  
Vérifier que le filtre Jinja utilise bien `'^'` et non `'^(.*)$'` :

```yaml
# ❌ Cassé
map('regex_replace', '^(.*)$', '-f \\1')

# ✅ Correct
map('regex_replace', '^', '-f ')
```

### Une stack n'est pas redémarrée

La stack n'apparaît pas dans `docker_stacks_priority` et n'avait aucun conteneur actif
au moment du check. Vérifier avec :

```bash
cd /containers/mastack && docker compose ps -q
```

### Le `down -v` supprime des volumes persistants

L'option `-v` supprime les volumes **anonymes** uniquement.  
Les volumes nommés (définis dans `docker-compose.yml` avec un nom explicite) ne sont pas affectés.