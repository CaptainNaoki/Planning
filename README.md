# Mon Planning – PWA avec Notifications Push

## 🗂 Fichiers inclus
- `index.html` — l'application
- `sw.js` — service worker (offline + push)
- `manifest.json` — config PWA iPhone
- `vercel.json` — config Vercel (cron + headers)
- `api/notify.js` — fonction serverless (envoi des notifications)
- `icon-192.png` / `icon-512.png` — icônes de l'app

---

## 🔔 Étape 1 – Créer ton compte OneSignal (5 min)

1. Va sur **https://onesignal.com** → Sign Up (gratuit)
2. **New App → Web**
3. Nom : `Mon Planning`
4. Plateforme : **Web Push**
5. Site URL : `https://TON_PROJET.vercel.app`
6. Désactive "Show native prompt" → tu gères toi-même
7. **Save** → note ton **App ID** et ta **REST API Key**

---

## ☁️ Étape 2 – Déployer sur Vercel

### 2a – Préparer les fichiers
Dans `index.html`, ligne avec `appId:`, remplace :
```
REMPLACE_PAR_TON_ONESIGNAL_APP_ID
```
par ton vrai App ID OneSignal (ex: `"abc123-def456-..."`)

### 2b – Créer le projet sur Vercel
1. **vercel.com** → Add New → Project
2. Upload tous les fichiers du dossier (y compris le dossier `api/`)
3. Deploy → note ton URL (ex: `mon-planning-abc.vercel.app`)

### 2c – Variables d'environnement (secrets)
Sur Vercel → ton projet → **Settings → Environment Variables**, ajoute :

| Nom | Valeur |
|---|---|
| `ONESIGNAL_APP_ID` | ton App ID OneSignal |
| `ONESIGNAL_API_KEY` | ta REST API Key OneSignal |
| `CRON_SECRET` | un mot de passe que tu inventes (ex: `MonSecret2025`) |

Puis **Redeploy** (Settings → Deployments → Redeploy).

---

## 📱 Étape 3 – Installer sur iPhone

1. Safari → ton URL Vercel
2. Bouton **Partager (↑)** → **Sur l'écran d'accueil** → **Ajouter**
3. Ouvre l'app depuis l'écran d'accueil
4. Une bannière bleue apparaît → **Activer** les notifications
5. Accepte la demande de permission iOS

---

## ⏰ Notifications automatiques

Le cron Vercel appelle `/api/notify` plusieurs fois par jour (heure de Douala WAT) :

| Heure | Message |
|---|---|
| 6h00 | Bonne journée ! Rappel du programme du jour |
| 7h00 | Anglais – session matin |
| 12h00 | Pause productive – Anglais journée + Maths |
| 14h00 (Mer/Sam/Dim) | Cours coranique |
| 17h00 | Maths ISSEA – rappel |
| 20h00 | Anglais soir + Lecture |
| 22h00 | Dernière chance – tâches restantes |

---

## 🔄 Mettre à jour l'app

1. Modifie les fichiers
2. Dans `sw.js`, change `'v2.0.0'` → `'v2.0.1'`
3. Reupload sur Vercel
4. La bannière "Mettre à jour" apparaît sur ton iPhone
