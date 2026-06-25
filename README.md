# 📱 Guide Complet Flutter - Partie 1 : Installation et Configuration

## 🎯 Objectif
Ce guide vous accompagne dans l'installation complète de l'environnement de développement Flutter pour créer votre première application mobile cross-platform.

## 📋 Prérequis Système

### Windows
- Windows 10 ou plus récent (64-bit)
- Espace disque : minimum 2.8 GB
- RAM : minimum 4 GB (8 GB recommandé)

### macOS  
- macOS 10.14 ou plus récent
- Espace disque : minimum 2.8 GB
- Xcode (pour iOS - optionnel)

### Linux
- Distribution 64-bit
- Outils de base : `curl`, `git`, `unzip`

## 🛠️ Étape 1 : Installation de Flutter SDK

### Pour Windows

1. **Téléchargement**
   - Allez sur [flutter.dev](https://docs.flutter.dev/get-started/install/windows)
   - Téléchargez le fichier ZIP de Flutter SDK
   - Extrayez dans `C:\flutter` (évitez les espaces dans le chemin)

2. **Configuration des Variables d'Environnement**
   ```bash
   # Ouvrez les Paramètres Système > Variables d'environnement
   # Ajoutez au PATH : C:\flutter\bin
   ```

3. **Vérification**
   ```bash
   # Ouvrez un nouveau terminal (CMD ou PowerShell)
   flutter --version
   ```

### Pour macOS

1. **Installation avec Homebrew (Recommandé)**
   ```bash
   # Installer Homebrew si pas déjà fait
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   
   # Installer Flutter
   brew install flutter
   ```

2. **Ou Installation Manuelle**
   ```bash
   # Télécharger et extraire
   cd ~/development
   wget https://storage.googleapis.com/flutter_infra_release/releases/stable/macos/flutter_macos_arm64_3.x.x-stable.zip
   unzip flutter_macos_arm64_3.x.x-stable.zip
   
   # Ajouter au PATH dans ~/.zshrc ou ~/.bash_profile
   export PATH="$PATH:`pwd`/flutter/bin"
   ```

### Pour Linux

```bash
# Créer le dossier de développement
mkdir ~/development
cd ~/development

# Télécharger Flutter
wget https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.x.x-stable.tar.xz

# Extraire
tar xf flutter_linux_3.x.x-stable.tar.xz

# Ajouter au PATH
echo 'export PATH="$PATH:`pwd`/flutter/bin"' >> ~/.bashrc
source ~/.bashrc
```

## 🔧 Étape 2 : Installation d'Android Studio

### Pourquoi Android Studio ?
- SDK Android intégré
- Émulateur Android
- Outils de débogage
- Support Flutter officiel

### Installation

1. **Téléchargement**
   - Allez sur [developer.android.com/studio](https://developer.android.com/studio)
   - Téléchargez Android Studio
   - Installez avec les paramètres par défaut

2. **Configuration Initiale**
   ```
   - Lancez Android Studio
   - Suivez l'assistant de configuration
   - Acceptez les licences Android SDK
   - Laissez installer Android SDK et Build-Tools
   ```

3. **Installation des Plugins Flutter**
   ```
   Android Studio > File > Settings > Plugins
   - Recherchez "Flutter"
   - Installez le plugin Flutter (installera aussi Dart)
   - Redémarrez Android Studio
   ```

## 📱 Étape 3 : Configuration de l'Émulateur

### Création d'un AVD (Android Virtual Device)

1. **Dans Android Studio**
   ```
   Tools > AVD Manager > Create Virtual Device
   ```

2. **Choix du Device**
   ```
   - Sélectionnez "Pixel 6" ou "Pixel 7"
   - Cliquez "Next"
   ```

3. **Image Système**
   ```
   - Choisissez "Tiramisu" (API 33) ou "UpsideDownCake" (API 34)
   - Téléchargez si nécessaire
   - Cliquez "Next" puis "Finish"
   ```

4. **Démarrage**
   ```
   - Cliquez sur le bouton Play ▶️ dans AVD Manager
   - Attendez que l'émulateur démarre complètement
   ```

## 💻 Étape 4 : Installation de VS Code (Recommandé)

### Pourquoi VS Code ?
- Plus léger qu'Android Studio
- Excellente extension Flutter
- Débogage intégré
- Complétion de code avancée

### Installation

1. **Téléchargement**
   - Allez sur [code.visualstudio.com](https://code.visualstudio.com)
   - Téléchargez et installez

2. **Extensions Essentielles**
   ```
   - Flutter (par Dart Code)
   - Dart (installé automatiquement avec Flutter)
   - Android iOS Emulator (optionnel)
   - Error Lens (pour voir les erreurs en temps réel)
   ```

3. **Configuration**
   ```
   Ctrl+Shift+P > Flutter: New Project
   ```

## 📦 Étape 5 : Installation de Git

### Windows
```bash
# Téléchargez depuis git-scm.com
# Ou avec Chocolatey
choco install git

# Ou avec winget
winget install Git.Git
```

### macOS
```bash
# Avec Homebrew
brew install git

# Ou utilisez Xcode Command Line Tools
xcode-select --install
```

### Linux
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install git

# CentOS/RHEL
sudo yum install git
```

### Configuration Git
```bash
git config --global user.name "Votre Nom"
git config --global user.email "votre.email@example.com"
```

## ✅ Étape 6 : Vérification Complète de l'Installation

### Commande de Diagnostic
```bash
flutter doctor
```

### Résultat Attendu
```
Doctor summary (to see all details, run flutter doctor -v):
[✓] Flutter (Channel stable, 3.x.x, on Microsoft Windows 10/11)
[✓] Windows Version (Installed version of Windows is version 10 or higher)
[✓] Android toolchain - develop for Android devices (Android SDK version 34.0.0)
[✓] Chrome - develop for the web
[✓] Visual Studio Code (version 1.x.x)
[✓] Android Studio (version 2023.x)
[✓] Connected device (1 available)
[✓] Network resources
```

### Résolution des Problèmes Courants

#### ❌ Android toolchain issues
```bash
# Accepter les licences
flutter doctor --android-licenses

# Ou dans Android Studio:
# SDK Manager > SDK Tools > Android SDK Command-line Tools
```

#### ❌ No connected devices
```bash
# Démarrer l'émulateur
flutter emulators
flutter emulators --launch <emulator_name>

# Ou utiliser un appareil physique
# Activer les Options de développement + Débogage USB
```

#### ❌ VS Code not found
```bash
# Ajouter VS Code au PATH (Windows)
# Ou utiliser la commande depuis VS Code:
code --install-extension dart-code.flutter
```

## 🚀 Étape 7 : Premier Test

### Créer une Application Test
```bash
# Créer un nouveau projet
flutter create test_app
cd test_app

# Lancer l'application
flutter run
```

### Que Devez-Vous Voir ?
- L'émulateur démarre
- L'app se compile et s'installe
- Interface avec un compteur et un bouton +
- Hot reload fonctionne (sauvegardez un fichier pour tester)

## 📱 Étape 8 : Configuration pour Appareil Physique (Optionnel)

### Android
1. **Sur votre téléphone Android**
   ```
   Paramètres > À propos du téléphone
   Tapez 7 fois sur "Numéro de build"
   Retour > Options de développement
   Activez "Débogage USB"
   ```

2. **Connexion**
   ```bash
   # Connectez via USB
   # Autorisez le débogage sur le téléphone
   flutter devices
   ```

### iOS (macOS uniquement)
```bash
# Installer Xcode depuis App Store
# Connecter iPhone via USB
# Faire confiance à l'ordinateur sur l'iPhone
flutter devices
```

## 🎯 Étape 9 : Structure de Dossier Recommandée

```
MonEspaceDev/
├── flutter/                 # SDK Flutter (si installation manuelle)
├── projets_flutter/         # Vos projets
│   ├── mon_portfolio/
│   ├── test_app/
│   └── autres_projets/
├── ressources/              # Images, assets
└── documentation/           # Vos notes
```

## 📚 Ressources Utiles

### Documentation Officielle
- [Flutter.dev](https://flutter.dev) - Site officiel
- [Dart.dev](https://dart.dev) - Langage Dart
- [API Reference](https://api.flutter.dev) - Documentation API

### Communautés
- [Flutter Community](https://github.com/fluttercommunity) - GitHub
- [r/FlutterDev](https://reddit.com/r/FlutterDev) - Reddit
- [Flutter Discord](https://discord.gg/N7Yshp4) - Chat en temps réel

### Outils Supplémentaires
- [DartPad](https://dartpad.dev) - Tester Dart en ligne
- [Flutter Inspector](https://docs.flutter.dev/development/tools/flutter-inspector) - Debug visuel
- [FlutterFire](https://firebase.flutter.dev) - Intégration Firebase

## ✅ Checklist Finale

Avant de passer au guide suivant, vérifiez que :

- [ ] `flutter doctor` affiche tous les ✓ verts
- [ ] Vous pouvez créer un nouveau projet avec `flutter create`
- [ ] L'émulateur se lance correctement
- [ ] `flutter run` compile et lance l'app
- [ ] Hot reload fonctionne (Ctrl+S dans VS Code)
- [ ] Git est configuré avec vos informations
- [ ] VS Code a les extensions Flutter installées

## 🎉 Félicitations !

Votre environnement de développement Flutter est maintenant prêt ! 

👉 **Prochaine étape** : Consultez le **README 2 - Développement de l'Application** pour commencer à coder votre application portfolio.

---

💡 **Conseil** : Gardez ce guide sous la main car vous pourriez avoir besoin de reconfigurer votre environnement plus tard.

🆘 **Problème ?** : N'hésitez pas à consulter [flutter.dev/docs/get-started/troubleshooting](https://docs.flutter.dev/get-started/troubleshooting)