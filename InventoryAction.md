# InventoryAction

Le module **InventoryAction** fournit des outils complets pour manipuler les inventaires dans Minecraft : recherche d'items, manipulation, tri, transfert entre inventaires, et sauvegarde/chargement.

## 📋 Table des matières

- [Recherche d'items](#-recherche-ditems)
- [Slots vides](#-slots-vides)
- [Manipulation d'items](#-manipulation-ditems)
- [Stacking et optimisation](#-stacking-et-optimisation)
- [Tri d'inventaire](#-tri-dinventaire)
- [Transfert entre inventaires](#-transfert-entre-inventaires)
- [Inventaire du joueur](#-inventaire-du-joueur)
- [Sauvegarde et chargement](#-sauvegarde-et-chargement)

---

## 🔍 Recherche d'items

### Trouver des items

```java
// Trouver le premier slot contenant un item
int slot = InventoryAction.findItem(inventory, Items.diamond);

// Trouver un ItemStack spécifique
int slot = InventoryAction.findItemStack(inventory, targetStack);

// Trouver tous les slots contenant un item
List<Integer> slots = InventoryAction.findAllItems(inventory, Items.iron_ingot);

// Compter le nombre d'items
int count = InventoryAction.countItem(inventory, Items.gold_ingot);

// Vérifier la présence d'un item
boolean hasEnough = InventoryAction.hasItem(inventory, Items.diamond, 10);
```

### 💡 Exemple - Vérifier les ressources pour craft

```java
public boolean canCraftItem(IInventory inventory) {
    // Vérifier les ingrédients
    if (!InventoryAction.hasItem(inventory, Items.diamond, 3)) {
        return false;
    }
    
    if (!InventoryAction.hasItem(inventory, Items.stick, 2)) {
        return false;
    }
    
    if (!InventoryAction.hasItem(inventory, Items.string, 1)) {
        return false;
    }
    
    return true;
}
```

---

## 📦 Slots vides

### Gérer les slots vides

```java
// Trouver le premier slot vide
int emptySlot = InventoryAction.findFirstEmptySlot(inventory);

// Compter les slots vides
int emptyCount = InventoryAction.countEmptySlots(inventory);

// Vérifier si l'inventaire est plein
boolean full = InventoryAction.isFull(inventory);

// Vérifier si l'inventaire est vide
boolean empty = InventoryAction.isEmpty(inventory);
```

### 💡 Exemple - Limite d'items ramassables

```java
public boolean canPickupItem(EntityPlayer player, ItemStack itemToPickup) {
    IInventory inv = player.inventory;
    
    // Vérifier s'il y a de la place
    if (InventoryAction.isFull(inv)) {
        // Peut-on stacker avec un item existant ?
        int slot = InventoryAction.findItemStack(inv, itemToPickup);
        if (slot != -1) {
            ItemStack existing = inv.getStackInSlot(slot);
            int space = existing.getMaxStackSize() - existing.stackSize;
            return space >= itemToPickup.stackSize;
        }
        
        ChatAction.sendError(player, "Inventaire plein !");
        return false;
    }
    
    return true;
}
```

---

## 🔄 Manipulation d'items

### Ajouter et retirer

```java
// Ajouter un item (avec auto-stacking)
boolean added = InventoryAction.addItem(inventory, itemStack);

// Retirer des items
boolean removed = InventoryAction.removeItem(inventory, Items.diamond, 5);

// Vider l'inventaire
InventoryAction.clearInventory(inventory);
```

### Déplacer et échanger

```java
// Échanger deux slots
InventoryAction.swapSlots(inventory, slot1, slot2);

// Déplacer un item vers un autre slot
InventoryAction.moveItem(inventory, fromSlot, toSlot);
```

### 💡 Exemple - Système de craft manuel

```java
public ItemStack craftSword(IInventory craftingGrid) {
    // Vérifier le pattern (épée = 2 diamants + 1 stick)
    ItemStack top = craftingGrid.getStackInSlot(1);
    ItemStack middle = craftingGrid.getStackInSlot(4);
    ItemStack bottom = craftingGrid.getStackInSlot(7);
    
    if (top != null && top.getItem() == Items.diamond &&
        middle != null && middle.getItem() == Items.diamond &&
        bottom != null && bottom.getItem() == Items.stick) {
        
        // Consommer les ingrédients
        InventoryAction.removeItem(craftingGrid, Items.diamond, 2);
        InventoryAction.removeItem(craftingGrid, Items.stick, 1);
        
        // Créer l'épée
        return ItemAction.createItem(Items.diamond_sword, 1);
    }
    
    return null;
}
```

---

## 📊 Stacking et optimisation

### Compacter l'inventaire

```java
// Compacter les stacks d'items identiques
InventoryAction.compactInventory(inventory);
```

**Ce que fait cette fonction :**
- Regroupe les items identiques ensemble
- Optimise l'espace en fusionnant les stacks partielles
- Réduit le nombre de slots utilisés

### 💡 Exemple - Auto-compactage périodique

```java
public class InventoryManager {
    private int tickCounter = 0;
    
    public void update(EntityPlayer player) {
        tickCounter++;
        
        // Compacter toutes les 5 secondes (100 ticks)
        if (tickCounter >= 100) {
            tickCounter = 0;
            
            IInventory inv = player.inventory;
            int slotsBefore = InventoryAction.countEmptySlots(inv);
            
            InventoryAction.compactInventory(inv);
            
            int slotsAfter = InventoryAction.countEmptySlots(inv);
            int gained = slotsAfter - slotsBefore;
            
            if (gained > 0) {
                ChatAction.sendMessage(player, 
                    ChatAction.green("Inventaire optimisé ! +" + gained + " slots"));
            }
        }
    }
}
```

---

## 🔀 Tri d'inventaire

### Méthodes de tri

```java
// Trier par type d'item (regroupe les items similaires)
InventoryAction.sortByType(inventory);

// Trier par nom alphabétique
InventoryAction.sortByName(inventory);

// Trier par quantité
InventoryAction.sortByCount(inventory, true);  // Croissant
InventoryAction.sortByCount(inventory, false); // Décroissant
```

### 💡 Exemple - Commande de tri

```java
public class SortCommand {
    
    public void executeSortCommand(EntityPlayer player, String sortType) {
        IInventory inv = player.inventory;
        
        switch (sortType.toLowerCase()) {
            case "type":
                InventoryAction.sortByType(inv);
                ChatAction.sendSuccess(player, "Trié par type");
                break;
                
            case "name":
                InventoryAction.sortByName(inv);
                ChatAction.sendSuccess(player, "Trié par nom");
                break;
                
            case "count":
                InventoryAction.sortByCount(inv, false); // Plus grande quantité en premier
                ChatAction.sendSuccess(player, "Trié par quantité");
                break;
                
            case "compact":
                InventoryAction.compactInventory(inv);
                ChatAction.sendSuccess(player, "Inventaire compacté");
                break;
                
            default:
                ChatAction.sendError(player, 
                    "Types: type, name, count, compact");
                break;
        }
        
        // Son de confirmation
        SoundAction.playSound(player, "random.click", 1.0F, 1.0F);
    }
}
```

---

## 🔁 Transfert entre inventaires

### Transférer des items

```java
// Transférer tous les items
InventoryAction.transferAll(fromInventory, toInventory);

// Transférer un certain nombre d'items d'un type
int transferred = InventoryAction.transferItem(fromInventory, toInventory, 
    Items.diamond, 10);
```

### 💡 Exemple - Système de coffre automatique

```java
public class AutoChest {
    
    public void depositAllItems(EntityPlayer player, IInventory chest) {
        IInventory playerInv = player.inventory;
        
        // Compter les items avant
        int itemsBefore = InventoryAction.getTotalItemCount(playerInv);
        
        // Transférer tout sauf les items de la hotbar (0-8)
        for (int i = 9; i < playerInv.getSizeInventory(); i++) {
            ItemStack stack = playerInv.getStackInSlot(i);
            if (stack != null) {
                ItemStack copy = stack.copy();
                if (InventoryAction.addItem(chest, copy)) {
                    playerInv.setInventorySlotContents(i, null);
                }
            }
        }
        
        // Compter les items après
        int itemsAfter = InventoryAction.getTotalItemCount(playerInv);
        int deposited = itemsBefore - itemsAfter;
        
        if (deposited > 0) {
            ChatAction.sendSuccess(player, 
                "Déposé " + deposited + " items dans le coffre");
        } else {
            ChatAction.sendWarning(player, "Coffre plein !");
        }
    }
    
    public void withdrawSpecificItem(EntityPlayer player, IInventory chest, 
                                     Item item, int count) {
        // Vérifier si le coffre a l'item
        if (!InventoryAction.hasItem(chest, item, count)) {
            ChatAction.sendError(player, "Pas assez d'items dans le coffre");
            return;
        }
        
        // Transférer
        int transferred = InventoryAction.transferItem(chest, player.inventory, 
            item, count);
        
        if (transferred > 0) {
            ChatAction.sendSuccess(player, 
                "Retiré " + transferred + " x " + item.getUnlocalizedName());
        }
    }
}
```

---

## 🎮 Inventaire du joueur

### Spécifique au joueur

```java
// Trouver un item dans l'inventaire du joueur
int slot = InventoryAction.findItemInPlayerInventory(player, Items.diamond);

// Obtenir les items de la hotbar (slots 0-8)
List<ItemStack> hotbarItems = InventoryAction.getHotbarItems(player);

// Item en main
ItemStack held = InventoryAction.getHeldItem(player);
InventoryAction.setHeldItem(player, newStack);

// Slot sélectionné de la hotbar
int selectedSlot = InventoryAction.getSelectedHotbarSlot(player);
InventoryAction.setSelectedHotbarSlot(player, 3); // Slot 4
```

### 💡 Exemple - Hotbar rapide pour outils

```java
public class QuickToolbar {
    
    public void setupToolbar(EntityPlayer player) {
        // Vider la hotbar
        for (int i = 0; i < 9; i++) {
            player.inventory.setInventorySlotContents(i, null);
        }
        
        // Placer les outils essentiels
        player.inventory.setInventorySlotContents(0, 
            ItemAction.createItem(Items.diamond_sword, 1));
        player.inventory.setInventorySlotContents(1, 
            ItemAction.createItem(Items.diamond_pickaxe, 1));
        player.inventory.setInventorySlotContents(2, 
            ItemAction.createItem(Items.diamond_axe, 1));
        player.inventory.setInventorySlotContents(3, 
            ItemAction.createItem(Items.diamond_shovel, 1));
        player.inventory.setInventorySlotContents(4, 
            ItemAction.createItem(Items.cooked_beef, 64));
        player.inventory.setInventorySlotContents(8, 
            ItemAction.createItem(Items.ender_pearl, 16));
        
        ChatAction.sendSuccess(player, "Hotbar configurée !");
    }
    
    public void cycleToNextTool(EntityPlayer player) {
        int currentSlot = InventoryAction.getSelectedHotbarSlot(player);
        int nextSlot = (currentSlot + 1) % 9;
        
        // Trouver le prochain slot avec un item
        while (player.inventory.getStackInSlot(nextSlot) == null && 
               nextSlot != currentSlot) {
            nextSlot = (nextSlot + 1) % 9;
        }
        
        InventoryAction.setSelectedHotbarSlot(player, nextSlot);
    }
}
```

---

## 💾 Sauvegarde et chargement

### Sauvegarder en NBT

```java
// Sauvegarder l'inventaire
NBTTagList nbtList = InventoryAction.saveInventoryToNBT(inventory);

// Charger l'inventaire
InventoryAction.loadInventoryFromNBT(inventory, nbtList);
```

### 💡 Exemple - Système de coffre ender partagé

```java
public class SharedEnderChest {
    private Map<String, NBTTagList> savedInventories = new HashMap<>();
    
    public void saveInventory(String playerName, IInventory inventory) {
        NBTTagList nbt = InventoryAction.saveInventoryToNBT(inventory);
        savedInventories.put(playerName, nbt);
        
        ChatAction.logInfo("Inventaire de " + playerName + " sauvegardé");
    }
    
    public void loadInventory(String playerName, IInventory inventory) {
        NBTTagList nbt = savedInventories.get(playerName);
        
        if (nbt != null) {
            InventoryAction.loadInventoryFromNBT(inventory, nbt);
            ChatAction.logInfo("Inventaire de " + playerName + " chargé");
        } else {
            ChatAction.logWarning("Aucune sauvegarde pour " + playerName);
        }
    }
    
    public void openSharedChest(EntityPlayer player, IInventory chestInventory) {
        // Charger l'inventaire sauvegardé du joueur
        loadInventory(player.getDisplayName(), chestInventory);
    }
    
    public void closeSharedChest(EntityPlayer player, IInventory chestInventory) {
        // Sauvegarder l'inventaire du joueur
        saveInventory(player.getDisplayName(), chestInventory);
    }
}
```

---

## 📚 Exemples complets

### Système d'inventaire à onglets

```java
public class TabbedInventory {
    private Map<String, NBTTagList> tabs = new HashMap<>();
    private String currentTab = "main";
    
    public void createTab(String tabName) {
        if (!tabs.containsKey(tabName)) {
            tabs.put(tabName, new NBTTagList());
        }
    }
    
    public void switchTab(EntityPlayer player, String newTab) {
        // Sauvegarder l'onglet actuel
        IInventory inv = player.inventory;
        NBTTagList current = InventoryAction.saveInventoryToNBT(inv);
        tabs.put(currentTab, current);
        
        // Charger le nouvel onglet
        if (!tabs.containsKey(newTab)) {
            createTab(newTab);
        }
        
        InventoryAction.loadInventoryFromNBT(inv, tabs.get(newTab));
        currentTab = newTab;
        
        ChatAction.sendInfo(player, "Onglet: " + newTab);
    }
    
    public void showTabs(EntityPlayer player) {
        ChatAction.sendHeader(player, "ONGLETS DISPONIBLES");
        
        for (String tab : tabs.keySet()) {
            String prefix = tab.equals(currentTab) ? "§a► " : "§7  ";
            
            IChatComponent component = ChatAction.createClickableHoverMessage(
                prefix + tab,
                "/tab switch " + tab,
                "Cliquez pour changer d'onglet"
            );
            
            player.addChatMessage(component);
        }
    }
}
```

### Système de filtre automatique

```java
public class ItemFilter {
    private List<Item> whitelist = new ArrayList<>();
    private List<Item> blacklist = new ArrayList<>();
    
    public void addToWhitelist(Item item) {
        whitelist.add(item);
    }
    
    public void addToBlacklist(Item item) {
        blacklist.add(item);
    }
    
    public void filterInventory(IInventory inventory, IInventory output) {
        for (int i = 0; i < inventory.getSizeInventory(); i++) {
            ItemStack stack = inventory.getStackInSlot(i);
            
            if (stack != null) {
                Item item = stack.getItem();
                
                // Vérifier whitelist
                if (!whitelist.isEmpty() && !whitelist.contains(item)) {
                    continue;
                }
                
                // Vérifier blacklist
                if (blacklist.contains(item)) {
                    continue;
                }
                
                // Transférer l'item
                ItemStack copy = stack.copy();
                if (InventoryAction.addItem(output, copy)) {
                    inventory.setInventorySlotContents(i, null);
                }
            }
        }
    }
    
    public void autoSortChest(IInventory chest) {
        // Séparer les items par catégorie
        List<ItemStack> tools = new ArrayList<>();
        List<ItemStack> blocks = new ArrayList<>();
        List<ItemStack> food = new ArrayList<>();
        List<ItemStack> misc = new ArrayList<>();
        
        // Collecter tous les items
        for (int i = 0; i < chest.getSizeInventory(); i++) {
            ItemStack stack = chest.getStackInSlot(i);
            if (stack != null) {
                if (stack.getItem() instanceof ItemTool) {
                    tools.add(stack);
                } else if (Block.getBlockFromItem(stack.getItem()) != Blocks.air) {
                    blocks.add(stack);
                } else if (stack.getItem() instanceof ItemFood) {
                    food.add(stack);
                } else {
                    misc.add(stack);
                }
            }
        }
        
        // Vider le coffre
        InventoryAction.clearInventory(chest);
        
        // Remplir par catégorie
        int slot = 0;
        for (ItemStack stack : tools) {
            if (slot < chest.getSizeInventory()) {
                chest.setInventorySlotContents(slot++, stack);
            }
        }
        for (ItemStack stack : blocks) {
            if (slot < chest.getSizeInventory()) {
                chest.setInventorySlotContents(slot++, stack);
            }
        }
        for (ItemStack stack : food) {
            if (slot < chest.getSizeInventory()) {
                chest.setInventorySlotContents(slot++, stack);
            }
        }
        for (ItemStack stack : misc) {
            if (slot < chest.getSizeInventory()) {
                chest.setInventorySlotContents(slot++, stack);
            }
        }
    }
}
```

---

## 📊 Informations utiles

### Statistiques d'inventaire

```java
// Nombre total d'items
int totalItems = InventoryAction.getTotalItemCount(inventory);

// Nombre d'items uniques différents
int uniqueItems = InventoryAction.getUniqueItemCount(inventory);

// Liste de tous les items
List<ItemStack> allItems = InventoryAction.getAllItems(inventory);
```

---

## 📚 Voir aussi

- [ItemAction](ItemAction) - Manipulation des ItemStack
- [PlayerAction](PlayerAction) - Pour l'inventaire du joueur
- [NBTAction](NBTAction) - Manipulation avancée du NBT

[← Retour au Wiki](Home)