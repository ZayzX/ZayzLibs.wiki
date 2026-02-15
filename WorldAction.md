# WorldAction

Le module **WorldAction** fournit des outils complets pour manipuler le monde Minecraft : météo, temps, explosions, difficulté, gamerules, biomes, et bien plus.

## 📋 Table des matières

- [Météo](#-météo)
- [Temps et cycle jour/nuit](#-temps-et-cycle-journuit)
- [Explosions](#-explosions)
- [Entités et joueurs](#-entités-et-joueurs)
- [Difficulté](#-difficulté)
- [Biomes](#-biomes)
- [Gamerules](#-gamerules)
- [Informations du monde](#-informations-du-monde)

---

## 🌦️ Météo

### Contrôler la météo

```java
// Vérifier la météo
boolean raining = WorldAction.isRaining(world);
boolean thundering = WorldAction.isThundering(world);

// Activer/désactiver la pluie
WorldAction.setRaining(world, true);
WorldAction.setRaining(world, false);

// Activer/désactiver l'orage
WorldAction.setThundering(world, true);
WorldAction.setThundering(world, false);

// Effacer toute météo
WorldAction.clearWeather(world);
```

### Durée de la météo

```java
// Obtenir le temps restant (en ticks)
int rainTime = WorldAction.getRainTime(world);
int thunderTime = WorldAction.getThunderTime(world);

// Définir la durée
WorldAction.setRainTime(world, 6000); // 5 minutes
WorldAction.setThunderTime(world, 3000);
```

### Foudre

```java
// Faire tomber la foudre
WorldAction.strikeLightning(world, x, y, z);

// Foudre sans dégâts (effet visuel)
WorldAction.strikeLightningEffect(world, x, y, z);
```

### 💡 Exemple - Système d'événement météo

```java
public class WeatherEvent {
    
    public void startStorm(World world, int duration) {
        WorldAction.setRaining(world, true);
        WorldAction.setThundering(world, true);
        WorldAction.setRainTime(world, duration);
        WorldAction.setThunderTime(world, duration);
        
        // Annoncer
        ChatAction.broadcast("§c§lTEMPÊTE EN APPROCHE !");
        
        // Son
        WorldAction.playSound(world, 0, 100, 0, "ambient.weather.thunder", 
                             5.0F, 1.0F);
    }
    
    public void randomLightningStrikes(World world, int count) {
        Random rand = WorldAction.getRandom(world);
        
        for (int i = 0; i < count; i++) {
            // Position aléatoire autour du spawn
            int x = WorldAction.getSpawnX(world) + rand.nextInt(200) - 100;
            int z = WorldAction.getSpawnZ(world) + rand.nextInt(200) - 100;
            int y = WorldAction.getTopSolidOrLiquidBlock(world, x, z);
            
            WorldAction.strikeLightning(world, x, y, z);
        }
    }
}
```

---

## 🕐 Temps et cycle jour/nuit

### Obtenir et définir le temps

```java
// Temps actuel (0-24000)
long time = WorldAction.getWorldTime(world);

// Définir le temps
WorldAction.setWorldTime(world, 6000); // Midi

// Ajouter du temps
WorldAction.addWorldTime(world, 1000);

// Temps total depuis création du monde
long totalTime = WorldAction.getTotalWorldTime(world);
```

### Moments prédéfinis

```java
// Jour (lever du soleil)
WorldAction.setDay(world); // 1000 ticks

// Midi
WorldAction.setNoon(world); // 6000 ticks

// Nuit (coucher du soleil)
WorldAction.setNight(world); // 13000 ticks

// Minuit
WorldAction.setMidnight(world); // 18000 ticks
```

### Vérifier le moment

```java
// Vérifier si jour ou nuit
boolean day = WorldAction.isDaytime(world);
boolean night = WorldAction.isNighttime(world);
```

**Valeurs de temps :**
- `0` - Début du cycle (6h00)
- `6000` - Midi
- `12000` - Crépuscule (18h00)
- `13000` - Nuit
- `18000` - Minuit
- `24000` - Fin du cycle (retour à 0)

### 💡 Exemple - Événements selon l'heure

```java
public class TimeBasedEvents {
    
    public void checkTimeEvents(World world) {
        long time = WorldAction.getWorldTime(world) % 24000;
        
        // Événement du matin (6h)
        if (time == 0) {
            ChatAction.broadcast("§e☀ Bonjour ! Une nouvelle journée commence.");
            WorldAction.clearWeather(world);
        }
        
        // Événement du midi (12h)
        if (time == 6000) {
            // Soigner tous les joueurs
            for (Object obj : world.playerEntities) {
                EntityPlayer player = (EntityPlayer) obj;
                PlayerAction.addHealth(player, 2.0F);
            }
        }
        
        // Événement de la nuit (18h)
        if (time == 13000) {
            ChatAction.broadcast("§4☾ La nuit tombe... Attention aux monstres !");
        }
    }
}
```

---

## 💥 Explosions

### Créer des explosions

```java
// Explosion simple
WorldAction.createExplosion(world, x, y, z, power);

// Explosion avec feu
WorldAction.createExplosion(world, entity, x, y, z, power, true);

// Explosion personnalisée
WorldAction.createExplosionWithDamage(world, x, y, z, power, 
    fire, destroyBlocks);
```

**Puissances courantes :**
- `2.0F` - Petite (creeper)
- `4.0F` - Moyenne (TNT)
- `6.0F` - Grande (charged creeper)
- `10.0F` - Énorme (wither)

### 💡 Exemple - Mine explosive

```java
public void createExplosiveTrap(World world, int x, int y, int z) {
    // Placer une pierre de pression
    BlockAction.setBlock(world, x, y, z, Blocks.stone_pressure_plate);
    
    // Vérifier si un joueur marche dessus
    List<EntityPlayer> players = EntityAction.getEntitiesOfTypeInRange(world,
        x, y, z, 1.0, EntityPlayer.class);
    
    if (!players.isEmpty()) {
        // BOUM !
        WorldAction.createExplosion(world, x, y - 1, z, 3.0F);
        
        // Particules
        for (int i = 0; i < 50; i++) {
            WorldAction.spawnParticle(world, "hugeexplosion",
                x + 0.5, y + 0.5, z + 0.5, 0, 0, 0);
        }
    }
}
```

---

## 👥 Entités et joueurs

### Gérer les entités

```java
// Spawner une entité
WorldAction.spawnEntity(world, entity);

// Retirer une entité
WorldAction.removeEntity(world, entity);

// Retirer toutes les entités d'un type
WorldAction.removeAllEntitiesOfType(world, EntityZombie.class);
```

### Trouver le joueur le plus proche

```java
EntityPlayer nearest = WorldAction.getNearestPlayer(world, x, y, z, radius);

if (nearest != null) {
    ChatAction.sendMessage(nearest, "Vous êtes le plus proche !");
}
```

### Spawner des items

```java
// Faire apparaître un item au sol
WorldAction.dropItem(world, x, y, z, itemStack);

// Avec vélocité
WorldAction.dropItemWithVelocity(world, x, y, z, itemStack, velX, velY, velZ);
```

### 💡 Exemple - Système de loot aérien

```java
public void dropSupplyCrate(World world, int x, int z) {
    int y = WorldAction.getTopSolidOrLiquidBlock(world, x, z) + 50;
    
    ChatAction.broadcast("§6§lCaisse de ravitaillement en chute !");
    
    // Particules de fumée
    for (int i = 0; i < 20; i++) {
        WorldAction.spawnParticle(world, "smoke",
            x + 0.5, y, z + 0.5, 0, -0.1, 0);
    }
    
    // Items précieux
    WorldAction.dropItem(world, x, y, z, 
        ItemAction.createItem(Items.diamond, 5));
    WorldAction.dropItem(world, x, y, z, 
        ItemAction.createItem(Items.golden_apple, 3));
    WorldAction.dropItem(world, x, y, z, 
        ItemAction.createItem(Items.enchanted_book, 1));
    
    // Son
    WorldAction.playSound(world, x, y, z, "fireworks.launch", 2.0F, 1.0F);
}
```

---

## 😈 Difficulté

### Obtenir et définir

```java
// Obtenir la difficulté actuelle
EnumDifficulty difficulty = WorldAction.getDifficulty(world);

// Définir la difficulté
WorldAction.setDifficulty(world, EnumDifficulty.PEACEFUL);
WorldAction.setDifficulty(world, EnumDifficulty.EASY);
WorldAction.setDifficulty(world, EnumDifficulty.NORMAL);
WorldAction.setDifficulty(world, EnumDifficulty.HARD);
```

### Vérifier la difficulté

```java
boolean peaceful = WorldAction.isPeaceful(world);
boolean easy = WorldAction.isEasy(world);
boolean normal = WorldAction.isNormal(world);
boolean hard = WorldAction.isHard(world);
```

### 💡 Exemple - Difficulté dynamique

```java
public void adjustDifficultyByTime(World world) {
    long time = WorldAction.getTotalWorldTime(world);
    int days = (int)(time / 24000);
    
    if (days < 3) {
        WorldAction.setDifficulty(world, EnumDifficulty.EASY);
    } else if (days < 7) {
        WorldAction.setDifficulty(world, EnumDifficulty.NORMAL);
    } else {
        WorldAction.setDifficulty(world, EnumDifficulty.HARD);
        ChatAction.broadcast("§4La difficulté a augmenté !");
    }
}
```

---

## 🌍 Biomes

### Obtenir des informations

```java
// Obtenir le biome
BiomeGenBase biome = WorldAction.getBiome(world, x, z);

// Nom du biome
String name = WorldAction.getBiomeName(world, x, z);

// Température (0.0 = froid, 2.0 = chaud)
float temp = WorldAction.getBiomeTemperature(world, x, z);

// Humidité (0.0 = sec, 1.0 = humide)
float rainfall = WorldAction.getBiomeRainfall(world, x, z);
```

### 💡 Exemple - Effets selon le biome

```java
public void applyBiomeEffects(EntityPlayer player) {
    World world = player.worldObj;
    int x = (int)player.posX;
    int z = (int)player.posZ;
    
    String biome = WorldAction.getBiomeName(world, x, z);
    float temp = WorldAction.getBiomeTemperature(world, x, z);
    
    // Désert (chaud)
    if (temp > 1.5F) {
        PlayerAction.addPotionEffect(player, Potion.moveSlowdown, 100, 0);
        ChatAction.sendMessage(player, "§eIl fait très chaud...");
    }
    
    // Biomes froids
    if (temp < 0.3F) {
        PlayerAction.addPotionEffect(player, Potion.moveSlowdown, 100, 0);
        ChatAction.sendMessage(player, "§bIl fait très froid...");
    }
    
    // Marais
    if (biome.contains("Swamp")) {
        PlayerAction.addPotionEffect(player, Potion.poison, 100, 0);
    }
}
```

---

## ⚙️ Gamerules

### Contrôler les gamerules

```java
// Obtenir une gamerule
boolean mobSpawning = WorldAction.getGameRule(world, "doMobSpawning");

// Définir une gamerule
WorldAction.setGameRule(world, "keepInventory", "true");
```

### Fonctions prédéfinies

```java
// Cycle jour/nuit
WorldAction.enableDaylightCycle(world);
WorldAction.disableDaylightCycle(world);

// Spawn de mobs
WorldAction.enableMobSpawning(world);
WorldAction.disableMobSpawning(world);

// Propagation du feu
WorldAction.enableFireSpread(world);
WorldAction.disableFireSpread(world);

// Grief des mobs (creeper, enderman, etc.)
WorldAction.enableMobGriefing(world);
WorldAction.disableMobGriefing(world);

// Garder l'inventaire à la mort
WorldAction.keepInventory(world, true);
WorldAction.keepInventory(world, false);
```

### 💡 Exemple - Mode événement

```java
public void startEventMode(World world) {
    // Figer le temps au jour
    WorldAction.setDay(world);
    WorldAction.disableDaylightCycle(world);
    
    // Pas de mobs
    WorldAction.disableMobSpawning(world);
    WorldAction.removeAllEntitiesOfType(world, EntityMob.class);
    
    // Pas de dégâts environnementaux
    WorldAction.disableFireSpread(world);
    WorldAction.disableMobGriefing(world);
    
    // Garder l'inventaire
    WorldAction.keepInventory(world, true);
    
    // Météo claire
    WorldAction.clearWeather(world);
    
    ChatAction.broadcast("§a§lMODE ÉVÉNEMENT ACTIVÉ");
}

public void endEventMode(World world) {
    WorldAction.enableDaylightCycle(world);
    WorldAction.enableMobSpawning(world);
    WorldAction.enableFireSpread(world);
    WorldAction.enableMobGriefing(world);
    WorldAction.keepInventory(world, false);
    
    ChatAction.broadcast("§c§lMODE ÉVÉNEMENT DÉSACTIVÉ");
}
```

---

## 🗺️ Informations du monde

### Informations générales

```java
// Nom du monde
String name = WorldAction.getWorldName(world);

// ID de dimension (0=Overworld, -1=Nether, 1=End)
int dimension = WorldAction.getDimensionId(world);

// Seed du monde
long seed = WorldAction.getSeed(world);

// Random du monde
Random rand = WorldAction.getRandom(world);

// Vérifier si côté client
boolean isClient = WorldAction.isRemote(world);
```

### Point de spawn

```java
// Coordonnées du spawn
ChunkCoordinates spawn = WorldAction.getSpawnPoint(world);
int spawnX = WorldAction.getSpawnX(world);
int spawnY = WorldAction.getSpawnY(world);
int spawnZ = WorldAction.getSpawnZ(world);

// Définir le spawn
WorldAction.setSpawnPoint(world, x, y, z);
```

### Hauteur et ciel

```java
// Bloc le plus haut (solide ou liquide)
int topY = WorldAction.getTopSolidOrLiquidBlock(world, x, z);

// Hauteur maximale
int height = WorldAction.getHeightValue(world, x, z);

// Vérifier si le ciel est visible
boolean seeSky = WorldAction.canBlockSeeSky(world, x, y, z);
```

### Chunks

```java
// Obtenir un chunk
Chunk chunk = WorldAction.getChunk(world, chunkX, chunkZ);

// Vérifier si chargé
boolean loaded = WorldAction.isChunkLoaded(world, chunkX, chunkZ);

// Charger/décharger
WorldAction.loadChunk(world, chunkX, chunkZ);
WorldAction.unloadChunk(world, chunkX, chunkZ);
```

---

## 📚 Exemples complets

### Système de zones protégées

```java
public class ProtectedZone {
    private int x1, y1, z1, x2, y2, z2;
    
    public ProtectedZone(int x1, int y1, int z1, int x2, int y2, int z2) {
        this.x1 = Math.min(x1, x2);
        this.y1 = Math.min(y1, y2);
        this.z1 = Math.min(z1, z2);
        this.x2 = Math.max(x1, x2);
        this.y2 = Math.max(y1, y2);
        this.z2 = Math.max(z1, z2);
    }
    
    public void applyProtection(World world) {
        // Empêcher la météo dans la zone
        if (WorldAction.isRaining(world)) {
            // Vérifier les joueurs dans la zone
            List<EntityPlayer> players = new ArrayList<>();
            for (Object obj : world.playerEntities) {
                EntityPlayer p = (EntityPlayer) obj;
                if (isInZone(p.posX, p.posY, p.posZ)) {
                    players.add(p);
                }
            }
            
            // Effets pour les joueurs dans la zone
            for (EntityPlayer p : players) {
                PlayerAction.extinguish(p); // Ne pas brûler
            }
        }
    }
    
    private boolean isInZone(double x, double y, double z) {
        return x >= x1 && x <= x2 && 
               y >= y1 && y <= y2 && 
               z >= z1 && z <= z2;
    }
}
```

### Cycle de saisons

```java
public class SeasonSystem {
    private static final int SEASON_LENGTH = 168000; // 7 jours réels
    
    public enum Season {
        SPRING, SUMMER, AUTUMN, WINTER
    }
    
    public Season getCurrentSeason(World world) {
        long time = WorldAction.getTotalWorldTime(world);
        int cycle = (int)((time / SEASON_LENGTH) % 4);
        return Season.values()[cycle];
    }
    
    public void applySeasonEffects(World world) {
        Season season = getCurrentSeason(world);
        
        switch (season) {
            case SPRING:
                // Pluie fréquente
                if (WorldAction.getRandom(world).nextInt(100) < 5) {
                    WorldAction.setRaining(world, true);
                    WorldAction.setRainTime(world, 6000);
                }
                break;
                
            case SUMMER:
                // Temps clair et chaud
                WorldAction.clearWeather(world);
                break;
                
            case AUTUMN:
                // Vents et pluies occasionnelles
                if (WorldAction.getRandom(world).nextInt(100) < 3) {
                    WorldAction.setRaining(world, true);
                }
                break;
                
            case WINTER:
                // Tempêtes de neige
                if (WorldAction.getRandom(world).nextInt(100) < 7) {
                    WorldAction.setRaining(world, true);
                    WorldAction.setThundering(world, true);
                }
                break;
        }
    }
}
```

---

## 📚 Voir aussi

- [BlockAction](BlockAction) - Manipulation des blocs
- [EntityAction](EntityAction) - Gestion des entités
- [PlayerAction](PlayerAction) - Actions sur les joueurs

[← Retour au Wiki](Home)