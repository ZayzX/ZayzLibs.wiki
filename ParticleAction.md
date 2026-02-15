# ParticleAction

Le module **ParticleAction** fournit des outils pour créer des effets de particules dans Minecraft : spawn simple, formes géométriques, effets spéciaux, et traînées.

## 📋 Table des matières

- [Spawn basique](#-spawn-basique)
- [Formes géométriques](#-formes-géométriques)
- [Effets spéciaux](#-effets-spéciaux)
- [Traînées](#-traînées)
- [Types de particules](#-types-de-particules)

---

## ✨ Spawn basique

### Spawner des particules

```java
// Particule simple
ParticleAction.spawnParticle(world, "flame", x, y, z);

// Avec vélocité
ParticleAction.spawnParticle(world, "flame", x, y, z, velX, velY, velZ);

// Plusieurs particules
ParticleAction.spawnParticles(world, "smoke", x, y, z, 10);

// Avec vélocité
ParticleAction.spawnParticlesWithVelocity(world, "flame", x, y, z, 20, 0, 0.5, 0);

// Particules aléatoires dans une zone
ParticleAction.spawnRandomParticles(world, "portal", x, y, z, 50, spread);
```

**Paramètres :**
- `world` - Le monde
- `particleName` - Nom de la particule (voir liste complète en bas)
- `x, y, z` - Position
- `velX, velY, velZ` - Vélocité (vitesse et direction)
- `count` - Nombre de particules
- `spread` - Dispersion aléatoire

### 💡 Exemple - Effet de niveau up

```java
public void levelUpEffect(EntityPlayer player) {
    double x = player.posX;
    double y = player.posY + 1;
    double z = player.posZ;
    
    // Explosion de particules
    ParticleAction.spawnRandomParticles(player.worldObj, "happyVillager", 
        x, y, z, 30, 1.5);
    
    ParticleAction.spawnParticlesWithVelocity(player.worldObj, "fireworksSpark", 
        x, y, z, 20, 0, 0.3, 0);
    
    // Son
    SoundAction.playSound(player, "random.levelup", 1.0F, 1.0F);
}
```

---

## 🔷 Formes géométriques

### Ligne

```java
// Ligne entre deux points
ParticleAction.spawnParticleLine(world, "flame", 
    x1, y1, z1,  // Point de départ
    x2, y2, z2,  // Point d'arrivée
    density      // Densité (particules par bloc)
);
```

### Cercle

```java
// Cercle horizontal
ParticleAction.spawnParticleCircle(world, "portal", 
    centerX, centerY, centerZ,  // Centre
    radius,                      // Rayon
    particles                    // Nombre de particules
);
```

### Sphère

```java
// Sphère remplie aléatoirement
ParticleAction.spawnParticleSphere(world, "enchantmenttable", 
    centerX, centerY, centerZ,  // Centre
    radius,                      // Rayon
    particles                    // Nombre de particules
);
```

### Spirale

```java
// Spirale ascendante
ParticleAction.spawnParticleSpiral(world, "flame", 
    centerX, baseY, centerZ,    // Position de base
    radius,                      // Rayon
    height,                      // Hauteur totale
    rotations,                   // Nombre de tours
    particlesPerRotation         // Particules par tour
);
```

### Hélice (double spirale)

```java
// Hélice ADN
ParticleAction.spawnParticleHelix(world, "magicCrit", 
    centerX, baseY, centerZ,    // Position de base
    radius,                      // Rayon
    height,                      // Hauteur
    helixes,                     // Nombre d'hélices (2 pour ADN)
    particlesPerHelix            // Particules par hélice
);
```

### 💡 Exemple - Marqueur de position

```java
public void markLocation(World world, int x, int y, int z) {
    // Cercle au sol
    ParticleAction.spawnParticleCircle(world, "reddust", 
        x + 0.5, y + 0.1, z + 0.5, 2.0, 32);
    
    // Pilier de lumière
    ParticleAction.spawnParticleLine(world, "fireworksSpark", 
        x + 0.5, y, z + 0.5, 
        x + 0.5, y + 10, z + 0.5, 
        3.0);
}
```

### 💡 Exemple - Portail magique

```java
public void createMagicPortal(World world, double x, double y, double z) {
    // Cercles concentriques
    ParticleAction.spawnParticleCircle(world, "portal", 
        x, y, z, 2.0, 40);
    ParticleAction.spawnParticleCircle(world, "enchantmenttable", 
        x, y, z, 2.5, 50);
    
    // Spirale montante
    ParticleAction.spawnParticleSpiral(world, "magicCrit", 
        x, y, z, 2.0, 5.0, 3, 20);
    
    // Centre brillant
    ParticleAction.spawnRandomParticles(world, "fireworksSpark", 
        x, y + 2, z, 10, 0.5);
}
```

---

## 🎆 Effets spéciaux

### Effets prédéfinis

```java
// Explosion (flammes + fumée)
ParticleAction.spawnExplosion(world, x, y, z, particles);

// Effet de portail
ParticleAction.spawnPortalEffect(world, x, y, z, particles);

// Effet magique
ParticleAction.spawnMagicEffect(world, x, y, z, particles);

// Effet d'enchantement
ParticleAction.spawnEnchantEffect(world, x, y, z, particles);

// Effet de soin (cœurs verts)
ParticleAction.spawnHealEffect(world, x, y, z, particles);

// Effet d'amour (cœurs rouges)
ParticleAction.spawnLoveEffect(world, x, y, z, particles);

// Effet de colère (nuage rouge)
ParticleAction.spawnAngryEffect(world, x, y, z, particles);
```

### 💡 Exemple - Station de soin

```java
public void healingStation(EntityPlayer player) {
    double x = player.posX;
    double y = player.posY + 1;
    double z = player.posZ;
    
    // Soigner le joueur
    PlayerAction.addHealth(player, 2.0F);
    
    // Effet visuel
    ParticleAction.spawnHealEffect(player.worldObj, x, y, z, 15);
    
    // Cercle de particules au sol
    ParticleAction.spawnParticleCircle(player.worldObj, "happyVillager", 
        x, player.posY, z, 1.5, 20);
    
    SoundAction.playSound(player, "random.orb", 1.0F, 1.5F);
}
```

### 💡 Exemple - Explosion magique

```java
public void magicExplosion(World world, double x, double y, double z) {
    // Explosion visuelle
    ParticleAction.spawnExplosion(world, x, y, z, 50);
    
    // Onde de choc (cercles qui s'agrandissent)
    for (int r = 1; r <= 5; r++) {
        double radius = r * 2.0;
        ParticleAction.spawnParticleCircle(world, "magicCrit", 
            x, y, z, radius, (int)(radius * 10));
    }
    
    // Sphère de particules
    ParticleAction.spawnParticleSphere(world, "portal", 
        x, y, z, 3.0, 100);
    
    SoundAction.playSound(world, x, y, z, "random.explode", 4.0F, 0.8F);
}
```

---

## 🌟 Traînées

### Traînées basiques

```java
// Traînée générique entre deux positions
ParticleAction.spawnTrail(world, "flame", 
    currentX, currentY, currentZ,  // Position actuelle
    lastX, lastY, lastZ,           // Position précédente
    density                         // Densité
);

// Traînée de feu
ParticleAction.spawnFireTrail(world, 
    currentX, currentY, currentZ, 
    lastX, lastY, lastZ);

// Traînée magique
ParticleAction.spawnMagicTrail(world, 
    currentX, currentY, currentZ, 
    lastX, lastY, lastZ);
```

### 💡 Exemple - Projectile avec traînée

```java
public class MagicProjectile {
    private double lastX, lastY, lastZ;
    
    public void update(World world, double x, double y, double z) {
        // Créer la traînée
        if (lastX != 0 || lastY != 0 || lastZ != 0) {
            ParticleAction.spawnMagicTrail(world, x, y, z, lastX, lastY, lastZ);
        }
        
        // Sauvegarder la position
        lastX = x;
        lastY = y;
        lastZ = z;
        
        // Particules autour du projectile
        ParticleAction.spawnRandomParticles(world, "magicCrit", 
            x, y, z, 3, 0.3);
    }
}
```

### 💡 Exemple - Dash avec effet

```java
public void dashEffect(EntityPlayer player, double targetX, double targetZ) {
    double startX = player.posX;
    double startY = player.posY;
    double startZ = player.posZ;
    
    // Téléporter le joueur
    PlayerAction.teleport(player, targetX, player.posY, targetZ);
    
    // Traînée de particules
    ParticleAction.spawnFireTrail(player.worldObj, 
        targetX, startY, targetZ, 
        startX, startY, startZ);
    
    // Effet à l'arrivée
    ParticleAction.spawnExplosion(player.worldObj, 
        targetX, startY, targetZ, 20);
}
```

---

## 🎨 Types de particules

### Feu et fumée

```java
ParticleAction.FLAME          // "flame" - Flamme
ParticleAction.SMOKE          // "smoke" - Fumée
ParticleAction.LARGE_SMOKE    // "largesmoke" - Grosse fumée
ParticleAction.LAVA           // "lava" - Lave
ParticleAction.FIREWORKS_SPARK // "fireworksSpark" - Étincelle feu d'artifice
```

### Magie et enchantements

```java
ParticleAction.PORTAL         // "portal" - Portail
ParticleAction.ENCHANT        // "enchantmenttable" - Table enchantement
ParticleAction.CRIT           // "crit" - Coup critique
ParticleAction.MAGIC_CRIT     // "magicCrit" - Coup critique magique
ParticleAction.REDDUST        // "reddust" - Poussière rouge
```

### Émotions

```java
ParticleAction.HEART          // "heart" - Cœur
ParticleAction.ANGRY_VILLAGER // "angryVillager" - Villageois en colère
ParticleAction.HAPPY_VILLAGER // "happyVillager" - Villageois content
```

### Eau

```java
ParticleAction.SPLASH         // "splash" - Éclaboussure
ParticleAction.WATER_WAKE     // "wake" - Sillage dans l'eau
ParticleAction.BUBBLE         // "bubble" - Bulle
ParticleAction.SUSPEND        // "suspend" - Suspension eau
ParticleAction.DEPTH_SUSPEND  // "depthsuspend" - Suspension profonde
```

### Divers

```java
ParticleAction.CLOUD          // "cloud" - Nuage
ParticleAction.NOTE           // "note" - Note de musique
ParticleAction.TOWN_AURA      // "townaura" - Aura mystique
ParticleAction.SNOWBALL_POOF  // "snowballpoof" - Boule de neige
ParticleAction.SNOW_SHOVEL    // "snowshovel" - Pelle à neige
ParticleAction.SLIME          // "slime" - Slime
ParticleAction.FOOTSTEP       // "footstep" - Pas
ParticleAction.EXPLODE        // "explode" - Explosion
ParticleAction.HUGE_EXPLOSION // "hugeexplosion" - Énorme explosion
```

### 💡 Exemple - Utilisation des constantes

```java
// Utiliser les constantes pour éviter les erreurs de frappe
ParticleAction.spawnParticle(world, ParticleAction.FLAME, x, y, z);
ParticleAction.spawnParticles(world, ParticleAction.PORTAL, x, y, z, 10);
ParticleAction.spawnRandomParticles(world, ParticleAction.MAGIC_CRIT, x, y, z, 20, 1.0);
```

---

## 📚 Exemples complets

### Système d'auras

```java
public class AuraSystem {
    
    public void fireAura(EntityPlayer player) {
        double x = player.posX;
        double y = player.posY + 1;
        double z = player.posZ;
        
        // Cercle de flammes
        ParticleAction.spawnParticleCircle(player.worldObj, ParticleAction.FLAME, 
            x, y, z, 1.5, 16);
        
        // Particules montantes
        ParticleAction.spawnRandomParticles(player.worldObj, ParticleAction.FLAME, 
            x, y, z, 5, 0.8);
    }
    
    public void magicAura(EntityPlayer player) {
        double x = player.posX;
        double y = player.posY + 1;
        double z = player.posZ;
        
        // Double hélice
        ParticleAction.spawnParticleHelix(player.worldObj, ParticleAction.MAGIC_CRIT, 
            x, player.posY, z, 1.0, 2.0, 2, 30);
        
        // Particules orbitales
        ParticleAction.spawnParticleCircle(player.worldObj, ParticleAction.ENCHANT, 
            x, y, z, 2.0, 24);
    }
    
    public void holyAura(EntityPlayer player) {
        double x = player.posX;
        double y = player.posY + 2;
        double z = player.posZ;
        
        // Pilier de lumière
        ParticleAction.spawnParticleLine(player.worldObj, ParticleAction.FIREWORKS_SPARK, 
            x, player.posY, z, x, y + 3, z, 5.0);
        
        // Cercle au sol
        ParticleAction.spawnParticleCircle(player.worldObj, ParticleAction.HAPPY_VILLAGER, 
            x, player.posY + 0.1, z, 2.5, 40);
    }
}
```

### Système de compétences visuelles

```java
public class SkillEffects {
    
    public void fireballLaunch(World world, double x, double y, double z, 
                              double targetX, double targetY, double targetZ) {
        // Ligne de particules vers la cible
        ParticleAction.spawnParticleLine(world, ParticleAction.FLAME, 
            x, y, z, targetX, targetY, targetZ, 2.0);
        
        // Explosion à l'impact
        ParticleAction.spawnExplosion(world, targetX, targetY, targetZ, 30);
        
        // Sphère de flammes
        ParticleAction.spawnParticleSphere(world, ParticleAction.FLAME, 
            targetX, targetY, targetZ, 2.0, 50);
    }
    
    public void lightningStrike(World world, double x, double y, double z) {
        // Pilier de particules
        ParticleAction.spawnParticleLine(world, ParticleAction.FIREWORKS_SPARK, 
            x, y + 20, z, x, y, z, 10.0);
        
        // Explosion au sol
        ParticleAction.spawnExplosion(world, x, y, z, 40);
        
        // Cercles d'onde de choc
        for (int i = 1; i <= 3; i++) {
            ParticleAction.spawnParticleCircle(world, ParticleAction.CLOUD, 
                x, y, z, i * 2.0, i * 20);
        }
        
        // Foudre réelle
        WorldAction.strikeLightning(world, x, y, z);
    }
    
    public void teleportEffect(World world, double fromX, double fromY, double fromZ, 
                              double toX, double toY, double toZ) {
        // Effet au départ
        ParticleAction.spawnParticleSphere(world, ParticleAction.PORTAL, 
            fromX, fromY + 1, fromZ, 1.0, 30);
        ParticleAction.spawnPortalEffect(world, fromX, fromY + 1, fromZ, 20);
        
        // Effet à l'arrivée
        ParticleAction.spawnParticleSphere(world, ParticleAction.PORTAL, 
            toX, toY + 1, toZ, 1.0, 30);
        ParticleAction.spawnPortalEffect(world, toX, toY + 1, toZ, 20);
        
        SoundAction.playSound(world, toX, toY, toZ, "mob.endermen.portal", 1.0F, 1.0F);
    }
}
```

---

## 💡 Astuces

### Performance

```java
// Éviter de spawner trop de particules (lag)
// Maximum recommandé : 50-100 particules par tick

// Bon
ParticleAction.spawnParticles(world, "flame", x, y, z, 20);

// Mauvais (peut lag)
ParticleAction.spawnParticles(world, "flame", x, y, z, 500);
```

### Combinaisons

```java
// Combiner plusieurs types pour des effets riches
public void epicEffect(World world, double x, double y, double z) {
    ParticleAction.spawnExplosion(world, x, y, z, 30);
    ParticleAction.spawnParticleSphere(world, "portal", x, y, z, 2.0, 40);
    ParticleAction.spawnParticleCircle(world, "magicCrit", x, y, z, 3.0, 50);
}
```

---

## 📚 Voir aussi

- [EntityAction](EntityAction) - Pour particules autour des entités
- [WorldAction](WorldAction) - Effets dans le monde
- [SoundAction](SoundAction) - Sons avec les particules

[← Retour au Wiki](Home)