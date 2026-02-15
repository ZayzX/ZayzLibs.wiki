# NBTAction

Le module **NBTAction** fournit des outils complets pour manipuler les données NBT (Named Binary Tag) dans Minecraft : stockage de données personnalisées, sérialisation, comparaison, et manipulation avancée.

## 📋 Table des matières

- [Types de données basiques](#-types-de-données-basiques)
- [Compound et List](#-compound-et-list)
- [Arrays](#-arrays)
- [Vérifications](#-vérifications)
- [Copie et fusion](#-copie-et-fusion)
- [Listes](#-listes)
- [Informations et debug](#-informations-et-debug)

---

## 📝 Types de données basiques

### String

```java
// Créer un compound
NBTTagCompound nbt = NBTAction.createCompound();

// Définir une string
NBTAction.setString(nbt, "name", "Player123");

// Obtenir une string
String name = NBTAction.getString(nbt, "name"); // Retourne "" si absent

// Avec valeur par défaut
String name = NBTAction.getString(nbt, "name", "Unknown");
```

### Integer

```java
// Définir un int
NBTAction.setInt(nbt, "score", 1000);

// Obtenir un int
int score = NBTAction.getInt(nbt, "score"); // Retourne 0 si absent

// Avec valeur par défaut
int score = NBTAction.getInt(nbt, "score", 100);
```

### Float et Double

```java
// Float
NBTAction.setFloat(nbt, "speed", 1.5F);
float speed = NBTAction.getFloat(nbt, "speed");
float speed = NBTAction.getFloat(nbt, "speed", 1.0F);

// Double
NBTAction.setDouble(nbt, "damage", 25.5);
double damage = NBTAction.getDouble(nbt, "damage");
double damage = NBTAction.getDouble(nbt, "damage", 10.0);
```

### Boolean

```java
// Boolean
NBTAction.setBoolean(nbt, "active", true);
boolean active = NBTAction.getBoolean(nbt, "active");
boolean active = NBTAction.getBoolean(nbt, "active", false);
```

### Long, Byte, Short

```java
// Long
NBTAction.setLong(nbt, "timestamp", System.currentTimeMillis());
long time = NBTAction.getLong(nbt, "timestamp");

// Byte
NBTAction.setByte(nbt, "level", (byte)5);
byte level = NBTAction.getByte(nbt, "level");

// Short
NBTAction.setShort(nbt, "count", (short)100);
short count = NBTAction.getShort(nbt, "count");
```

### 💡 Exemple - Données de joueur

```java
public NBTTagCompound savePlayerData(EntityPlayer player) {
    NBTTagCompound data = NBTAction.createCompound();
    
    NBTAction.setString(data, "name", player.getDisplayName());
    NBTAction.setInt(data, "level", PlayerAction.getExperienceLevel(player));
    NBTAction.setFloat(data, "health", PlayerAction.getHealth(player));
    NBTAction.setDouble(data, "x", player.posX);
    NBTAction.setDouble(data, "y", player.posY);
    NBTAction.setDouble(data, "z", player.posZ);
    
    return data;
}
```

---

## 🗂️ Compound et List

### NBTTagCompound (structures imbriquées)

```java
// Créer un sous-compound
NBTTagCompound stats = NBTAction.createCompound();
NBTAction.setInt(stats, "kills", 50);
NBTAction.setInt(stats, "deaths", 10);

// L'ajouter au compound principal
NBTAction.setCompound(nbt, "stats", stats);

// Le récupérer
NBTTagCompound retrievedStats = NBTAction.getCompound(nbt, "stats");
int kills = NBTAction.getInt(retrievedStats, "kills");
```

### NBTTagList

```java
// Créer une liste
NBTTagList list = NBTAction.createList();

// Définir la liste
NBTAction.setList(nbt, "items", list);

// Récupérer la liste
NBTTagList retrievedList = NBTAction.getList(nbt, "items", NBTAction.TAG_COMPOUND);
```

**Types de TAG disponibles :**
- `TAG_BYTE` (1), `TAG_SHORT` (2), `TAG_INT` (3)
- `TAG_LONG` (4), `TAG_FLOAT` (5), `TAG_DOUBLE` (6)
- `TAG_STRING` (8), `TAG_LIST` (9), `TAG_COMPOUND` (10)

### 💡 Exemple - Inventaire sauvegardé

```java
public NBTTagCompound saveInventory(List<ItemStack> items) {
    NBTTagCompound nbt = NBTAction.createCompound();
    NBTTagList itemList = NBTAction.createList();
    
    for (int i = 0; i < items.size(); i++) {
        ItemStack stack = items.get(i);
        if (stack != null) {
            NBTTagCompound itemData = NBTAction.createCompound();
            NBTAction.setInt(itemData, "slot", i);
            stack.writeToNBT(itemData);
            NBTAction.addCompoundToList(itemList, itemData);
        }
    }
    
    NBTAction.setList(nbt, "items", itemList);
    NBTAction.setInt(nbt, "size", items.size());
    
    return nbt;
}
```

---

## 📊 Arrays

### Int Array

```java
// Sauvegarder un tableau d'entiers
int[] coords = {100, 64, 200};
NBTAction.setIntArray(nbt, "spawnPoint", coords);

// Récupérer le tableau
int[] retrieved = NBTAction.getIntArray(nbt, "spawnPoint");
```

### Byte Array

```java
// Sauvegarder un tableau de bytes
byte[] data = {1, 2, 3, 4, 5};
NBTAction.setByteArray(nbt, "binaryData", data);

// Récupérer le tableau
byte[] retrieved = NBTAction.getByteArray(nbt, "binaryData");
```

### 💡 Exemple - Sauvegarder des positions

```java
public void saveWaypoint(NBTTagCompound nbt, String name, int x, int y, int z) {
    int[] coords = {x, y, z};
    NBTAction.setIntArray(nbt, "waypoint_" + name, coords);
}

public void teleportToWaypoint(EntityPlayer player, NBTTagCompound nbt, String name) {
    int[] coords = NBTAction.getIntArray(nbt, "waypoint_" + name);
    
    if (coords.length == 3) {
        PlayerAction.teleport(player, coords[0], coords[1], coords[2]);
        ChatAction.sendSuccess(player, "Téléporté à " + name);
    }
}
```

---

## ✔️ Vérifications

### Vérifier l'existence

```java
// Vérifier si une clé existe
boolean exists = NBTAction.hasKey(nbt, "score");

// Vérifier si le NBT est vide
boolean empty = NBTAction.isEmpty(nbt);
```

### Supprimer des données

```java
// Supprimer une clé
NBTAction.removeKey(nbt, "oldData");

// Vider complètement le NBT
NBTAction.clear(nbt);
```

### 💡 Exemple - Migration de données

```java
public void migratePlayerData(NBTTagCompound nbt) {
    if (NBTAction.hasKey(nbt, "old_score")) {
        int score = NBTAction.getInt(nbt, "old_score");
        NBTAction.setInt(nbt, "new_score", score);
        NBTAction.removeKey(nbt, "old_score");
    }
}
```

---

## 🔄 Copie et fusion

### Copier

```java
// Copier un NBT
NBTTagCompound copy = NBTAction.copy(nbt);

// Copier vers un autre NBT
NBTTagCompound target = NBTAction.createCompound();
NBTAction.copyTo(source, target);
```

### Fusionner

```java
// Fusionner deux NBT (nbt2 écrase nbt1 en cas de conflit)
NBTTagCompound merged = NBTAction.merge(nbt1, nbt2);
```

### Comparer

```java
// Égalité stricte
boolean equal = NBTAction.equals(nbt1, nbt2);

// Vérifier si nbt contient toutes les clés de subset
boolean contains = NBTAction.contains(nbt, subset);
```

### 💡 Exemple - Système de templates

```java
public class TemplateSystem {
    private Map<String, NBTTagCompound> templates = new HashMap<>();
    
    public void saveTemplate(String name, NBTTagCompound data) {
        NBTTagCompound template = NBTAction.copy(data);
        templates.put(name, template);
    }
    
    public NBTTagCompound applyTemplate(NBTTagCompound base, String templateName) {
        NBTTagCompound template = templates.get(templateName);
        return NBTAction.merge(base, template);
    }
}
```

---

## 📋 Listes

### Manipuler les listes

```java
NBTTagList list = NBTAction.createList();

// Ajouter des strings
NBTAction.addStringToList(list, "value1");
NBTAction.addStringToList(list, "value2");

// Obtenir des strings
String value = NBTAction.getStringFromList(list, 0);

// Ajouter des compounds
NBTTagCompound item = NBTAction.createCompound();
NBTAction.setInt(item, "id", 1);
NBTAction.addCompoundToList(list, item);

// Obtenir des compounds
NBTTagCompound retrieved = NBTAction.getCompoundFromList(list, 0);

// Taille de la liste
int size = NBTAction.getListSize(list);
```

### Conversion Java List

```java
// Liste Java vers NBT
List<String> javaList = Arrays.asList("A", "B", "C");
NBTTagList nbtList = NBTAction.javaListToStringList(javaList);

// NBT vers Liste Java
List<String> converted = NBTAction.stringListToJavaList(nbtList);
```

### 💡 Exemple - Historique d'actions

```java
public void addAction(NBTTagCompound nbt, String action) {
    NBTTagList history = NBTAction.getList(nbt, "history", NBTAction.TAG_COMPOUND);
    
    NBTTagCompound entry = NBTAction.createCompound();
    NBTAction.setString(entry, "action", action);
    NBTAction.setLong(entry, "timestamp", System.currentTimeMillis());
    
    NBTAction.addCompoundToList(history, entry);
    NBTAction.setList(nbt, "history", history);
}
```

---

## 🔍 Informations et debug

### Obtenir des informations

```java
// Obtenir toutes les clés
List<String> keys = NBTAction.getKeys(nbt);

// Nombre de clés
int count = NBTAction.getKeyCount(nbt);

// Afficher en string
String str = NBTAction.toString(nbt);
```

### Debug

```java
// Afficher le NBT formaté dans la console
NBTAction.printNBT(nbt);
```

### 💡 Exemple - Inspecteur de données

```java
public void inspectNBT(EntityPlayer player, NBTTagCompound nbt) {
    ChatAction.sendHeader(player, "DONNÉES NBT");
    
    for (String key : NBTAction.getKeys(nbt)) {
        NBTBase tag = nbt.getTag(key);
        ChatAction.sendMessage(player,
            ChatAction.yellow(key + ": ") + 
            ChatAction.white(tag.toString()));
    }
    
    ChatAction.sendMessage(player, 
        ChatAction.gray("Total: " + NBTAction.getKeyCount(nbt) + " clés"));
}
```

---

## 📚 Exemples complets

### Système de quêtes

```java
public class QuestSystem {
    
    public NBTTagCompound createQuest(String name, String description) {
        NBTTagCompound quest = NBTAction.createCompound();
        
        NBTAction.setString(quest, "name", name);
        NBTAction.setString(quest, "description", description);
        NBTAction.setInt(quest, "progress", 0);
        NBTAction.setInt(quest, "maxProgress", 10);
        NBTAction.setBoolean(quest, "completed", false);
        
        NBTTagCompound rewards = NBTAction.createCompound();
        NBTAction.setInt(rewards, "xp", 100);
        NBTAction.setCompound(quest, "rewards", rewards);
        
        return quest;
    }
    
    public void updateProgress(NBTTagCompound quest, int amount) {
        int current = NBTAction.getInt(quest, "progress");
        int max = NBTAction.getInt(quest, "maxProgress");
        
        int newProgress = Math.min(current + amount, max);
        NBTAction.setInt(quest, "progress", newProgress);
        
        if (newProgress >= max) {
            NBTAction.setBoolean(quest, "completed", true);
        }
    }
}
```

### Configuration persistante

```java
public class ConfigManager {
    private NBTTagCompound config = NBTAction.createCompound();
    
    public void loadDefaults() {
        NBTAction.setBoolean(config, "pvp", true);
        NBTAction.setInt(config, "maxPlayers", 20);
        NBTAction.setString(config, "motd", "Bienvenue !");
        
        NBTTagCompound advanced = NBTAction.createCompound();
        NBTAction.setInt(advanced, "viewDistance", 10);
        NBTAction.setCompound(config, "advanced", advanced);
    }
    
    public void set(String key, Object value) {
        if (value instanceof Integer) {
            NBTAction.setInt(config, key, (Integer)value);
        } else if (value instanceof Boolean) {
            NBTAction.setBoolean(config, key, (Boolean)value);
        } else if (value instanceof String) {
            NBTAction.setString(config, key, (String)value);
        }
    }
}
```

---

## 📚 Voir aussi

- [ItemAction](ItemAction) - NBT sur items
- [InventoryAction](InventoryAction) - Sauvegarde inventaires

[← Retour au Wiki](Home)