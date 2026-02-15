# ChatAction

Le module **ChatAction** fournit un système complet de messagerie pour communiquer avec les joueurs dans Minecraft.

## 📋 Table des matières

- [Messages basiques](#-messages-basiques)
- [Couleurs et formatage](#-couleurs-et-formatage)
- [Messages interactifs](#-messages-interactifs)
- [Messages préformatés](#-messages-préformatés)
- [Broadcast](#-broadcast)
- [Mise en page](#-mise-en-page)

---

## 📨 Messages basiques

### Envoyer des messages

```java
// Message simple
ChatAction.sendMessage(player, "Bonjour !");

// Message avec couleur
ChatAction.sendColoredMessage(player, "Attention !", EnumChatFormatting.RED);

// Message formaté avec codes couleur (&)
ChatAction.sendFormattedMessage(player, "&aSuccès ! &fVous avez gagné.");
```

### Codes couleur disponibles

- `&0` Noir, `&1` Bleu foncé, `&2` Vert foncé, `&3` Cyan foncé
- `&4` Rouge foncé, `&5` Violet, `&6` Or, `&7` Gris
- `&8` Gris foncé, `&9` Bleu, `&a` Vert, `&b` Cyan
- `&c` Rouge, `&d` Rose, `&e` Jaune, `&f` Blanc

### Codes de formatage

- `&l` **Gras**, `&m` ~~Barré~~, `&n` <u>Souligné</u>, `&o` *Italique*, `&r` Réinitialiser

---

## 🎨 Couleurs et formatage

### Fonctions de couleur prédéfinies

```java
String redText = ChatAction.red("Texte en rouge");
String greenText = ChatAction.green("Texte en vert");
String blueText = ChatAction.blue("Texte en bleu");
String yellowText = ChatAction.yellow("Texte en jaune");
String goldText = ChatAction.gold("Texte en or");

// Autres couleurs disponibles
ChatAction.aqua(), .gray(), .darkGray(), .white(), .black()
```

### Styles de texte

```java
String bold = ChatAction.bold("Texte en gras");
String italic = ChatAction.italic("Texte en italique");
String underline = ChatAction.underline("Texte souligné");
String strikethrough = ChatAction.strikethrough("Texte barré");
```

### Utilitaires

```java
// Convertir codes & en codes Minecraft
String translated = ChatAction.translateColorCodes("&aVert &cRouge");

// Retirer tous les codes couleur
String clean = ChatAction.stripColorCodes("§aTexte coloré");
```

### 💡 Exemple

```java
public void sendWelcome(EntityPlayer player) {
    String message = ChatAction.gold("★ ") + 
                    ChatAction.yellow("BIENVENUE !") + 
                    ChatAction.gold(" ★");
    ChatAction.sendMessage(player, message);
}
```

---

## 🖱️ Messages interactifs

### Messages cliquables

```java
// Exécute une commande au clic
ChatAction.sendClickableMessage(player, 
    "[Cliquez ici]", 
    "/tp 0 64 0"
);
```

### Messages avec hover

```java
// Affiche du texte au survol
ChatAction.sendHoverMessage(player,
    "Info",
    "Texte au survol"
);
```

### Messages cliquables avec hover

```java
IChatComponent component = ChatAction.createClickableHoverMessage(
    ChatAction.green("[Rejoindre]"),
    "/team join red",
    "Cliquez pour rejoindre l'équipe rouge"
);
player.addChatMessage(component);
```

### 💡 Exemple - Menu interactif

```java
public void showTeleportMenu(EntityPlayer player) {
    ChatAction.sendTitle(player, "TÉLÉPORTATION");
    
    IChatComponent spawn = ChatAction.createClickableHoverMessage(
        ChatAction.green("[Spawn]"),
        "/tp 0 64 0",
        "Aller au spawn"
    );
    
    IChatComponent arena = ChatAction.createClickableHoverMessage(
        ChatAction.red("[Arène]"),
        "/tp 100 64 100",
        "Aller à l'arène PvP"
    );
    
    player.addChatMessage(spawn);
    player.addChatMessage(arena);
}
```

---

## 📋 Messages préformatés

Types de messages avec préfixes automatiques :

```java
// [SUCCESS] Message (vert)
ChatAction.sendSuccess(player, "Opération réussie !");

// [ERROR] Message (rouge)
ChatAction.sendError(player, "Erreur détectée.");

// [WARNING] Message (jaune)
ChatAction.sendWarning(player, "Attention !");

// [INFO] Message (bleu)
ChatAction.sendInfo(player, "Information importante.");

// [DEBUG] Message (gris)
ChatAction.sendDebug(player, "Debug info");
```

---

## 📢 Broadcast

### Envoyer à tous les joueurs

```java
// Message simple à tous
ChatAction.broadcast("Événement dans 5 minutes !");

// Message formaté à tous
ChatAction.broadcastFormatted("&6[SERVEUR] &fMaintenance prévue");

// Broadcast typés
ChatAction.broadcastSuccess("Le boss a été vaincu !");
ChatAction.broadcastWarning("Redémarrage dans 2 minutes");
```

### Envoyer aux OPs uniquement

```java
ChatAction.sendMessageToOps("Message administrateur");
```

---

## 📐 Mise en page

### Lignes et séparations

```java
// Ligne de séparation
ChatAction.sendLine(player);

// Ligne colorée
ChatAction.sendColoredLine(player, EnumChatFormatting.GOLD);

// Message centré
ChatAction.sendCenteredMessage(player, "&6Titre centré");
```

### Titres et en-têtes

```java
// Titre avec encadrement
ChatAction.sendTitle(player, "ÉVÉNEMENT");

// En-tête simple
ChatAction.sendHeader(player, "Statistiques");

// Pied de page
ChatAction.sendFooter(player);
```

### Messages multiples

```java
// Envoyer plusieurs messages
ChatAction.sendMessages(player, 
    "Ligne 1",
    "Ligne 2",
    "Ligne 3"
);

// Messages formatés
ChatAction.sendFormattedMessages(player,
    "&aBienvenue !",
    "&fRègles du serveur :",
    "&7- Pas de grief",
    "&7- Respectez les autres"
);
```

### 💡 Exemple - Panneau d'information

```java
public void showServerInfo(EntityPlayer player) {
    ChatAction.sendTitle(player, "INFORMATIONS SERVEUR");
    ChatAction.sendMessage(player, ChatAction.yellow("Joueurs : ") + 
                          ChatAction.white("23/100"));
    ChatAction.sendMessage(player, ChatAction.yellow("Version : ") + 
                          ChatAction.white("1.7.10"));
    ChatAction.sendFooter(player);
}
```

---

## 🖥️ Console

Logger des messages dans la console du serveur :

```java
ChatAction.logInfo("Le serveur a démarré");
ChatAction.logWarning("Mémoire faible");
ChatAction.logError("Erreur de chargement");
ChatAction.logDebug("Variable X = 42");
```

---

## 📚 Exemples complets

### Système de quêtes interactif

```java
public void showQuests(EntityPlayer player) {
    ChatAction.sendTitle(player, "QUÊTES DISPONIBLES");
    
    IChatComponent quest1 = ChatAction.createClickableHoverMessage(
        ChatAction.yellow("► La forêt mystérieuse"),
        "/quest accept 1",
        "Difficulté: Facile\nRécompense: 500 XP"
    );
    
    IChatComponent quest2 = ChatAction.createClickableHoverMessage(
        ChatAction.yellow("► Le dragon endormi"),
        "/quest accept 2",
        "Difficulté: Difficile\nRécompense: 2000 XP"
    );
    
    player.addChatMessage(quest1);
    player.addChatMessage(quest2);
    ChatAction.sendInfo(player, "Cliquez sur une quête pour l'accepter");
}
```

### Système de vote

```java
public void startVote(String question, String[] options) {
    ChatAction.broadcastFormatted("&6&l════════════════════");
    ChatAction.broadcast(ChatAction.yellow("VOTE : ") + question);
    ChatAction.broadcastFormatted("&6&l════════════════════");
    
    for (int i = 0; i < options.length; i++) {
        IChatComponent option = ChatAction.createClickableHoverMessage(
            ChatAction.green("[" + (i+1) + "] ") + options[i],
            "/vote " + i,
            "Cliquez pour voter"
        );
        
        for (Object obj : MinecraftServer.getServer()
                .getConfigurationManager().playerEntityList) {
            ((EntityPlayer) obj).addChatMessage(option);
        }
    }
}
```

### Barre de progression

```java
public void showProgressBar(EntityPlayer player, String label, 
                           int current, int max) {
    int barLength = 20;
    int filled = (int)((double)current / max * barLength);
    
    String bar = ChatAction.green(repeat("█", filled)) + 
                ChatAction.gray(repeat("█", barLength - filled));
    
    String percentage = String.format("%.0f%%", 
                                     (double)current / max * 100);
    
    ChatAction.sendMessage(player, 
        ChatAction.yellow(label + ": ") + bar + 
        ChatAction.white(" " + current + "/" + max) + 
        ChatAction.gold(" (" + percentage + ")")
    );
}
```

---

## 📚 Voir aussi

- [PlayerAction](PlayerAction) - Manipulation des joueurs
- [Examples](Examples) - Plus d'exemples

[← Retour au Wiki](Home)