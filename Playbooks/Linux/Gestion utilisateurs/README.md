# Playbook Ansible – Gestion des utilisateurs Linux (Debian / Ubuntu)

## Structure des fichiers

```
.
├── manage_users.yml              ← Playbook principal (ne pas modifier)
├── inventory.ini                 ← Inventaire des serveurs
│
├── group_vars/
│   ├── all.yml                   ← Utilisateurs communs à TOUS les serveurs
│   ├── debian_servers.yml        ← Utilisateurs communs aux Debian uniquement
│   └── ubuntu_servers.yml        ← Utilisateurs communs aux Ubuntu uniquement
│
├── host_vars/
│   ├── debian01.yml              ← Utilisateurs propres à debian01
│   └── ubuntu01.yml              ← Utilisateurs propres à ubuntu01
│
└── templates/
    └── sudoers_user.j2           ← Template sudoers (ne pas modifier)
```

---

## Logique de fusion

Le playbook utilise deux variables que vous déclarez dans vos fichiers de vars :

| Variable | Où la déclarer | Effet |
|---|---|---|
| `users_common` | `group_vars/all.yml` ou `group_vars/<groupe>.yml` | Appliqué à tous les serveurs du groupe |
| `users_specific` | `host_vars/<hostname>.yml` | Appliqué à ce seul serveur |

À l'exécution, le playbook **fusionne** les deux listes. En cas de même nom d'utilisateur, **`users_specific` (host_vars) prend la priorité**.

### Exemple concret

```
group_vars/all.yml       → sysadmin, ansible_svc
group_vars/debian_servers.yml → sysadmin, ansible_svc, debian_ops
host_vars/debian01.yml   → alice, olddev (delete)
```

Sur **debian01**, le playbook traitera : `sysadmin`, `ansible_svc`, `debian_ops`, `alice`, `olddev`.  
Sur **debian02** (sans host_vars), il traitera uniquement : `sysadmin`, `ansible_svc`, `debian_ops`.

> **Note :** Ansible ne fusionne pas automatiquement les listes de même nom entre `all.yml` et `debian_servers.yml`. Il faut donc répéter les entrées communes dans chaque fichier de groupe, ou n'utiliser que `all.yml` + `host_vars`.

---

## Syntaxe des entrées utilisateur

```yaml
users_common:           # ou users_specific dans host_vars
  - name: alice         # login Unix (obligatoire)
    action: create      # create | modify | delete (obligatoire)
    ssh_key: "ssh-ed25519 AAAA... alice@host"   # clé publique SSH
    sudo: true          # true = NOPASSWD:ALL  |  false = pas de sudo
    comment: "Alice Martin"   # GECOS (optionnel)
    shell: /bin/bash          # shell (optionnel, défaut: /bin/bash)
    groups: [docker]          # groupes supplémentaires (optionnel)

  # Plusieurs clés SSH pour un même utilisateur
  - name: bob
    action: create
    ssh_key:
      - "ssh-ed25519 AAAA... bob@poste1"
      - "ssh-rsa AAAA... bob@poste2"
    sudo: false

  # Supprimer un compte (supprime home + sudoers)
  - name: olduser
    action: delete
```

---

## Lancement

```bash
# Installer la collection requise (une seule fois)
ansible-galaxy collection install ansible.posix

# Vérification à blanc
ansible-playbook -i inventory.ini manage_users.yml --check --diff

# Tous les serveurs
ansible-playbook -i inventory.ini manage_users.yml

# Uniquement les Debian
ansible-playbook -i inventory.ini manage_users.yml --limit debian_servers

# Un seul serveur
ansible-playbook -i inventory.ini manage_users.yml --limit debian01
```

---

## Ce que fait le playbook par action

| Action | Résultat |
|---|---|
| `create` | Crée le compte + home, déploie la clé SSH, verrouille le MDP, configure sudoers si `sudo: true` |
| `modify` | Met à jour la clé SSH et/ou les droits sudo |
| `delete` | Supprime le compte, le home (`--remove`), et le fichier `/etc/sudoers.d/<user>` |

**Sécurité :** le mot de passe est toujours verrouillé (`password: "!"`) à la création — la seule façon de se connecter est via SSH par clé publique.