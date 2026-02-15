# EntityAction

Le module **EntityAction** fournit des outils complets pour manipuler toutes les entités dans Minecraft : spawn, suppression, téléportation, mouvement, santé, effets, et bien plus.

## 📋 Table des matières

- [Spawn et suppression](#-spawn-et-suppression)
- [Recherche d'entités](#-recherche-dentités)
- [Téléportation](#-téléportation)
- [Mouvement](#-mouvement)
- [Santé et dégâts](#-santé-et-dégâts)
- [Effets et propriétés](#-effets-et-propriétés)
- [IA et comportement](#-ia-et-comportement)
- [Effets de zone](#-effets-de-zone)

---

## 🐣 Spawn et suppression

### Spawn d'entités

```java
// Spawn simple
Entity entity = EntityAction.spawnEntity(world, "Zombie", x, y, z);

// Spawn avec rotation
Entity entity = EntityAction.spawnEntityWithRotation(world, "Skeleton", 
    x, y, z, yaw, pitch);
```

**Noms d'entités courants :** `Zombie`, `Skeleton`, `Creeper`, `Spider`, `Enderman`, `Cow`, `Pig`, `Sheep`, `Villager`, `Wolf`, `Slime`, etc.

### Suppression

```java
// Supprimer une entité
EntityAction.removeEntity(entity);

// Tuer une entité vivante
EntityAction.killEntity(livingEntity);

// Supprimer toutes les entités d'un type
EntityAction.removeAllEntitiesOfType(world, EntityZombie.class);
```

### 💡 Exemple - Spawn de vague de monstres

```java
public void spawnMonsterWave(World world, double x, double y, double z, int count) {
    String[] monsters = {"Zombie", "Skeleton", "Creeper", "Spider"};
    Random rand = new Random();
    
    for (int i = 0; i < count; i++) {
        String monster = monsters[rand.nextInt(monsters.length)];
        double[] point = MathAction.randomPointInCircle(rand, 10.0);
        
        EntityAction.spawnEntity(world, monster, 
            x + point[0], y, z + point[1]);
    }
}
```

---

## 🔍 Recherche d'entités

### Trouver des entités

```java
// Entité la plus proche d'un type
Entity nearest = EntityAction.getNearestEntity(world, x, y, z, 
    range, EntityZombie.class);

// Toutes les entités dans un rayon
List<Entity> entities = EntityAction.getEntitiesInRange(world, x, y, z, range);

// Entités d'un type spécifique dans un rayon
List<EntityZombie> zombies = EntityAction.getEntitiesOfTypeInRange(world, 
    x, y, z, range, EntityZombie.class);

// Joueur le plus proche
EntityPlayer player = EntityAction.getNearestPlayer(entity, range);

// Compter les entités d'un type
int zombieCount = EntityAction.countEntitiesOfType(world, EntityZombie.class);
```

### 💡 Exemple - Système d'alerte

```java
public void alertNearbyMobs(World world, double x, double y, double z, 
                           EntityPlayer target) {
    List<EntityMob> mobs = EntityAction.getEntitiesOfTypeInRange(world, 
        x, y, z, 20.0, EntityMob.class);
    
    for (EntityMob mob : mobs) {
        EntityAction.setAttackTarget((EntityLiving)mob, target);
        ChatAction.sendWarning(target, "Un monstre vous a repéré !");
    }
}
```

---

## 📍 Téléportation

### Types de téléportation

```java
// Téléportation simple
EntityAction.teleport(entity, x, y, z);

// Téléportation avec rotation
EntityAction.teleportWithRotation(entity, x, y, z, yaw, pitch);

// Téléporter vers une autre entité
EntityAction.teleportToEntity(entity, target);

// Téléportation aléatoire dans un rayon
EntityAction.randomTeleport(entity, 10.0);

// Téléportation sécurisée (surface solide)
EntityAction.safeTeleport(entity, x, z);
```

### 💡 Exemple - Téléportation d'enderman

```java
public void endermanTeleport(EntityEnderman enderman) {
    // Téléportation aléatoire si attaqué
    if (enderman.isAngry()) {
        EntityAction.randomTeleport(enderman, 16.0);
        
        // Particules
        ParticleAction.spawnParticle(enderman.worldObj, "portal",
            enderman.posX, enderman.posY, enderman.posZ, 
            20, 0.5, 1.0, 0.5);
    }
}
```

---

## 🚀 Mouvement

### Vélocité

```java
// Appliquer une vélocité (s'ajoute)
EntityAction.applyVelocity(entity, 0, 1.0, 0);

// Définir la vélocité (remplace)
EntityAction.setVelocity(entity, 0.5, 0, 0);

// Arrêter le mouvement
EntityAction.stopMotion(entity);
```

### Propulsions

```java
// Faire sauter
EntityAction.jump(livingEntity, 0.8F);

// Lancer dans la direction du regard
EntityAction.launchInLookDirection(entity, 2.0);

// Propulser vers le haut
EntityAction.launchUpward(entity, 1.5);
```

### Attraction et répulsion

```java
// Repousser depuis un point
EntityAction.pushAwayFrom(entity, x, y, z, strength);

// Attirer vers un point
EntityAction.pullTowards(entity, x, y, z, strength);
```

### Orbite

```java
// Faire orbiter autour d'un point
EntityAction.orbit(entity, centerX, centerZ, radius, speed);
```

### 💡 Exemple - Trou noir gravitationnel

```java
public void createBlackHole(World world, double x, double y, double z) {
    List<Entity> entities = EntityAction.getEntitiesInRange(world, 
        x, y, z, 20.0);
    
    for (Entity entity : entities) {
        double distance = EntityAction.getDistanceToPoint(entity, x, y, z);
        double strength = 1.0 / (distance + 1); // Plus fort proche du centre
        
        EntityAction.pullTowards(entity, x, y, z, strength);
    }
}
```

---

## ❤️ Santé et dégâts

### Santé

```java
// Obtenir la santé
float health = EntityAction.getHealth(livingEntity);
float maxHealth = EntityAction.getMaxHealth(livingEntity);

// Définir la santé
EntityAction.setHealth(livingEntity, 20.0F);
EntityAction.setMaxHealth(livingEntity, 40.0F);

// Soigner
EntityAction.heal(livingEntity, 5.0F);
EntityAction.fullHeal(livingEntity);
```

### Dégâts

```java
// Infliger des dégâts
EntityAction.damage(livingEntity, 5.0F);

// Dégâts avec source
EntityAction.damageWithSource(livingEntity, DamageSource.magic, 5.0F);

// Tuer instantanément
EntityAction.killEntity(livingEntity);
```

### Feu

```java
// Enflammer
EntityAction.setFire(entity, 10); // 10 secondes

// Éteindre
EntityAction.extinguish(entity);

// Vérifier
boolean burning = EntityAction.isBurning(entity);
```

### Invulnérabilité

```java
// Rendre invulnérable
EntityAction.setInvulnerable(entity, true);

// Vérifier l'invulnérabilité
boolean invulnerable = EntityAction.isInvulnerable(entity);
```

---

## 🧪 Effets et propriétés

### Effets de potion

```java
// Ajouter un effet
EntityAction.addPotionEffect(livingEntity, Potion.moveSpeed, 200, 1);

// Retirer un effet
EntityAction.removePotionEffect(livingEntity, Potion.moveSpeed);

// Retirer tous les effets
EntityAction.clearAllPotionEffects(livingEntity);
```

### Propriétés physiques

```java
// Gravité
EntityAction.setNoGravity(entity, true);

// Invisibilité
EntityAction.setInvisible(entity, true);
boolean invisible = EntityAction.isInvisible(entity);

// Taille
float width = EntityAction.getWidth(entity);
float height = EntityAction.getHeight(entity);
EntityAction.setWidth(entity, 2.0F);
EntityAction.setHeight(entity, 3.0F);

// Nom personnalisé
EntityAction.setCustomName(entity, "Boss Final");
EntityAction.setAlwaysRenderNameTag(entity, true);
```

### 💡 Exemple - Boss avec effets

```java
public void createBoss(World world, double x, double y, double z) {
    Entity boss = EntityAction.spawnEntity(world, "Giant", x, y, z);
    EntityLivingBase living = (EntityLivingBase) boss;
    
    // Statistiques
    EntityAction.setMaxHealth(living, 500.0F);
    EntityAction.fullHeal(living);
    
    // Effets
    EntityAction.addPotionEffect(living, Potion.moveSpeed, 999999, 1);
    EntityAction.addPotionEffect(living, Potion.resistance, 999999, 2);
    
    // Apparence
    EntityAction.setCustomName(boss, "§4§lBOSS FINAL");
    EntityAction.setAlwaysRenderNameTag(boss, true);
    EntityAction.setNoGravity(boss, true);
}
```

---

## 🤖 IA et comportement

### Gestion de l'IA

```java
// Effacer toute l'IA
EntityAction.clearAI(livingEntity);

// Définir une cible
EntityAction.setAttackTarget(livingEntity, target);

// Obtenir la cible actuelle
EntityLivingBase target = EntityAction.getAttackTarget(livingEntity);

// Faire fuir
EntityAction.flee(livingEntity, threat, speed);
```

### Rotation

```java
// Faire regarder un point
EntityAction.faceLocation(entity, x, y, z);

// Faire regarder une entité
EntityAction.faceEntity(entity, target);
```

### 💡 Exemple - Gardien passif

```java
public void createGuardian(World world, double x, double y, double z, 
                          EntityPlayer owner) {
    Entity guardian = EntityAction.spawnEntity(world, "IronGolem", x, y, z);
    EntityLiving living = (EntityLiving) guardian;
    
    // Suivre le propriétaire
    EntityPlayer nearestEnemy = EntityAction.getNearestPlayer(guardian, 10.0);
    
    if (nearestEnemy != null && nearestEnemy != owner) {
        EntityAction.setAttackTarget(living, nearestEnemy);
        EntityAction.faceEntity(guardian, nearestEnemy);
    } else {
        // Suivre le propriétaire
        if (EntityAction.getDistance(guardian, owner) > 5.0) {
            EntityAction.teleportToEntity(guardian, owner);
        }
    }
}
```

---

## 💥 Effets de zone

### Appliquer des effets en zone

```java
// Effet de potion dans un rayon
EntityAction.applyPotionEffectInRadius(world, x, y, z, radius, 
    Potion.moveSpeed, 200, 1);

// Soigner dans un rayon
EntityAction.healInRadius(world, x, y, z, radius, 10.0F);

// Infliger des dégâts dans un rayon
EntityAction.damageInRadius(world, x, y, z, radius, 5.0F);

// Repousser toutes les entités
EntityAction.pushAllAwayFrom(world, x, y, z, radius, strength);

// Attirer toutes les entités
EntityAction.pullAllTowards(world, x, y, z, radius, strength);

// Geler toutes les entités
EntityAction.freezeInRadius(world, x, y, z, radius);
```

### 💡 Exemple - Explosion magique

```java
public void magicExplosion(World world, double x, double y, double z) {
    double radius = 10.0;
    
    // Dégâts
    EntityAction.damageInRadius(world, x, y, z, radius, 10.0F);
    
    // Repousser
    EntityAction.pushAllAwayFrom(world, x, y, z, radius, 2.0);
    
    // Effet de feu
    List<Entity> entities = EntityAction.getEntitiesInRange(world, 
        x, y, z, radius);
    for (Entity entity : entities) {
        EntityAction.setFire(entity, 5);
    }
    
    // Particules
    ParticleAction.spawnParticle(world, "hugeexplosion", 
        x, y, z, 50, 2, 2, 2);
    
    // Son
    SoundAction.playSound(world, x, y, z, "random.explode", 4.0F, 1.0F);
}
```

---

## 📚 Exemples complets

### Système de familier

```java
public class PetSystem {
    
    public void summonPet(EntityPlayer owner, String petType) {
        Entity pet = EntityAction.spawnEntity(owner.worldObj, petType,
            owner.posX, owner.posY, owner.posZ);
        
        EntityLiving living = (EntityLiving) pet;
        
        // Configuration
        EntityAction.setCustomName(pet, "Familier de " + owner.getDisplayName());
        EntityAction.setAlwaysRenderNameTag(pet, true);
        EntityAction.clearAI(living); // Retirer IA hostile
        
        ChatAction.sendSuccess(owner, "Familier invoqué !");
    }
    
    public void updatePet(Entity pet, EntityPlayer owner) {
        double distance = EntityAction.getDistance(pet, owner);
        
        // Téléporter si trop loin
        if (distance > 20.0) {
            EntityAction.teleportToEntity(pet, owner);
        }
        // Suivre le propriétaire
        else if (distance > 3.0) {
            EntityAction.faceEntity(pet, owner);
            EntityAction.launchInLookDirection(pet, 0.3);
        }
    }
}
```

### Spawn de boss avec phases

```java
public class BossSpawner {
    
    public Entity createPhasedBoss(World world, double x, double y, double z) {
        Entity boss = EntityAction.spawnEntity(world, "WitherBoss", x, y, z);
        EntityLivingBase living = (EntityLivingBase) boss;
        
        // Phase 1: Normal
        EntityAction.setMaxHealth(living, 300.0F);
        EntityAction.fullHeal(living);
        EntityAction.setCustomName(boss, "§c§lBOSS - Phase 1");
        
        return boss;
    }
    
    public void updateBossPhase(EntityLivingBase boss) {
        float health = EntityAction.getHealth(boss);
        float maxHealth = EntityAction.getMaxHealth(boss);
        double healthPercent = (health / maxHealth) * 100;
        
        // Phase 2: < 50% HP
        if (healthPercent < 50) {
            EntityAction.setCustomName(boss, "§4§lBOSS - Phase 2");
            EntityAction.addPotionEffect(boss, Potion.moveSpeed, 20, 2);
            EntityAction.addPotionEffect(boss, Potion.damageBoost, 20, 1);
            
            // Spawn de minions
            for (int i = 0; i < 3; i++) {
                double[] point = MathAction.randomPointInCircle(new Random(), 5.0);
                EntityAction.spawnEntity(boss.worldObj, "Zombie",
                    boss.posX + point[0], boss.posY, boss.posZ + point[1]);
            }
        }
    }
}
```

---

## 📚 Voir aussi

- [PlayerAction](PlayerAction) - Manipulation spécifique des joueurs
- [MathAction](MathAction) - Pour les calculs de distance et position
- [WorldAction](WorldAction) - Manipulation du monde

[← Retour au Wiki](Home)