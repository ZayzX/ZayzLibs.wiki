# Bienvenue sur le Wiki de ZayzLibs 👋

Bienvenue dans la documentation complète de **ZayzLibs**, la bibliothèque d'utilitaires pour le développement de mods Minecraft Forge 1.7.10.

## 🎯 Navigation rapide

### 📚 Documentation des modules

| Module | Description | Lien |
|--------|-------------|------|
| 🎮 **PlayerAction** | Gestion complète des joueurs | [Documentation](PlayerAction) |
| 💬 **ChatAction** | Système de messagerie avancé | [Documentation](ChatAction) |
| 🔢 **MathAction** | Fonctions mathématiques | [Documentation](MathAction) |
| 👾 **EntityAction** | Manipulation des entités | [Documentation](EntityAction) |
| 🧱 **BlockAction** | Actions sur les blocs | [Documentation](BlockAction) |
| 💎 **ItemAction** | Gestion des items | [Documentation](ItemAction) |
| 🌍 **WorldAction** | Interactions avec le monde | [Documentation](WorldAction) |
| 🎒 **InventoryAction** | Gestion des inventaires | [Documentation](InventoryAction) |
| 💾 **NBTAction** | Manipulation des données NBT | [Documentation](NBTAction) |
| ✨ **ParticleAction** | Création de particules | [Documentation](ParticleAction) |
| 📦 **PacketAction** | Gestion des paquets réseau | [Documentation](PacketAction) |
| 🖥️ **GuiAction** | Utilitaires pour les GUI | [Documentation](GuiAction) |
| 🔊 **SoundAction** | Gestion des sons | [Documentation](SoundAction) |

### 📖 Guides

- [**Guide de démarrage**](Getting-Started) - Installation et premières utilisations
- [**Exemples pratiques**](Examples) - Code d'exemple pour cas d'usage courants
- [**Bonnes pratiques**](Best-Practices) - Recommandations pour utiliser ZayzLibs efficacement
- [**FAQ**](FAQ) - Questions fréquemment posées

### 🔧 Tutoriels

- [Créer un système de téléportation](Tutorial-Teleportation-System)
- [Système de kit pour joueurs](Tutorial-Player-Kit-System)
- [Zones avec effets automatiques](Tutorial-Effect-Zones)
- [Messages interactifs avancés](Tutorial-Interactive-Chat)
- [Calculer des trajectoires](Tutorial-Math-Trajectories)

## 🚀 Démarrage rapide

### Installation

```gradle
dependencies {
    compile files('libs/ZayzLibs-1.0.0.jar')
}
```

### Premier exemple

```java
import fr.zayzx.zayzlibs.utils.*;

public class MyMod {
    public void welcomePlayer(EntityPlayer player) {
        // Restaurer le joueur
        PlayerAction.fullHeal(player);
        PlayerAction.fillFood(player);
        
        // Message de bienvenue
        ChatAction.sendTitle(player, "BIENVENUE");
        ChatAction.sendSuccess(player, "Vous êtes prêt à jouer !");
    }
}
```

## 📊 Vue d'ensemble des modules

### 🎮 Gestion du joueur
Le module **PlayerAction** offre plus de 80 méthodes pour gérer tous les aspects d'un joueur : santé, faim, XP, inventaire, téléportation, effets de potion, modes de jeu, et bien plus.

### 💬 Communication
**ChatAction** propose un système complet de messagerie avec support des couleurs, du formatage, et des composants interactifs (messages cliquables et hover).

### 🔢 Mathématiques
**MathAction** fournit des outils mathématiques avancés : calculs vectoriels, interpolation, collisions, rotation, courbes de Bézier, et générateurs aléatoires sophistiqués.

### 🌍 Manipulation du monde
Les modules **WorldAction**, **BlockAction** et **EntityAction** permettent de manipuler l'environnement du jeu de manière simple et efficace.

### 🎒 Items et données
**ItemAction**, **InventoryAction** et **NBTAction** facilitent la gestion des objets et des données persistantes.

### 🎨 Effets visuels et sonores
**ParticleAction** et **SoundAction** permettent d'ajouter facilement des effets visuels et sonores à votre mod.

## 💡 Pourquoi utiliser ZayzLibs ?

### ✅ Avantages

- **Simple et intuitif** : API claire avec des noms de méthodes explicites
- **Complet** : Couvre tous les aspects du modding Minecraft
- **Sécurisé** : Gestion des null et des cas limites
- **Performant** : Code optimisé pour minimiser l'impact sur les performances
- **Bien documenté** : Chaque module dispose de sa propre documentation détaillée
- **Testé** : Utilisé dans plusieurs projets de mods

### 🎯 Cas d'usage

ZayzLibs est particulièrement utile pour :
- Développer des mods rapidement sans réinventer la roue
- Créer des systèmes de téléportation avancés
- Implémenter des zones avec effets (PvP, boost, etc.)
- Générer des messages interactifs pour les joueurs
- Manipuler des entités et le monde
- Créer des effets visuels et particules
- Gérer des inventaires et des kits

## 🔗 Liens utiles

- [Repository GitHub](https://github.com/ZayzX/ZayzLibs)
- [Signaler un bug](https://github.com/ZayzX/ZayzLibs/issues)
- [Proposer une fonctionnalité](https://github.com/ZayzX/ZayzLibs/issues/new)
- [Contribuer au projet](https://github.com/ZayzX/ZayzLibs/pulls)

## 📝 Contribution

Vous souhaitez contribuer à ZayzLibs ? C'est génial ! Consultez notre [guide de contribution](Contributing) pour savoir comment participer au développement de la bibliothèque.

## 📜 Licence

ZayzLibs est distribué sous licence Minecraft Forge. Consultez les fichiers de licence pour plus d'informations.

---

<div align="center">

**Besoin d'aide ?** Consultez la [FAQ](FAQ) ou ouvrez une [issue sur GitHub](https://github.com/ZayzX/ZayzLibs/issues)

Développé avec ❤️ par [ZayzX](https://github.com/ZayzX)

</div>