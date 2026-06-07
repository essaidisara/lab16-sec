# lab16-sec
# LAB 16 — Inspection HTTPS Android : Désactivation du SSL Pinning avec Objection + Burp Suite

## Prérequis

| Outil | Vérification |
|-------|-------------|
| Python 3.8+ | `python --version` |
| pip | `pip --version` |
| ADB | `adb version` |
| Frida (PC) | `frida --version` |
| Objection | `objection --version` |
| frida-server (Android) | même version que Frida PC |
| Burp Suite | lancé sur le PC |
| Appareil/Émulateur Android 8+ | Débogage USB activé |

---

## Étape 1 — Installer Objection et Frida sur le PC

```bash
pip install --upgrade objection frida frida-tools
```

**Vérifications :**
```bash
objection --version
frida --version
python -c "import frida; print(frida.__version__)"
```


---

## Étape 2 — Préparer l'appareil et démarrer frida-server

```bash
# Vérifier la connexion
adb devices

# Identifier l'architecture CPU
adb shell getprop ro.product.cpu.abi

# Pousser et lancer frida-server
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0 &"

# (Optionnel) Forwarder les ports
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043

# Vérifier que l'appareil est visible
frida-ps -Uai
```

>  La version de `frida` PC doit correspondre **exactement** à celle de `frida-server`.

---

## Étape 3 — Configurer le proxy Burp Suite

1. Lancer **Burp Suite** sur le PC
2. Proxy → Settings → changer l'interface de `127.0.0.1:8080` à `0.0.0.0:8080`
3. Sur l'émulateur, configurer le proxy Wi-Fi :
   ```bash
   adb shell settings put global http_proxy 10.0.2.2:8080
   ```
4. Installer la CA Burp depuis le navigateur de l'émulateur :
   ```
   http://10.0.2.2:8080
   ```
   → Télécharger et installer le certificat CA

>  Pour un émulateur Android Studio, l'IP du PC est toujours `10.0.2.2`

---

## Étape 4 — Lancer Objection et désactiver le SSL Pinning

**Identifier le package cible :**
```bash
frida-ps -Uai
```

**Option A — Spawn (recommandé) :**
```bash
objection -n com.example.app start --startup-command "android sslpinning disable"
```

**Option B — Attach (si l'app crashe au spawn) :**
```bash
# Ouvrir l'app manuellement, puis :
objection -n com.example.app start
# Dans la console Objection :
android sslpinning disable
```

**Résultat attendu :**
```
(agent) Custom TrustManager ready, overriding SSLContext.init()
(agent) Found com.android.org.conscrypt.TrustManagerImpl, overriding TrustManagerImpl.verifyChain()
(agent) Registering job XXXXXX. Name: android-sslpinning-disable
```

---

## Étape 5 — Validation

- Naviguer dans l'app pour générer du trafic
- Dans **Burp → Proxy → HTTP History** vérifier que les requêtes HTTPS apparaissent
- Dans la console Objection, surveiller les hooks déclenchés

**Commandes utiles dans Objection :**
```
android sslpinning disable
android hooking list activities
android hooking search classes pin
android hooking search classes okhttp
android hooking search classes conscrypt
jobs list
```

---

## Dépannage

| Problème | Solution |
|----------|----------|
| `Unable to find target application` | Ouvrir l'app manuellement avant de lancer Objection |
| `Frida server or gadget is not running` | Relancer `frida-server` sur l'appareil |
| Versions incompatibles | `frida --version` PC doit = version `frida-server` Android |
| Proxy ne voit rien | Vérifier `0.0.0.0:8080` dans Burp + pare-feu Windows |
| App crashe au spawn | Utiliser l'attach à la place |
| App utilise Cronet/natif | Utiliser un script Frida natif en complément |

**Réouvrir le pare-feu Windows pour Burp :**
```powershell
netsh advfirewall firewall add rule name="Burp8080" protocol=TCP dir=in localport=8080 action=allow
```

---

## preuves


<img width="470" height="386" alt="image" src="https://github.com/user-attachments/assets/d0bbeccc-8ecd-4220-9551-6ce0aa983653" />
<img width="469" height="164" alt="image" src="https://github.com/user-attachments/assets/d0eff943-18cb-48aa-a633-9fabf040d5a8" />

<img width="446" height="75" alt="image" src="https://github.com/user-attachments/assets/4d31f72c-f563-4938-98a7-4f4eb2fae7fd" />

<img width="476" height="367" alt="image" src="https://github.com/user-attachments/assets/8c572c91-7492-44ec-b2c2-14689779b8c7" />
<img width="468" height="363" alt="image" src="https://github.com/user-attachments/assets/ed269f24-63e1-4c7c-bab2-43745553f9c1" />
<img width="1906" height="799" alt="image" src="https://github.com/user-attachments/assets/753e0b01-ed77-4318-9f96-672baa0a2db4" />
<img width="480" height="250" alt="image" src="https://github.com/user-attachments/assets/c4864428-a3f0-44d0-8d3c-78f9bde3f9c0" />
<img width="884" height="239" alt="image" src="https://github.com/user-attachments/assets/cbd83bb4-e53a-4551-b8fb-ab6b45d86dd8" />
<img width="265" height="305" alt="image" src="https://github.com/user-attachments/assets/5de0fda5-c8bf-410b-85fd-712a69d507a9" />
<img width="959" height="377" alt="image" src="https://github.com/user-attachments/assets/8a7a4d16-d5d8-4a70-a54d-8bab7e7e8fc4" />
<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/458824ee-ae6e-4d16-be7c-d07b7c2250ca" />
