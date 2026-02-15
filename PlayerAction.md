# PlayerAction

Le module **PlayerAction** fournit une API complète pour manipuler tous les aspects d'un joueur dans Minecraft. Il offre plus de 80 méthodes couvrant la santé, l'inventaire, l'expérience, les déplacements, et bien plus.

## 📋 Table des matières

- [Inventaire](#-inventaire)
- [Santé](#-santé)
- [Nourriture](#-nourriture)
- [Armure](#-armure)
- [Expérience](#-expérience)
- [Effets de potion](#-effets-de-potion)
- [Mouvement](#-mouvement)
- [Position](#-position)
- [Mode de jeu](#-mode-de-jeu)
- [Feu et dégâts](#-feu-et-dégâts)
- [Divers](#-divers)

---

## 🎒 Inventaire

Gestion de l'inventaire du joueur : ajout, suppression, vérification d'items.

### Ajouter des items

```java
// Ajouter un item simple
PlayerAction.addItem(player, Items.diamond, 64);

// Ajouter plusieurs items
PlayerAction.addItem(player, Items.iron_ingot, 32);
PlayerAction.addItem(player, Items.bread, 16);
```

**Note :** Si l'inventaire est plein, l'item sera automatiquement jeté au sol.

### Retirer des items

```java
// Retirer 10 pommes
PlayerAction.removeItem(player, Items.apple, 10);
```

**Comportement :** Retire les items de toutes les stacks du joueur jusqu'à atteindre le nombre demandé.

### Vérifier la présence d'items

```java
// Vérifier si le joueur a au moins 5 diamants
if (PlayerAction.hasItem(player, Items.diamond, 5)) {
    ChatAction.sendMessage(player, "Vous avez assez de diamants !");
}

// Compter le nombre total d'un item
int ironCount = PlayerAction.countItem(player, Items.iron_ingot);
ChatAction.sendMessage(player, "Vous avez " + ironCount + " lingots de fer");
```

### Vider l'inventaire

```java
// Vider complètement l'inventaire
PlayerAction.clearInventory(player);
```

### 💡 Exemple pratique

```java
public boolean buyItem(EntityPlayer player, Item cost, int costAmount, Item reward, int rewardAmount) {
    // Vérifier si le joueur a les ressources
    if (!PlayerAction.hasItem(player, cost, costAmount)) {
        ChatAction.sendError(player, "Vous n'avez pas assez de ressources !");
        return false;
    }
    
    // Retirer le coût
    PlayerAction.removeItem(player, cost, costAmount);
    
    // Donner la récompense
    PlayerAction.addItem(player, reward, rewardAmount);
    
    ChatAction.sendSuccess(player, "Achat réussi !");
    return true;
}
```

---

## ❤️ Santé

Gestion de la santé du joueur.

### Obtenir et définir la santé

```java
// Obtenir la santé actuelle
float health = PlayerAction.getHealth(player);

// Définir la santé
PlayerAction.setHealth(player, 15.0F); // 7.5 cœurs

// Obtenir la santé maximale
float maxHealth = PlayerAction.getMaxHealth(player); // 20.0 par défaut
```

### Modifier la santé

```java
// Soigner le joueur
PlayerAction.addHealth(player, 5.0F); // Ajoute 2.5 cœurs

// Infliger des dégâts
PlayerAction.removeHealth(player, 4.0F); // Retire 2 cœurs
```

### Modifier la santé maximale

```java
// Augmenter la santé maximale (15 cœurs au lieu de 10)
PlayerAction.setMaxHealth(player, 30.0F);
```

### Soins complets

```java
// Restaurer la santé au maximum
PlayerAction.fullHeal(player);

// Vérifier si le joueur est en pleine santé
if (PlayerAction.isFullHealth(player)) {
    ChatAction.sendMessage(player, "Vous êtes en pleine forme !");
}
```

### 💡 Exemple pratique

```java
public void createHealthStation(EntityPlayer player, int x, int y, int z, double radius) {
    // Vérifier si le joueur est dans la zone
    if (MathAction.distance3D(player.posX, player.posY, player.posZ, x, y, z) <= radius) {
        // Soigner progressivement
        if (!PlayerAction.isFullHealth(player)) {
            PlayerAction.addHealth(player, 1.0F); // +0.5 cœur
            
            // Particules de soin
            ParticleAction.spawnParticle(player.worldObj, "heart", 
                player.posX, player.posY + 1, player.posZ, 5, 0.5, 0.5, 0.5);
        }
    }
}
```

---

## 🍖 Nourriture

Gestion de la faim et de la saturation du joueur.

### Niveau de nourriture

```java
// Obtenir le niveau de faim (0-20)
int foodLevel = PlayerAction.getFoodLevel(player);

// Définir le niveau de faim
PlayerAction.setFoodLevel(player, 20); // Barre pleine

// Ajouter de la nourriture
PlayerAction.addFood(player, 4, 3.0F); // +4 nourriture, +3.0 saturation
```

### Saturation

```java
// Obtenir la saturation
float saturation = PlayerAction.getSaturation(player);

// Définir la saturation
PlayerAction.setSaturation(player, 5.0F);
```

### Remplir complètement

```java
// Remplir nourriture et saturation au maximum
PlayerAction.fillFood(player);

// Vérifier si le joueur a besoin de nourriture
if (PlayerAction.needsFood(player)) {
    ChatAction.sendWarning(player, "Vous devriez manger quelque chose...");
}
```

### 💡 Exemple pratique

```java
public void giveFood(EntityPlayer player) {
    if (PlayerAction.needsFood(player)) {
        PlayerAction.fillFood(player);
        ChatAction.sendSuccess(player, "Vous vous sentez rassasié !");
    } else {
        ChatAction.sendMessage(player, "Vous n'avez pas faim.");
    }
}
```

---

## 🛡️ Armure

Gestion de l'armure du joueur.

### Obtenir les informations d'armure

```java
// Obtenir la valeur totale d'armure
int armor = PlayerAction.getArmor(player);

// Obtenir une pièce d'armure spécifique
// 0 = Bottes, 1 = Jambières, 2 = Plastron, 3 = Casque
ItemStack helmet = PlayerAction.getArmorInSlot(player, 3);
```

### Modifier l'armure

```java
// Définir une pièce d'armure
ItemStack diamondHelmet = new ItemStack(Items.diamond_helmet);
PlayerAction.setArmorInSlot(player, 3, diamondHelmet);

// Endommager l'armure
PlayerAction.damageArmor(player, 5.0F);

// Retirer toute l'armure
PlayerAction.clearArmor(player);
```

### 💡 Exemple pratique

```java
public void giveFullDiamondArmor(EntityPlayer player) {
    PlayerAction.setArmorInSlot(player, 0, new ItemStack(Items.diamond_boots));
    PlayerAction.setArmorInSlot(player, 1, new ItemStack(Items.diamond_leggings));
    PlayerAction.setArmorInSlot(player, 2, new ItemStack(Items.diamond_chestplate));
    PlayerAction.setArmorInSlot(player, 3, new ItemStack(Items.diamond_helmet));
    
    ChatAction.sendSuccess(player, "Armure en diamant équipée !");
}
```

---

## ⭐ Expérience

Gestion complète de l'expérience du joueur.

### Niveaux

```java
// Obtenir le niveau actuel
int level = PlayerAction.getExperienceLevel(player);

// Définir le niveau
PlayerAction.setExperienceLevel(player, 50);

// Ajouter des niveaux
PlayerAction.addExperienceLevel(player, 5);
```

### Expérience totale et barre d'XP

```java
// Obtenir l'XP total
int totalXP = PlayerAction.getExperienceTotal(player);

// Définir l'XP total
PlayerAction.setExperienceTotal(player, 1000);

// Obtenir/définir la progression de la barre (0.0 - 1.0)
float xpBar = PlayerAction.getExperience(player);
PlayerAction.setExperience(player, 0.5F); // Barre à moitié

// Ajouter de l'XP (calcul automatique du niveau)
PlayerAction.addExperience(player, 100);
```

### XP nécessaire pour le prochain niveau

```java
int xpNeeded = PlayerAction.getXpNeededForNextLevel(player);
ChatAction.sendMessage(player, "XP pour niveau suivant : " + xpNeeded);
```

### Réinitialiser l'expérience

```java
// Tout remettre à zéro
PlayerAction.clearExperience(player);
```

### 💡 Exemple pratique

```java
public void giveQuestReward(EntityPlayer player, int xpReward) {
    PlayerAction.addExperience(player, xpReward);
    
    int newLevel = PlayerAction.getExperienceLevel(player);
    ChatAction.sendSuccess(player, "Quête terminée ! +" + xpReward + " XP");
    ChatAction.sendInfo(player, "Niveau actuel : " + newLevel);
}
```

---

## 🧪 Effets de potion

Gestion des effets de potion sur le joueur.

### Ajouter des effets

```java
// Ajouter un effet de vitesse niveau 2 pour 10 secondes (200 ticks)
PlayerAction.addPotionEffect(player, Potion.moveSpeed, 200, 1);

// Ajouter plusieurs effets
PlayerAction.addPotionEffect(player, Potion.regeneration, 100, 0);
PlayerAction.addPotionEffect(player, Potion.resistance, 300, 1);
```

**Note :** L'amplificateur commence à 0 (niveau I = 0, niveau II = 1, etc.)

### Retirer des effets

```java
// Retirer un effet spécifique
PlayerAction.removePotionEffect(player, Potion.moveSpeed);

// Retirer tous les effets
PlayerAction.clearAllPotionEffects(player);
```

### Vérifier les effets

```java
// Vérifier si le joueur a un effet
if (PlayerAction.hasPotionEffect(player, Potion.moveSpeed)) {
    ChatAction.sendMessage(player, "Vous êtes rapide !");
}

// Obtenir les détails d'un effet
PotionEffect effect = PlayerAction.getPotionEffect(player, Potion.moveSpeed);
if (effect != null) {
    int duration = effect.getDuration();
    int amplifier = effect.getAmplifier();
}
```

### 💡 Exemple pratique

```java
public void createBuffZone(World world, int x, int y, int z, int radius) {
    for (Object obj : world.playerEntities) {
        EntityPlayer player = (EntityPlayer) obj;
        
        // Vérifier si dans la zone
        if (MathAction.pointInCircle(player.posX, player.posZ, x, z, radius)) {
            // Appliquer des buffs
            PlayerAction.addPotionEffect(player, Potion.moveSpeed, 100, 1);
            PlayerAction.addPotionEffect(player, Potion.jump, 100, 1);
            PlayerAction.addPotionEffect(player, Potion.regeneration, 100, 0);
        }
    }
}
```

---

## 🚀 Mouvement

Contrôle du mouvement et des vélocités du joueur.

### Vélocité

```java
// Appliquer une vélocité (s'ajoute à la vélocité actuelle)
PlayerAction.applyVelocity(player, 0, 1.0, 0); // Propulse vers le haut

// Définir la vélocité (remplace la vélocité actuelle)
PlayerAction.setVelocity(player, 0.5, 0, 0); // Déplace vers l'est

// Arrêter tout mouvement
PlayerAction.stopMotion(player);
```

### Sauts et propulsions

```java
// Faire sauter le joueur
PlayerAction.jump(player, 0.8F);

// Propulser vers l'avant (dans la direction du regard)
PlayerAction.launchForward(player, 2.0);

// Propulser vers le haut
PlayerAction.launchUpward(player, 1.5);
```

### Pousser un joueur

```java
// Repousser un joueur loin d'un autre
PlayerAction.pushAway(pusher, target, 1.0);
```

### 💡 Exemple pratique

```java
public void createJumpPad(EntityPlayer player, int x, int y, int z) {
    // Vérifier si le joueur est sur le jump pad
    if ((int)player.posX == x && (int)player.posY == y && (int)player.posZ == z) {
        // Propulser vers le haut et l'avant
        PlayerAction.launchForward(player, 1.5);
        PlayerAction.launchUpward(player, 2.0);
        
        // Effets visuels
        SoundAction.playSound(player.worldObj, x, y, z, "fireworks.launch", 1.0F, 1.0F);
        ParticleAction.spawnParticle(player.worldObj, "explode", x, y, z, 20, 0.5, 0.5, 0.5);
    }
}
```

---

## 📍 Position

Gestion de la position et du spawn du joueur.

### Obtenir la position

```java
double x = PlayerAction.getX(player);
double y = PlayerAction.getY(player);
double z = PlayerAction.getZ(player);
```

### Définir la position

```java
// Changer la position (sans téléportation)
PlayerAction.setPosition(player, x, y, z);
```

### Téléportation

```java
// Téléporter le joueur
PlayerAction.teleport(player, 100, 64, 200);

// Téléporter vers une autre dimension
PlayerAction.teleportToDimension(player, -1, 0, 64, 0); // Nether
PlayerAction.teleportToDimension(player, 1, 0, 64, 0);  // End
PlayerAction.teleportToDimension(player, 0, 0, 64, 0);  // Overworld
```

### Point de spawn

```java
// Obtenir le point de spawn du joueur
ChunkCoordinates spawn = PlayerAction.getSpawnPoint(player);

// Définir le point de spawn
PlayerAction.setSpawnPoint(player, 0, 64, 0);
```

### 💡 Exemple pratique

```java
public void createTeleportCommand(EntityPlayer player, String destination) {
    switch(destination.toLowerCase()) {
        case "spawn":
            PlayerAction.teleport(player, 0, 64, 0);
            ChatAction.sendSuccess(player, "Téléportation au spawn !");
            break;
        case "nether":
            PlayerAction.teleportToDimension(player, -1, 0, 64, 0);
            ChatAction.sendSuccess(player, "Bienvenue dans le Nether !");
            break;
        default:
            ChatAction.sendError(player, "Destination inconnue !");
    }
}
```

---

## 🎮 Mode de jeu

Gestion des modes de jeu et capacités du joueur.

### Changer de mode

```java
// Passer en créatif
PlayerAction.setCreativeMode(player);

// Passer en survie
PlayerAction.setSurvivalMode(player);

// Vérifier le mode actuel
if (PlayerAction.isCreative(player)) {
    ChatAction.sendMessage(player, "Vous êtes en mode créatif");
}
```

### Capacités de vol

```java
// Activer le vol
PlayerAction.setFlying(player, true);

// Autoriser le vol (double saut)
PlayerAction.setAllowFlying(player, true);

// Vérifier si le joueur vole
if (PlayerAction.isFlying(player)) {
    ChatAction.sendMessage(player, "Vous volez !");
}
```

### Invulnérabilité

```java
// Rendre invulnérable
PlayerAction.setInvulnerable(player, true);

// Retirer l'invulnérabilité
PlayerAction.setInvulnerable(player, false);
```

### 💡 Exemple pratique

```java
public void toggleFlyMode(EntityPlayer player) {
    if (PlayerAction.isFlying(player)) {
        PlayerAction.setFlying(player, false);
        PlayerAction.setAllowFlying(player, false);
        ChatAction.sendWarning(player, "Mode vol désactivé");
    } else {
        PlayerAction.setAllowFlying(player, true);
        PlayerAction.setFlying(player, true);
        ChatAction.sendSuccess(player, "Mode vol activé !");
    }
}
```

---

## 🔥 Feu et dégâts

Gestion du feu et des dégâts sur le joueur.

### Feu

```java
// Enflammer le joueur pendant 5 secondes
PlayerAction.setFire(player, 5);

// Éteindre le feu
PlayerAction.extinguish(player);

// Vérifier si le joueur brûle
if (PlayerAction.isBurning(player)) {
    ChatAction.sendWarning(player, "Vous êtes en feu !");
}
```

### Dégâts

```java
// Infliger des dégâts génériques
PlayerAction.damage(player, DamageSource.generic, 5.0F);

// Dégâts de feu
PlayerAction.damage(player, DamageSource.onFire, 3.0F);

// Tuer instantanément
PlayerAction.kill(player);
```

### 💡 Exemple pratique

```java
public void createLavaZone(World world, int x, int y, int z, int radius) {
    for (Object obj : world.playerEntities) {
        EntityPlayer player = (EntityPlayer) obj;
        
        if (MathAction.pointInCircle(player.posX, player.posZ, x, z, radius)) {
            // Enflammer et infliger des dégâts
            if (!PlayerAction.isBurning(player)) {
                PlayerAction.setFire(player, 10);
                ChatAction.sendError(player, "Zone de lave ! Sortez vite !");
            }
            PlayerAction.damage(player, DamageSource.lava, 1.0F);
        }
    }
}
```

---

## 🔧 Divers

Autres utilitaires pour les joueurs.

### Monde et dimension

```java
// Obtenir le monde du joueur
World world = PlayerAction.getWorld(player);

// Obtenir la dimension actuelle
int dimension = PlayerAction.getDimension(player);
```

### États du joueur

```java
// Accroupi
boolean sneaking = PlayerAction.isSneaking(player);
PlayerAction.setSneaking(player, true);

// Sprint
boolean sprinting = PlayerAction.isSprinting(player);
PlayerAction.setSprinting(player, true);
```

### Vitesses

```java
// Vitesse de marche
float walkSpeed = PlayerAction.getWalkSpeed(player);
PlayerAction.setWalkSpeed(player, 0.2F); // Plus rapide

// Vitesse de vol
float flySpeed = PlayerAction.getFlySpeed(player);
PlayerAction.setFlySpeed(player, 0.1F);
```

### Respawn

```java
// Réanimer le joueur (santé max, effets retirés, feu éteint)
PlayerAction.respawn(player);
```

### 💡 Exemple pratique

```java
public void createSpeedBoost(EntityPlayer player, float multiplier, int duration) {
    // Sauvegarder la vitesse normale
    float normalSpeed = PlayerAction.getWalkSpeed(player);
    
    // Appliquer le boost
    PlayerAction.setWalkSpeed(player, normalSpeed * multiplier);
    PlayerAction.addPotionEffect(player, Potion.moveSpeed, duration, 1);
    
    ChatAction.sendSuccess(player, "Boost de vitesse activé !");
}
```

---

## 📚 Voir aussi

- [ChatAction](ChatAction) - Pour communiquer avec le joueur
- [MathAction](MathAction) - Pour les calculs de position et distance
- [ItemAction](ItemAction) - Pour manipuler des items
- [Examples](Examples) - Plus d'exemples complets

---

[← Retour au Wiki](Home)