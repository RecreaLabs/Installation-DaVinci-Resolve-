# Installation DaVinci Resolve sur Ubuntu 24.04

## Problème 1 — Packages manquants détectés par l'installeur

**Message :**
```
Missing or outdated system packages detected.
Please install the following missing packages:
    libapr1 libaprutil1 libasound2 libglib2.0-0
```

**Cause :** Sur Ubuntu 24.04, les noms de packages ont changé (suffixe `t64`).

**Solution :**
```bash
sudo apt update && sudo apt install -y \
  libapr1t64 \
  libaprutil1t64 \
  libasound2t64 \
  libglib2.0-0t64
```

---

## Problème 2 — PPA incompatible bloquant `apt update`

**Message :**
```
E: The repository 'https://ppa.launchpadcontent.net/gezakovacs/ppa/ubuntu noble Release'
does not have a Release file.
```

**Solution :**
```bash
sudo add-apt-repository --remove ppa:gezakovacs/ppa
sudo apt update
```

---

## Problème 3 — L'installeur refuse toujours les packages malgré l'installation

**Cause :** L'installeur cherche les anciens noms exacts et ne reconnaît pas les variantes `t64`.

**Solution — forcer l'installation en ignorant la vérification :**
```bash
sudo SKIP_PACKAGE_CHECK=1 ./DaVinci_Resolve_*_Linux.sh
```

---

## Problème 4 — DaVinci ne s'ouvre pas après installation

**Diagnostic :**
```bash
/opt/resolve/bin/resolve
```

**Message :**
```
/lib/x86_64-linux-gnu/libpango-1.0.so.0: undefined symbol: g_once_init_leave_pointer
```

**Cause :** Conflit entre les libs `glib` embarquées par DaVinci (anciennes) et les libs système (plus récentes).

**Solution — désactiver les libs glib bundlées :**
```bash
cd /opt/resolve/libs
sudo mkdir -p disabled_libs
sudo mv libglib-2.0.so* disabled_libs/
sudo mv libgmodule-2.0.so* disabled_libs/
sudo mv libgobject-2.0.so* disabled_libs/
sudo mv libgio-2.0.so* disabled_libs/
```

> On déplace plutôt que supprimer pour pouvoir revenir en arrière si besoin.

---

## Problème 5 — Warning CUDA / driver NVIDIA incompatible

**Message :**
```
DaVinci Resolve is unable to run in CUDA mode as the installed NVIDIA driver
is incompatible. Please upgrade your NVIDIA driver for optimal performance.
```

**Solution :**
```bash
ubuntu-drivers devices
sudo ubuntu-drivers autoinstall
# ou manuellement :
sudo apt install -y nvidia-driver-560
sudo reboot
```

---

## Problème 6 — Texte des menus trop petit (HiDPI)

**Solution :** Réglé directement dans les préférences de DaVinci Resolve → **UI Scale à 200%**

> C'est la méthode la plus propre, gérée nativement par l'application.

---

## Résumé des actions clés

| Étape | Action |
|---|---|
| Packages renommés | Installer les variantes `t64` |
| PPA obsolète | Supprimer `ppa:gezakovacs/ppa` |
| Vérification packages | Bypasser avec `SKIP_PACKAGE_CHECK=1` |
| Conflit glib | Déplacer les libs bundlées vers `disabled_libs/` |
| Driver NVIDIA | Mettre à jour via `ubuntu-drivers autoinstall` |
| Scaling UI | Passer à 200% dans les préférences DaVinci |

---

*Ubuntu 24.04 LTS (Noble) — DaVinci Resolve 19.x*
