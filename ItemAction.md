# ItemAction

Le module **ItemAction** fournit des outils complets pour manipuler les items dans Minecraft : création, enchantements, noms personnalisés, lore, durabilité, NBT, et plus encore.

## 📋 Table des matières

- [Création d'items](#-création-ditems)
- [Enchantements](#-enchantements)
- [Noms et lore](#-noms-et-lore)
- [Durabilité](#-durabilité)
- [NBT (données personnalisées)](#-nbt-données-personnalisées)
- [Comparaison](#-comparaison)
- [Manipulation](#-manipulation)
- [Utilitaires](#-utilitaires)

---

## 🔨 Création d'items

### Créer des ItemStack

```java
// Item simple
ItemStack sword = ItemAction.createItem(Items.diamond_sword, 1);

// Item avec metadata
ItemStack redWool = ItemAction.createItem(Items.wool, 16, 14); // Laine rouge

// Cloner un item
ItemStack copy = ItemAction.cloneItem(originalStack);
```

### 💡 Exemple - Kit de démarrage

```java
public void giveStarterKit(EntityPlayer player) {
    PlayerAction.addItem(player, 
        ItemAction.createItem(Items.iron_sword, 1));
    PlayerAction.addItem(player, 
        ItemAction.createItem(Items.cooked_beef, 32));
    PlayerAction.addItem(player, 
        ItemAction.createItem(Items.torch, 64));
}
```

---

## ✨ Enchantements

### Ajouter et retirer

```java
// Ajouter un enchantement
ItemAction.addEnchantment(sword, Enchantment.sharpness, 5);

// Retirer un enchantement
ItemAction.removeEnchantment(sword, Enchantment.sharpness);

// Retirer tous les enchantements
ItemAction.removeAllEnchantments(sword);
```

### Vérifier les enchantements

```java
// Niveau d'enchantement
int level = ItemAction.getEnchantmentLevel(sword, Enchantment.sharpness);

// Vérifier si enchanté
boolean hasSharpness = ItemAction.hasEnchantment(sword, Enchantment.sharpness);

// Obtenir tous les enchantements
Map<Integer, Integer> enchants = ItemAction.getAllEnchantments(sword);
```

### Enchantements aléatoires

```java
// Ajouter 3 enchantements aléatoires
Random rand = new Random();
ItemAction.addRandomEnchantments(sword, 3, rand);
```

### Livre enchanté

```java
// Créer un livre enchanté
ItemStack book = ItemAction.createEnchantedBook(Enchantment.protection, 4);
```

### 💡 Exemple - Système de craft d'armes légendaires

```java
public ItemStack createLegendarySword(String playerName) {
    ItemStack sword = ItemAction.createItem(Items.diamond_sword, 1);
    
    // Enchantements puissants
    ItemAction.addEnchantment(sword, Enchantment.sharpness, 10);
    ItemAction.addEnchantment(sword, Enchantment.fireAspect, 3);
    ItemAction.addEnchantment(sword, Enchantment.looting, 5);
    
    // Nom et lore
    ItemAction.setDisplayName(sword, "§6§lÉpée Légendaire");
    List<String> lore = new ArrayList<>();
    lore.add("§7Forgée dans les flammes éternelles");
    lore.add("§7Propriétaire: §e" + playerName);
    lore.add("");
    lore.add("§c+50% de dégâts");
    lore.add("§6Incassable");
    ItemAction.setLore(sword, lore);
    
    // Incassable
    ItemAction.setUnbreakable(sword, true);
    
    return sword;
}
```

---

## 📝 Noms et lore

### Nom personnalisé

```java
// Définir un nom (avec codes couleur)
ItemAction.setDisplayName(sword, "§4§lÉpée du Dragon");

// Obtenir le nom
String name = ItemAction.getDisplayName(sword);

// Vérifier si a un nom personnalisé
boolean hasName = ItemAction.hasDisplayName(sword);

// Retirer le nom
ItemAction.removeDisplayName(sword);
```

### Lore (description)

```java
// Définir la lore (liste de lignes)
List<String> lore = new ArrayList<>();
lore.add("§7Une épée légendaire");
lore.add("§7forgée par les dieux");
lore.add("");
lore.add("§c+10 Dégâts");
ItemAction.setLore(sword, lore);

// Ajouter une ligne de lore
ItemAction.addLoreLine(sword, "§aTrès rare");

// Obtenir la lore
List<String> currentLore = ItemAction.getLore(sword);

// Retirer toute la lore
ItemAction.removeLore(sword);
```

### 💡 Exemple - Système de rareté

```java
public enum Rarity {
    COMMON("§f", "Commun"),
    UNCOMMON("§a", "Peu commun"),
    RARE("§9", "Rare"),
    EPIC("§5", "Épique"),
    LEGENDARY("§6", "Légendaire");
    
    String color, name;
    Rarity(String color, String name) {
        this.color = color;
        this.name = name;
    }
}

public void applyRarity(ItemStack item, Rarity rarity) {
    String currentName = ItemAction.getDisplayName(item);
    ItemAction.setDisplayName(item, rarity.color + currentName);
    
    List<String> lore = ItemAction.getLore(item);
    lore.add(0, ""); // Ligne vide
    lore.add(0, rarity.color + "§l" + rarity.name.toUpperCase());
    ItemAction.setLore(item, lore);
}
```

---

## 🔧 Durabilité

### Obtenir et modifier

```java
// Dégâts actuels (0 = neuf)
int damage = ItemAction.getDamage(sword);

// Durabilité maximale
int maxDamage = ItemAction.getMaxDamage(sword);

// Définir les dégâts
ItemAction.setDamage(sword, 50);

// Vérifier si endommagé
boolean damaged = ItemAction.isDamaged(sword);

// Vérifier si l'item peut être endommagé
boolean damageable = ItemAction.isDamageable(sword);
```

### Réparer et endommager

```java
// Réparer de X points
ItemAction.repair(sword, 100);

// Réparer complètement
ItemAction.fullRepair(sword);

// Endommager de X points
ItemAction.damage(sword, 50);

// Pourcentage de durabilité restante (0.0 - 1.0)
float percent = ItemAction.getDurabilityPercent(sword);
```

### 💡 Exemple - Station de réparation

```java
public void repairStation(EntityPlayer player) {
    ItemStack heldItem = player.getHeldItem();
    
    if (heldItem == null) {
        ChatAction.sendError(player, "Tenez un item à réparer");
        return;
    }
    
    if (!ItemAction.isDamageable(heldItem)) {
        ChatAction.sendError(player, "Cet item ne peut pas être réparé");
        return;
    }
    
    if (!ItemAction.isDamaged(heldItem)) {
        ChatAction.sendInfo(player, "Cet item n'est pas endommagé");
        return;
    }
    
    // Coût de réparation
    int repairCost = 5;
    if (!PlayerAction.hasItem(player, Items.iron_ingot, repairCost)) {
        ChatAction.sendError(player, 
            "Vous avez besoin de " + repairCost + " lingots de fer");
        return;
    }
    
    // Réparer
    PlayerAction.removeItem(player, Items.iron_ingot, repairCost);
    ItemAction.fullRepair(heldItem);
    
    ChatAction.sendSuccess(player, "Item réparé !");
    SoundAction.playSound(player, "random.anvil_use", 1.0F, 1.0F);
}
```

---

## 💾 NBT (données personnalisées)

### Données NBT basiques

```java
// Obtenir le NBT
NBTTagCompound nbt = ItemAction.getNBT(sword);

// Définir le NBT
ItemAction.setNBT(sword, nbt);

// Vérifier si a du NBT
boolean hasNBT = ItemAction.hasNBT(sword);
```

### Données simples

```java
// String
ItemAction.setNBTString(sword, "owner", "Player123");
String owner = ItemAction.getNBTString(sword, "owner");

// Integer
ItemAction.setNBTInt(sword, "kills", 42);
int kills = ItemAction.getNBTInt(sword, "kills");

// Boolean
ItemAction.setNBTBoolean(sword, "cursed", true);
boolean cursed = ItemAction.getNBTBoolean(sword, "cursed");

// Vérifier si une clé existe
boolean hasKey = ItemAction.hasNBTKey(sword, "owner");

// Retirer une clé
ItemAction.removeNBTKey(sword, "owner");
```

### 💡 Exemple - Système de kills tracker

```java
public void onEntityKill(EntityPlayer player, EntityLivingBase killed) {
    ItemStack weapon = player.getHeldItem();
    
    if (weapon == null) return;
    
    // Incrémenter le compteur de kills
    int kills = ItemAction.getNBTInt(weapon, "kills");
    kills++;
    ItemAction.setNBTInt(weapon, "kills", kills);
    
    // Mettre à jour la lore
    List<String> lore = ItemAction.getLore(weapon);
    
    // Retirer l'ancienne ligne de kills
    lore.removeIf(line -> line.contains("Éliminations"));
    
    // Ajouter la nouvelle
    lore.add("§7Éliminations: §c" + kills);
    ItemAction.setLore(weapon, lore);
    
    ChatAction.sendMessage(player, 
        ChatAction.gold("Kills: ") + ChatAction.red(String.valueOf(kills)));
    
    // Bonus tous les 10 kills
    if (kills % 10 == 0) {
        int sharpness = ItemAction.getEnchantmentLevel(weapon, 
                                                       Enchantment.sharpness);
        ItemAction.addEnchantment(weapon, Enchantment.sharpness, 
                                 sharpness + 1);
        ChatAction.sendSuccess(player, "Votre arme devient plus puissante !");
    }
}
```

---

## ⚖️ Comparaison

### Comparer des items

```java
// Comparer type et metadata
boolean equal = ItemAction.areItemsEqual(stack1, stack2);

// Comparer avec NBT
boolean equalWithNBT = ItemAction.areItemsEqualWithNBT(stack1, stack2);

// Vérifier si peuvent être stackés ensemble
boolean canStack = ItemAction.canStack(stack1, stack2);
```

### 💡 Exemple - Système d'échange

```java
public boolean tradeItems(EntityPlayer player1, ItemStack offer, 
                         EntityPlayer player2, ItemStack request) {
    // Vérifier que player1 a l'item offert
    if (!PlayerAction.hasItem(player1, offer.getItem(), offer.stackSize)) {
        return false;
    }
    
    // Vérifier que player2 a l'item demandé
    if (!PlayerAction.hasItem(player2, request.getItem(), request.stackSize)) {
        return false;
    }
    
    // Effectuer l'échange
    PlayerAction.removeItem(player1, offer.getItem(), offer.stackSize);
    PlayerAction.addItem(player1, request);
    
    PlayerAction.removeItem(player2, request.getItem(), request.stackSize);
    PlayerAction.addItem(player2, offer);
    
    ChatAction.sendSuccess(player1, "Échange réussi !");
    ChatAction.sendSuccess(player2, "Échange réussi !");
    
    return true;
}
```

---

## 🔄 Manipulation

### Informations de base

```java
// Obtenir l'item
Item item = ItemAction.getItem(stack);

// Quantité
int count = ItemAction.getCount(stack);
ItemAction.setCount(stack, 32);

// Taille max de la stack
int maxSize = ItemAction.getMaxStackSize(stack);

// Vérifier si la stack est pleine
boolean full = ItemAction.isStackFull(stack);

// Vérifier si vide
boolean empty = ItemAction.isEmpty(stack);
```

### Diviser et fusionner

```java
// Diviser une stack
ItemStack half = ItemAction.splitStack(originalStack, 32);

// Fusionner deux stacks
ItemAction.mergeStacks(destination, source);

// Incrémenter/décrémenter
ItemAction.increment(stack, 10);
ItemAction.decrement(stack, 5);
```

### 💡 Exemple - Système de stockage automatique

```java
public void autoSortInventory(EntityPlayer player) {
    // Grouper les items similaires
    for (int i = 0; i < player.inventory.getSizeInventory(); i++) {
        ItemStack stack1 = player.inventory.getStackInSlot(i);
        if (ItemAction.isEmpty(stack1) || ItemAction.isStackFull(stack1)) 
            continue;
        
        // Chercher d'autres stacks du même type
        for (int j = i + 1; j < player.inventory.getSizeInventory(); j++) {
            ItemStack stack2 = player.inventory.getStackInSlot(j);
            
            if (ItemAction.canStack(stack1, stack2)) {
                ItemAction.mergeStacks(stack1, stack2);
                
                // Si stack2 est vide, le retirer
                if (ItemAction.isEmpty(stack2)) {
                    player.inventory.setInventorySlotContents(j, null);
                }
                
                if (ItemAction.isStackFull(stack1)) break;
            }
        }
    }
    
    ChatAction.sendSuccess(player, "Inventaire trié !");
}
```

---

## 🛠️ Utilitaires

### Incassable

```java
// Rendre incassable
ItemAction.setUnbreakable(sword, true);

// Vérifier
boolean unbreakable = ItemAction.isUnbreakable(sword);
```

### Masquer des informations

```java
// Masquer les enchantements
ItemAction.setHideFlags(sword, ItemAction.HIDE_ENCHANTMENTS);

// Masquer plusieurs éléments
int flags = ItemAction.HIDE_ENCHANTMENTS | ItemAction.HIDE_UNBREAKABLE;
ItemAction.setHideFlags(sword, flags);

// Obtenir les flags
int currentFlags = ItemAction.getHideFlags(sword);
```

**Flags disponibles :**
- `HIDE_ENCHANTMENTS` - Masquer les enchantements
- `HIDE_ATTRIBUTES` - Masquer les attributs
- `HIDE_UNBREAKABLE` - Masquer "Incassable"
- `HIDE_DESTROYS` - Masquer "Peut détruire"
- `HIDE_PLACED_ON` - Masquer "Peut être placé sur"
- `HIDE_POTION_EFFECTS` - Masquer les effets de potion

---

## 📚 Exemples complets

### Système de craft personnalisé

```java
public class CustomCrafting {
    
    public ItemStack craftMagicSword(EntityPlayer player) {
        // Vérifier les ingrédients
        if (!PlayerAction.hasItem(player, Items.diamond_sword, 1) ||
            !PlayerAction.hasItem(player, Items.nether_star, 1) ||
            !PlayerAction.hasItem(player, Items.blaze_rod, 5)) {
            ChatAction.sendError(player, "Ingrédients manquants !");
            return null;
        }
        
        // Retirer les ingrédients
        PlayerAction.removeItem(player, Items.diamond_sword, 1);
        PlayerAction.removeItem(player, Items.nether_star, 1);
        PlayerAction.removeItem(player, Items.blaze_rod, 5);
        
        // Créer l'épée magique
        ItemStack magicSword = ItemAction.createItem(Items.diamond_sword, 1);
        
        ItemAction.setDisplayName(magicSword, "§5§lÉpée Magique");
        
        ItemAction.addEnchantment(magicSword, Enchantment.sharpness, 7);
        ItemAction.addEnchantment(magicSword, Enchantment.fireAspect, 3);
        
        List<String> lore = new ArrayList<>();
        lore.add("§7Forgée avec une étoile du Nether");
        lore.add("§7et imprégnée de magie pure");
        lore.add("");
        lore.add("§d+Pouvoirs magiques");
        ItemAction.setLore(magicSword, lore);
        
        ItemAction.setUnbreakable(magicSword, true);
        ItemAction.setNBTBoolean(magicSword, "magical", true);
        
        ChatAction.sendSuccess(player, "Épée Magique créée !");
        return magicSword;
    }
}
```

### Système de quêtes avec items

```java
public class QuestSystem {
    
    public ItemStack createQuestItem(String questId, String questName) {
        ItemStack questPaper = ItemAction.createItem(Items.paper, 1);
        
        ItemAction.setDisplayName(questPaper, 
            "§e§lParchemin de Quête");
        
        List<String> lore = new ArrayList<>();
        lore.add("§7" + questName);
        lore.add("");
        lore.add("§7Clic droit pour voir les détails");
        ItemAction.setLore(questPaper, lore);
        
        ItemAction.setNBTString(questPaper, "quest_id", questId);
        ItemAction.setNBTInt(questPaper, "progress", 0);
        
        return questPaper;
    }
    
    public void updateQuestProgress(ItemStack questItem, int progress) {
        ItemAction.setNBTInt(questItem, "progress", progress);
        
        List<String> lore = ItemAction.getLore(questItem);
        lore.removeIf(line -> line.contains("Progression"));
        lore.add("§7Progression: §a" + progress + "%");
        ItemAction.setLore(questItem, lore);
    }
    
    public boolean isQuestComplete(ItemStack questItem) {
        return ItemAction.getNBTInt(questItem, "progress") >= 100;
    }
}
```

---

## 📚 Voir aussi

- [PlayerAction](PlayerAction) - Pour donner des items aux joueurs
- [InventoryAction](InventoryAction) - Gestion des inventaires
- [NBTAction](NBTAction) - Manipulation avancée du NBT

[← Retour au Wiki](Home)