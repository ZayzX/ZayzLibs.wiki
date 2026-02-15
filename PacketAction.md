# PacketAction

Le module **PacketAction** fournit un système simplifié pour la communication réseau entre le client et le serveur dans Minecraft : envoi de paquets, handlers, et packets prédéfinis.

## 📋 Table des matières

- [Initialisation](#-initialisation)
- [Enregistrement de packets](#-enregistrement-de-packets)
- [Envoi de packets](#-envoi-de-packets)
- [Packets prédéfinis](#-packets-prédéfinis)
- [Créer des packets personnalisés](#-créer-des-packets-personnalisés)
- [Handlers](#-handlers)

---

## 🚀 Initialisation

### Initialiser le réseau

```java
// Dans votre classe principale du mod (preInit ou init)
@Mod.EventHandler
public void init(FMLInitializationEvent event) {
    // Initialiser avec un nom de canal unique
    PacketAction.initNetwork("monmod");
}
```

**Important :** Le nom du canal doit être unique et inférieur à 20 caractères.

### 💡 Exemple - Classe principale

```java
@Mod(modid = "MonMod", name = "Mon Mod", version = "1.0")
public class MonMod {
    
    @Mod.EventHandler
    public void preInit(FMLPreInitializationEvent event) {
        // Initialiser le réseau
        PacketAction.initNetwork("monmod");
        
        // Enregistrer les packets (voir section suivante)
    }
}
```

---

## 📝 Enregistrement de packets

### Enregistrer un packet

```java
// Enregistrer un packet avec son handler
PacketAction.registerPacket(
    HandlerClass.class,  // Classe du handler
    PacketClass.class,   // Classe du packet
    Side.SERVER          // Côté (SERVER ou CLIENT)
);
```

**Côtés disponibles :**
- `Side.SERVER` - Le packet est reçu côté serveur (envoyé depuis le client)
- `Side.CLIENT` - Le packet est reçu côté client (envoyé depuis le serveur)

### 💡 Exemple - Enregistrement de plusieurs packets

```java
@Mod.EventHandler
public void init(FMLInitializationEvent event) {
    PacketAction.initNetwork("monmod");
    
    // Packet client -> serveur
    PacketAction.registerPacket(
        TeleportHandler.class,
        PacketTeleport.class,
        Side.SERVER
    );
    
    // Packet serveur -> client
    PacketAction.registerPacket(
        UpdateHealthHandler.class,
        PacketUpdateHealth.class,
        Side.CLIENT
    );
}
```

---

## 📤 Envoi de packets

### Envoyer au serveur

```java
// Depuis le client vers le serveur
PacketAction.sendToServer(packet);
```

### Envoyer à un joueur

```java
// Depuis le serveur vers un joueur spécifique
PacketAction.sendToPlayer(packet, player);
```

### Envoyer à tous les joueurs

```java
// Depuis le serveur vers tous les joueurs connectés
PacketAction.sendToAll(packet);
```

### Envoyer à une dimension

```java
// Vers tous les joueurs d'une dimension
PacketAction.sendToDimension(packet, dimensionId);

// Exemples
PacketAction.sendToDimension(packet, 0);  // Overworld
PacketAction.sendToDimension(packet, -1); // Nether
PacketAction.sendToDimension(packet, 1);  // End
```

### Envoyer autour d'une position

```java
// Vers les joueurs dans un rayon
PacketAction.sendToAllAround(packet, x, y, z, range, dimensionId);

// Vers les joueurs autour d'un joueur
PacketAction.sendToAllAroundPlayer(packet, player, range);
```

### 💡 Exemple - Synchronisation d'effet

```java
public void showEffectToNearbyPlayers(EntityPlayer player) {
    // Créer le packet
    PacketAction.PacketCoordinates packet = 
        new PacketAction.PacketCoordinates(player.posX, player.posY, player.posZ);
    
    // Envoyer à tous les joueurs dans un rayon de 50 blocs
    PacketAction.sendToAllAroundPlayer(packet, player, 50.0);
}
```

---

## 📦 Packets prédéfinis

### PacketString

```java
// Créer
PacketAction.PacketString packet = new PacketAction.PacketString("Hello World!");

// Envoyer
PacketAction.sendToServer(packet);

// Lire dans le handler
String message = packet.message;
```

### PacketInteger

```java
// Créer
PacketAction.PacketInteger packet = new PacketAction.PacketInteger(42);

// Lire
int value = packet.value;
```

### PacketFloat / PacketDouble / PacketBoolean

```java
PacketAction.PacketFloat packetF = new PacketAction.PacketFloat(3.14F);
PacketAction.PacketDouble packetD = new PacketAction.PacketDouble(3.14159);
PacketAction.PacketBoolean packetB = new PacketAction.PacketBoolean(true);
```

### PacketCoordinates

```java
// Créer
PacketAction.PacketCoordinates packet = 
    new PacketAction.PacketCoordinates(x, y, z);

// Lire
double x = packet.x;
double y = packet.y;
double z = packet.z;
```

### PacketMultiData

```java
// Créer (int, float, string)
PacketAction.PacketMultiData packet = 
    new PacketAction.PacketMultiData(100, 1.5F, "data");

// Lire
int intValue = packet.intValue;
float floatValue = packet.floatValue;
String stringValue = packet.stringValue;
```

### PacketEmpty

```java
// Signal simple sans données
PacketAction.PacketEmpty packet = new PacketAction.PacketEmpty();
PacketAction.sendToServer(packet);
```

---

## 🔧 Créer des packets personnalisés

### Structure de base

```java
public class PacketCustom implements IMessage {
    // Données du packet
    public int id;
    public String name;
    public float value;
    
    // Constructeur vide requis
    public PacketCustom() {}
    
    // Constructeur avec paramètres
    public PacketCustom(int id, String name, float value) {
        this.id = id;
        this.name = name;
        this.value = value;
    }
    
    @Override
    public void fromBytes(ByteBuf buf) {
        // Lire les données (MÊME ORDRE que toBytes)
        id = buf.readInt();
        
        int nameLength = buf.readInt();
        name = new String(buf.readBytes(nameLength).array());
        
        value = buf.readFloat();
    }
    
    @Override
    public void toBytes(ByteBuf buf) {
        // Écrire les données (MÊME ORDRE que fromBytes)
        buf.writeInt(id);
        
        byte[] nameBytes = name.getBytes();
        buf.writeInt(nameBytes.length);
        buf.writeBytes(nameBytes);
        
        buf.writeFloat(value);
    }
}
```

### Types de données disponibles

```java
// Nombres
buf.writeInt(int) / buf.readInt()
buf.writeFloat(float) / buf.readFloat()
buf.writeDouble(double) / buf.readDouble()
buf.writeLong(long) / buf.readLong()

// Boolean
buf.writeBoolean(boolean) / buf.readBoolean()

// String (nécessite taille)
byte[] bytes = string.getBytes();
buf.writeInt(bytes.length);
buf.writeBytes(bytes);

int length = buf.readInt();
String str = new String(buf.readBytes(length).array());
```

### 💡 Exemple - Packet de compétence

```java
public class PacketSkill implements IMessage {
    public String skillName;
    public int level;
    public float cooldown;
    
    public PacketSkill() {}
    
    public PacketSkill(String skillName, int level, float cooldown) {
        this.skillName = skillName;
        this.level = level;
        this.cooldown = cooldown;
    }
    
    @Override
    public void fromBytes(ByteBuf buf) {
        int length = buf.readInt();
        skillName = new String(buf.readBytes(length).array());
        level = buf.readInt();
        cooldown = buf.readFloat();
    }
    
    @Override
    public void toBytes(ByteBuf buf) {
        byte[] bytes = skillName.getBytes();
        buf.writeInt(bytes.length);
        buf.writeBytes(bytes);
        buf.writeInt(level);
        buf.writeFloat(cooldown);
    }
}
```

---

## 🎯 Handlers

### Structure d'un handler

```java
public class MonHandler implements IMessageHandler<MonPacket, IMessage> {
    @Override
    public IMessage onMessage(MonPacket message, MessageContext ctx) {
        // Obtenir le joueur
        EntityPlayerMP player = PacketAction.getPlayerFromContext(ctx);
        
        if (player != null) {
            // IMPORTANT: Utiliser un Runnable pour le thread principal
            player.getServerForPlayer().addScheduledTask(new Runnable() {
                @Override
                public void run() {
                    // Code ici s'exécute sur le thread principal
                    traiterPacket(player, message);
                }
            });
        }
        
        return null;
    }
    
    private void traiterPacket(EntityPlayerMP player, MonPacket message) {
        // Logique du handler
    }
}
```

### 💡 Exemple - Handler de téléportation

```java
public class TeleportHandler implements IMessageHandler<PacketCoordinates, IMessage> {
    @Override
    public IMessage onMessage(PacketCoordinates message, MessageContext ctx) {
        EntityPlayerMP player = PacketAction.getPlayerFromContext(ctx);
        
        if (player != null) {
            player.getServerForPlayer().addScheduledTask(new Runnable() {
                @Override
                public void run() {
                    double x = message.x;
                    double y = message.y;
                    double z = message.z;
                    
                    // Valider la position
                    if (y >= 0 && y <= 256) {
                        player.setPositionAndUpdate(x, y, z);
                        
                        // Effet
                        ParticleAction.spawnPortalEffect(player.worldObj, x, y, z, 20);
                        ChatAction.sendSuccess(player, "Téléportation réussie !");
                    }
                }
            });
        }
        
        return null;
    }
}
```

---

## 📚 Exemples complets

### Système de quête réseau

```java
// PACKET
public class PacketQuestUpdate implements IMessage {
    public int questId;
    public int progress;
    public boolean completed;
    
    public PacketQuestUpdate() {}
    
    public PacketQuestUpdate(int questId, int progress, boolean completed) {
        this.questId = questId;
        this.progress = progress;
        this.completed = completed;
    }
    
    @Override
    public void fromBytes(ByteBuf buf) {
        questId = buf.readInt();
        progress = buf.readInt();
        completed = buf.readBoolean();
    }
    
    @Override
    public void toBytes(ByteBuf buf) {
        buf.writeInt(questId);
        buf.writeInt(progress);
        buf.writeBoolean(completed);
    }
}

// HANDLER
public class QuestUpdateHandler implements IMessageHandler<PacketQuestUpdate, IMessage> {
    @Override
    public IMessage onMessage(PacketQuestUpdate message, MessageContext ctx) {
        EntityPlayerMP player = PacketAction.getPlayerFromContext(ctx);
        
        if (player != null) {
            player.getServerForPlayer().addScheduledTask(new Runnable() {
                @Override
                public void run() {
                    if (message.completed) {
                        ChatAction.sendSuccess(player, "§6§lQUÊTE TERMINÉE !");
                        PlayerAction.addExperience(player, 100);
                    }
                }
            });
        }
        
        return null;
    }
}
```

### Système de synchronisation

```java
public class PacketSyncData implements IMessage {
    public int health;
    public int mana;
    public int level;
    
    public PacketSyncData() {}
    
    public PacketSyncData(int health, int mana, int level) {
        this.health = health;
        this.mana = mana;
        this.level = level;
    }
    
    @Override
    public void fromBytes(ByteBuf buf) {
        health = buf.readInt();
        mana = buf.readInt();
        level = buf.readInt();
    }
    
    @Override
    public void toBytes(ByteBuf buf) {
        buf.writeInt(health);
        buf.writeInt(mana);
        buf.writeInt(level);
    }
}

// SYNCHRONISATION
public void syncToClient(EntityPlayerMP player) {
    int health = (int)PlayerAction.getHealth(player);
    int mana = 100; // Votre système de mana
    int level = PlayerAction.getExperienceLevel(player);
    
    PacketSyncData packet = new PacketSyncData(health, mana, level);
    PacketAction.sendToPlayer(packet, player);
}
```

---

## 💡 Bonnes pratiques

### Thread principal

```java
// TOUJOURS exécuter sur le thread principal
player.getServerForPlayer().addScheduledTask(new Runnable() {
    @Override
    public void run() {
        // Code ici
    }
});
```

### Validation

```java
// Toujours valider les données reçues
if (player != null && message.value >= 0 && message.value <= 100) {
    // Traiter
}
```

### Ordre des données

```java
// IMPORTANT: Même ordre dans toBytes et fromBytes
@Override
public void toBytes(ByteBuf buf) {
    buf.writeInt(a);    // 1
    buf.writeFloat(b);  // 2
}

@Override
public void fromBytes(ByteBuf buf) {
    a = buf.readInt();     // 1
    b = buf.readFloat();   // 2
}
```

---

## 📚 Voir aussi

- [PlayerAction](PlayerAction) - Actions sur les joueurs
- [ChatAction](ChatAction) - Messages réseau

[← Retour au Wiki](Home)