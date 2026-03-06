# Android Java – Calcul Impôt Immobilier

## 📖 Description
Cette application Android simple permet de calculer un impôt immobilier basé sur :
- La **surface** du logement (en m²).
- Le **nombre de pièces**.
- La présence ou non d’une **piscine**.

Le calcul se fait via un bouton, et le résultat est affiché dans un `TextView`.

---

## 📂 Structure du projet
```
app/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── example/
│       │           └── lab2/
│       │               └── MainActivity.java
│       └── res/
│           └── layout/
│               └── activity_main.xml
└── AndroidManifest.xml
```
---
## 📲 Installation de l’APK

Pour installer l’APK de ce projet Android :

1. **Compiler l’application**  
   - Ouvrir le projet dans **Android Studio**.  
   - Aller dans le menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
   - <img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/f8013d07-8ca0-44f1-ba68-70147e031e22" />
   - Le fichier APK sera généré dans le dossier :  
     ```
     app/build/outputs/apk/debug/app-debug.apk
     ```
     - <img width="842" height="504" alt="image" src="https://github.com/user-attachments/assets/3306be27-b1b4-4994-8cc2-cb0cb33743fe" />
2. **Transférer l’APK sur votre appareil Android**  
   - Copier le fichier `app-debug.apk` sur votre smartphone (via câble USB, Bluetooth,...).  

3. **Autoriser les sources inconnues**  
   - Sur votre appareil Android, aller dans **Paramètres > Sécurité**.  
   - Activer l’option **Installer des applications depuis des sources inconnues**.  

4. **Installer l’APK**  
   - Ouvrir le fichier `app-debug.apk` sur votre smartphone.  
   - Suivre les instructions pour installer l’application.  

5. **Lancer l’application**  
   - Une fois installée, l’application sera disponible dans le menu des applications sous le nom **Lab1**.
   - <img width="347" height="800" alt="image" src="https://github.com/user-attachments/assets/ca2792f0-e311-45f9-a1c8-e1664700cf78" />
   - <img width="347" height="800" alt="image" src="https://github.com/user-attachments/assets/822717be-4795-4821-b390-a11ae766bd57" />
---

## ⚙️ Fonctionnalités
- **EditText** : saisie de la surface et du nombre de pièces.
- **CheckBox** : option pour indiquer la présence d’une piscine.
- **Button** : déclenche le calcul de l’impôt.
- **TextView** : affiche le résultat du calcul.

---

## 🖥️ Exemple d’exécution
- Surface : `100 m²`  
- Nombre de pièces : `3`  
- Piscine : cochée ✅  

Résultat affiché :  
- <img width="242" height="434" alt="image" src="https://github.com/user-attachments/assets/d0233a9c-4484-4e0c-bad2-23611daaf0e5" />
---

## 💡 Concepts pratiqués
- Récupération des valeurs saisies dans des `EditText`.
- Calcul dynamique et affichage dans un `TextView`.
- Gestion des événements avec `setOnClickListener`.

---

## 🧑‍💻 Auteur
👤 **Agouram Hassan**  
📱 Développement Android Java  
🎓 Instructor : **Mr. LACHGAR**  
📅 6 Mars 2026
