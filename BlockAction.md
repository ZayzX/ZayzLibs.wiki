# BlockAction

Le module **BlockAction** fournit des outils complets pour manipuler les blocs dans Minecraft : placement, suppression, création de formes, patterns, et recherche de blocs.

## 📋 Table des matières

- [Gestion basique](#-gestion-basique)
- [Vérifications](#-vérifications)
- [Zones et remplissage](#-zones-et-remplissage)
- [Formes 3D](#-formes-3d)
- [Patterns](#-patterns)
- [Recherche de blocs](#-recherche-de-blocs)
- [Utilitaires](#-utilitaires)

---

## 🧱 Gestion basique

### Obtenir et placer des blocs

```java
// Obtenir un bloc
Block block = BlockAction.getBlock(world, x, y, z);

// Placer un bloc simple
BlockAction.setBlock(world, x, y, z, Blocks.stone);

// Placer avec metadata
BlockAction.setBlock(world, x, y, z, Blocks.wool, 14); // Laine rouge

// Placer avec flag personnalisé
BlockAction.setBlock(world, x, y, z, Blocks.stone, 0, 3);
```

**Flags courants :**
- `1` : Provoque une mise à jour de bloc
- `2` : Envoie le changement aux clients
- `3` : Les deux (valeur par défaut)

### Supprimer des blocs

```java
// Retirer un bloc (sans drop)
BlockAction.removeBlock(world, x, y, z);

// Casser un bloc (avec/sans drops)
BlockAction.breakBlock(world, x, y, z, true); // Avec drops
BlockAction.breakBlock(world, x, y, z, false); // Sans drops
```

### Metadata

```java
// Obtenir la metadata
int meta = BlockAction.getMetadata(world, x, y, z);

// Définir la metadata
BlockAction.setMetadata(world, x, y, z, 5);
```

### 💡 Exemple - Placement progressif

```java
public void buildTower(World world, int x, int y, int z, int height) {
    for (int i = 0; i < height; i++) {
        BlockAction.setBlock(world, x, y + i, z, Blocks.stone_brick);
        
        // Particules à chaque étage
        ParticleAction.spawnParticle(world, "smoke", 
            x + 0.5, y + i + 0.5, z + 0.5, 5, 0.2, 0.2, 0.2);
    }
}
```

---

## ✅ Vérifications

### États des blocs

```java
// Vérifier si c'est de l'air
boolean air = BlockAction.isAir(world, x, y, z);

// Vérifier si c'est solide/opaque
boolean solid = BlockAction.isSolid(world, x, y, z);

// Vérifier si remplaçable (herbe, neige, etc.)
boolean replaceable = BlockAction.isReplaceable(world, x, y, z);

// Vérifier si le ciel est visible
boolean canSeeSky = BlockAction.canSeeSky(world, x, y, z);
```

### Lumière

```java
// Niveau de lumière total (soleil + blocs)
int light = BlockAction.getLightLevel(world, x, y, z);

// Lumière émise par le bloc
int emission = BlockAction.getLightEmission(world, x, y, z);
```

### Tile Entities

```java
// Obtenir une tile entity (coffre, four, etc.)
TileEntity tile = BlockAction.getTileEntity(world, x, y, z);

// Vérifier la présence
boolean hasTile = BlockAction.hasTileEntity(world, x, y, z);

// Retirer une tile entity
BlockAction.removeTileEntity(world, x, y, z);
```

### 💡 Exemple - Trouver un endroit sûr

```java
public boolean isSafeSpot(World world, int x, int y, int z) {
    // Sol solide
    if (!BlockAction.isSolid(world, x, y - 1, z)) {
        return false;
    }
    
    // Espace libre (2 blocs de hauteur)
    if (!BlockAction.isAir(world, x, y, z) || 
        !BlockAction.isAir(world, x, y + 1, z)) {
        return false;
    }
    
    // Assez de lumière
    if (BlockAction.getLightLevel(world, x, y, z) < 8) {
        return false;
    }
    
    return true;
}
```

---

## 📦 Zones et remplissage

### Remplir une zone

```java
// Remplir avec un bloc
BlockAction.fillArea(world, x1, y1, z1, x2, y2, z2, Blocks.stone);

// Remplir avec metadata
BlockAction.fillArea(world, x1, y1, z1, x2, y2, z2, Blocks.wool, 5);

// Vider une zone (air)
BlockAction.clearArea(world, x1, y1, z1, x2, y2, z2);

// Remplacer un type de bloc par un autre
BlockAction.replaceArea(world, x1, y1, z1, x2, y2, z2, 
    Blocks.stone, Blocks.gold_block);
```

### Cube creux

```java
// Créer un cube creux (murs uniquement)
BlockAction.createHollowCube(world, x1, y1, z1, x2, y2, z2, Blocks.glass);
```

### Mur

```java
// Créer un mur plat
BlockAction.createWall(world, x1, y1, z1, x2, y2, z2, Blocks.cobblestone);
```

### 💡 Exemple - Arène de combat

```java
public void createArena(World world, int centerX, int centerY, int centerZ) {
    int size = 20;
    int height = 5;
    
    // Sol
    BlockAction.fillArea(world, 
        centerX - size, centerY - 1, centerZ - size,
        centerX + size, centerY - 1, centerZ + size,
        Blocks.stone);
    
    // Murs
    BlockAction.createHollowCube(world,
        centerX - size, centerY, centerZ - size,
        centerX + size, centerY + height, centerZ + size,
        Blocks.bedrock);
    
    // Vider l'intérieur
    BlockAction.clearArea(world,
        centerX - size + 1, centerY, centerZ - size + 1,
        centerX + size - 1, centerY + height - 1, centerZ + size - 1);
}
```

---

## 🔮 Formes 3D

### Sphère

```java
// Sphère pleine
BlockAction.createSphere(world, centerX, centerY, centerZ, radius, Blocks.stone);

// Sphère creuse (coquille)
BlockAction.createHollowSphere(world, centerX, centerY, centerZ, radius, Blocks.glass);
```

### Cylindre

```java
// Cylindre vertical
BlockAction.createCylinder(world, centerX, baseY, centerZ, radius, height, 
    Blocks.quartz_block);
```

### Pyramide

```java
// Pyramide carrée
BlockAction.createPyramid(world, baseX, baseY, baseZ, size, Blocks.sandstone);
```

### Cercle

```java
// Cercle plat (disque)
BlockAction.createCircle(world, centerX, y, centerZ, radius, Blocks.gold_block);
```

### 💡 Exemple - Monument mystique

```java
public void createMonument(World world, int x, int y, int z) {
    // Base circulaire
    BlockAction.createCircle(world, x, y, z, 10, Blocks.obsidian);
    
    // Piliers aux 4 coins
    int[] offsets = {-7, 7};
    for (int ox : offsets) {
        for (int oz : offsets) {
            BlockAction.createCylinder(world, x + ox, y + 1, z + oz, 
                1, 10, Blocks.quartz_block);
        }
    }
    
    // Sphère au centre
    BlockAction.createHollowSphere(world, x, y + 15, z, 5, Blocks.glowstone);
}
```

---

## 🎨 Patterns

### Damier

```java
// Créer un motif en damier avec deux blocs
BlockAction.createCheckerboard(world, x1, y, z1, x2, z2, 
    Blocks.quartz_block, Blocks.obsidian);
```

### Rayures

```java
// Créer des rayures horizontales
BlockAction.createStripes(world, x1, y1, z1, x2, y2, z2,
    Blocks.stone, Blocks.stone_brick, 2); // Largeur: 2 blocs
```

### 💡 Exemple - Sol décoratif

```java
public void createDecorativeFloor(World world, int x, int z, int size) {
    // Damier central
    BlockAction.createCheckerboard(world, 
        x - size, 64, z - size,
        x + size, z + size,
        Blocks.quartz_block, Blocks.coal_block);
    
    // Bordure avec rayures
    BlockAction.createStripes(world,
        x - size - 2, 64, z - size - 2,
        x + size + 2, 64, z + size + 2,
        Blocks.gold_block, Blocks.lapis_block, 1);
}
```

---

## 🔍 Recherche de blocs

### Trouver des blocs

```java
// Tous les blocs dans un rayon (sphérique)
List<BlockAction.BlockPos> blocks = BlockAction.getBlocksInRadius(world, 
    centerX, centerY, centerZ, radius);

// Trouver un type de bloc dans une zone
List<BlockAction.BlockPos> diamonds = BlockAction.findBlocksInArea(world,
    x1, y1, z1, x2, y2, z2, Blocks.diamond_ore);

// Compter les blocs d'un type
int count = BlockAction.countBlocksInArea(world, 
    x1, y1, z1, x2, y2, z2, Blocks.gold_ore);
```

### Utiliser BlockPos

```java
for (BlockAction.BlockPos pos : blocks) {
    int x = pos.x;
    int y = pos.y;
    int z = pos.z;
    
    // Faire quelque chose avec la position
    BlockAction.setBlock(world, x, y, z, Blocks.air);
}
```

### 💡 Exemple - Détecteur de minerais

```java
public void scanForOres(World world, EntityPlayer player, int radius) {
    int px = (int)player.posX;
    int py = (int)player.posY;
    int pz = (int)player.posZ;
    
    Block[] ores = {
        Blocks.diamond_ore, Blocks.gold_ore, 
        Blocks.iron_ore, Blocks.coal_ore
    };
    
    ChatAction.sendHeader(player, "MINERAIS DÉTECTÉS");
    
    for (Block ore : ores) {
        int count = BlockAction.countBlocksInArea(world,
            px - radius, py - radius, pz - radius,
            px + radius, py + radius, pz + radius,
            ore);
        
        if (count > 0) {
            String oreName = ore.getLocalizedName();
            ChatAction.sendMessage(player, 
                ChatAction.gold(oreName + ": ") + 
                ChatAction.green(count + " blocs"));
        }
    }
}
```

---

## 🔧 Utilitaires

### Mise à jour et notifications

```java
// Forcer la mise à jour d'un bloc
BlockAction.updateBlock(world, x, y, z);

// Notifier les blocs voisins d'un changement
BlockAction.notifyNeighbors(world, x, y, z);
```

### Hauteur du terrain

```java
// Obtenir la hauteur du bloc supérieur solide/liquide
int topY = BlockAction.getTopBlock(world, x, z);

// Obtenir la hauteur maximale
int height = BlockAction.getHeightValue(world, x, z);
```

### 💡 Exemple - Téléportation de surface

```java
public void teleportToSurface(EntityPlayer player, int x, int z) {
    int y = BlockAction.getTopBlock(player.worldObj, x, z);
    
    // Vérifier que c'est sûr
    if (BlockAction.isAir(player.worldObj, x, y, z) &&
        BlockAction.isAir(player.worldObj, x, y + 1, z)) {
        
        PlayerAction.teleport(player, x + 0.5, y, z + 0.5);
        ChatAction.sendSuccess(player, "Téléportation à la surface !");
    } else {
        ChatAction.sendError(player, "Emplacement dangereux !");
    }
}
```

---

## 📚 Exemples complets

### Générateur de labyrinthe

```java
public class MazeGenerator {
    
    public void generateMaze(World world, int startX, int startY, int startZ, 
                            int width, int height) {
        Random rand = new Random();
        
        // Murs extérieurs
        BlockAction.createHollowCube(world,
            startX, startY, startZ,
            startX + width, startY + 5, startZ + height,
            Blocks.bedrock);
        
        // Sol
        BlockAction.fillArea(world,
            startX, startY - 1, startZ,
            startX + width, startY - 1, startZ + height,
            Blocks.stone);
        
        // Murs intérieurs aléatoires
        for (int x = startX + 2; x < startX + width - 2; x += 3) {
            for (int z = startZ + 2; z < startZ + height - 2; z += 3) {
                if (rand.nextBoolean()) {
                    BlockAction.createWall(world,
                        x, startY, z,
                        x, startY + 3, z + 2,
                        Blocks.mossy_cobblestone);
                }
            }
        }
    }
}
```

### Système de régénération de zone

```java
public class ZoneRestorer {
    private Map<String, List<BlockData>> savedZones = new HashMap<>();
    
    public void saveZone(World world, String name, 
                        int x1, int y1, int z1, int x2, int y2, int z2) {
        List<BlockData> blocks = new ArrayList<>();
        
        int minX = Math.min(x1, x2);
        int minY = Math.min(y1, y2);
        int minZ = Math.min(z1, z2);
        int maxX = Math.max(x1, x2);
        int maxY = Math.max(y1, y2);
        int maxZ = Math.max(z1, z2);
        
        for (int x = minX; x <= maxX; x++) {
            for (int y = minY; y <= maxY; y++) {
                for (int z = minZ; z <= maxZ; z++) {
                    Block block = BlockAction.getBlock(world, x, y, z);
                    int meta = BlockAction.getMetadata(world, x, y, z);
                    blocks.add(new BlockData(x, y, z, block, meta));
                }
            }
        }
        
        savedZones.put(name, blocks);
        ChatAction.logInfo("Zone '" + name + "' sauvegardée: " + 
                          blocks.size() + " blocs");
    }
    
    public void restoreZone(World world, String name) {
        List<BlockData> blocks = savedZones.get(name);
        
        if (blocks == null) {
            ChatAction.logError("Zone '" + name + "' introuvable");
            return;
        }
        
        for (BlockData data : blocks) {
            BlockAction.setBlock(world, data.x, data.y, data.z, 
                               data.block, data.meta);
        }
        
        ChatAction.logInfo("Zone '" + name + "' restaurée");
    }
    
    private class BlockData {
        int x, y, z, meta;
        Block block;
        
        BlockData(int x, int y, int z, Block block, int meta) {
            this.x = x;
            this.y = y;
            this.z = z;
            this.block = block;
            this.meta = meta;
        }
    }
}
```

---

## 📚 Voir aussi

- [WorldAction](WorldAction) - Manipulation du monde
- [MathAction](MathAction) - Pour les calculs de formes
- [ParticleAction](ParticleAction) - Effets visuels sur les blocs

[← Retour au Wiki](Home)