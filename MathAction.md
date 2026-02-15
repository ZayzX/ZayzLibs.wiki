# MathAction

Le module **MathAction** fournit des fonctions mathématiques avancées pour les calculs vectoriels, distances, interpolation, collisions, rotation et génération aléatoire.

## 📋 Table des matières

- [Distances](#-distances)
- [Vecteurs](#-vecteurs)
- [Rotation](#-rotation)
- [Interpolation](#-interpolation)
- [Contraintes](#-contraintes)
- [Random](#-random)
- [Collisions](#-collisions)
- [Utilitaires](#-utilitaires)

---

## 📏 Distances

### Calculs de distance

```java
// Distance 2D (XZ, ignore Y)
double dist2D = MathAction.distance2D(x1, z1, x2, z2);

// Distance 3D complète
double dist3D = MathAction.distance3D(x1, y1, z1, x2, y2, z2);

// Distance au carré (plus rapide, évite sqrt)
double distSq = MathAction.distanceSquared(x1, y1, z1, x2, y2, z2);

// Distance Manhattan (taxicab)
double distManhattan = MathAction.distanceManhattan(x1, y1, z1, x2, y2, z2);
```

### 💡 Exemple - Vérifier proximité

```java
public boolean isPlayerNearby(EntityPlayer player, int x, int y, int z, double radius) {
    double distance = MathAction.distance3D(
        player.posX, player.posY, player.posZ, x, y, z
    );
    return distance <= radius;
}
```

---

## 📐 Vecteurs

### Opérations vectorielles

```java
// Normaliser un vecteur (longueur = 1)
Vec3 normalized = MathAction.normalize(x, y, z);

// Longueur d'un vecteur
double length = MathAction.vectorLength(x, y, z);

// Produit scalaire (dot product)
double dot = MathAction.dotProduct(x1, y1, z1, x2, y2, z2);

// Produit vectoriel (cross product)
Vec3 cross = MathAction.crossProduct(x1, y1, z1, x2, y2, z2);

// Angle entre deux vecteurs (radians)
double angle = MathAction.angleBetween(x1, y1, z1, x2, y2, z2);
```

### Opérations basiques

```java
// Multiplier par un scalaire
Vec3 scaled = MathAction.multiplyVector(x, y, z, 2.0);

// Additionner deux vecteurs
Vec3 sum = MathAction.addVectors(x1, y1, z1, x2, y2, z2);

// Soustraire deux vecteurs
Vec3 diff = MathAction.subtractVectors(x1, y1, z1, x2, y2, z2);
```

### 💡 Exemple - Direction vers un point

```java
public Vec3 getDirectionTo(Entity from, Entity to) {
    Vec3 direction = MathAction.subtractVectors(
        to.posX, to.posY, to.posZ,
        from.posX, from.posY, from.posZ
    );
    return MathAction.normalize(direction.xCoord, direction.yCoord, direction.zCoord);
}
```

---

## 🔄 Rotation

### Rotation autour des axes

```java
// Rotation autour de l'axe Y (yaw)
Vec3 rotatedY = MathAction.rotateAroundY(x, z, angle);

// Rotation autour de l'axe X (pitch)
Vec3 rotatedX = MathAction.rotateAroundX(y, z, angle);

// Rotation autour de l'axe Z (roll)
Vec3 rotatedZ = MathAction.rotateAroundZ(x, y, angle);

// Rotation 2D d'un point autour d'un centre
double[] rotated = MathAction.rotatePoint2D(x, z, centerX, centerZ, angle);
```

### 💡 Exemple - Créer un cercle de particules

```java
public void spawnCircleParticles(World world, double x, double y, double z, 
                                 double radius, int count) {
    for (int i = 0; i < count; i++) {
        double angle = (2 * Math.PI * i) / count;
        double px = x + Math.cos(angle) * radius;
        double pz = z + Math.sin(angle) * radius;
        
        ParticleAction.spawnParticle(world, "flame", px, y, pz, 1, 0, 0, 0);
    }
}
```

---

## 📊 Interpolation

### Types d'interpolation

```java
// Interpolation linéaire (lerp)
double lerped = MathAction.lerp(start, end, 0.5); // Milieu

// Interpolation lisse (smoothstep)
double smooth = MathAction.smoothstep(start, end, t);

// Interpolation très lisse (smootherstep)
double smoother = MathAction.smootherstep(start, end, t);

// Interpolation cosinus
double cosine = MathAction.cosineInterpolation(start, end, t);
```

**Note :** `t` varie de 0.0 (start) à 1.0 (end)

### 💡 Exemple - Animation fluide

```java
public void animatePlayerHeight(EntityPlayer player, double startY, 
                               double endY, int ticks) {
    double t = (double)currentTick / ticks;
    double smoothT = MathAction.smoothstep(0, 1, t);
    double newY = MathAction.lerp(startY, endY, smoothT);
    
    player.setPosition(player.posX, newY, player.posZ);
}
```

---

## 🔒 Contraintes

### Limiter des valeurs

```java
// Clamp (limiter entre min et max)
int clamped = MathAction.clamp(value, 0, 100);
float clampedF = MathAction.clamp(value, 0.0F, 1.0F);
double clampedD = MathAction.clamp(value, -10.0, 10.0);

// Wraparound (boucler)
float wrapped = MathAction.wrap(value, 0, 360); // Pour angles

// Wraparound d'angle entre -180 et 180
float angle = MathAction.wrapAngle(angle);
```

---

## 🎲 Random

### Nombres aléatoires

```java
Random rand = new Random();

// Nombre aléatoire dans un intervalle
int randomInt = MathAction.randomInt(rand, 1, 10);
float randomFloat = MathAction.randomFloat(rand, 0.0F, 1.0F);
double randomDouble = MathAction.randomDouble(rand, 0.0, 100.0);

// Probabilité
boolean success = MathAction.randomChance(rand, 0.25F); // 25% de chance
```

### Positions aléatoires

```java
// Point aléatoire dans un cercle
double[] point2D = MathAction.randomPointInCircle(rand, 10.0);

// Point aléatoire dans une sphère
double[] point3D = MathAction.randomPointInSphere(rand, 10.0);
```

### 💡 Exemple - Spawn aléatoire autour d'un point

```java
public void spawnMobsAround(World world, double x, double y, double z, 
                           double radius, int count) {
    Random rand = new Random();
    
    for (int i = 0; i < count; i++) {
        double[] point = MathAction.randomPointInCircle(rand, radius);
        double spawnX = x + point[0];
        double spawnZ = z + point[1];
        
        // Spawner un mob à cette position
        spawnMob(world, spawnX, y, spawnZ);
    }
}
```

---

## 💥 Collisions

### Détection de collision

```java
// Collision entre cercles (2D)
boolean overlap = MathAction.circlesOverlap(x1, z1, r1, x2, z2, r2);

// Collision entre sphères (3D)
boolean overlap3D = MathAction.spheresOverlap(
    x1, y1, z1, r1, 
    x2, y2, z2, r2
);

// Point dans un rectangle
boolean inRect = MathAction.pointInRectangle(px, pz, x1, z1, x2, z2);

// Point dans un cercle
boolean inCircle = MathAction.pointInCircle(px, pz, cx, cz, radius);

// Point dans une sphère
boolean inSphere = MathAction.pointInSphere(px, py, pz, cx, cy, cz, radius);
```

### 💡 Exemple - Zone de dégâts

```java
public void damagePlayersInRadius(World world, double x, double y, double z, 
                                 double radius, float damage) {
    for (Object obj : world.playerEntities) {
        EntityPlayer player = (EntityPlayer) obj;
        
        if (MathAction.pointInSphere(
            player.posX, player.posY, player.posZ, 
            x, y, z, radius
        )) {
            PlayerAction.damage(player, DamageSource.magic, damage);
        }
    }
}
```

---

## 🔧 Utilitaires

### Pourcentages

```java
// Calculer un pourcentage
double percent = MathAction.percentage(25, 100); // 25%

// Valeur depuis un pourcentage
double value = MathAction.fromPercentage(50, 200); // 100

// Augmenter/diminuer par un pourcentage
double increased = MathAction.increaseByPercent(100, 20); // 120
double decreased = MathAction.decreaseByPercent(100, 20); // 80
```

### Conversions d'angles

```java
// Degrés vers radians
double radians = MathAction.toRadians(180); // π

// Radians vers degrés
double degrees = MathAction.toDegrees(Math.PI); // 180
```

### Arrondis

```java
// Arrondir à N décimales
double rounded = MathAction.round(3.14159, 2); // 3.14

// Arrondir au multiple le plus proche
int multiple = MathAction.roundToNearest(47, 10); // 50
int floor = MathAction.floorToNearest(47, 10); // 40
int ceil = MathAction.ceilToNearest(47, 10); // 50
```

### Fonctions mathématiques de base

```java
// Valeur absolue
int abs = MathAction.abs(-5); // 5

// Signe (-1, 0, ou 1)
int sign = MathAction.sign(-42); // -1

// Puissance
double pow = MathAction.pow(2, 8); // 256

// Racine carrée
double sqrt = MathAction.sqrt(16); // 4

// Min/Max de plusieurs valeurs
int min = MathAction.min(5, 2, 8, 1); // 1
int max = MathAction.max(5, 2, 8, 1); // 8

// Moyenne
double avg = MathAction.average(10, 20, 30); // 20

// Factorielle
long fact = MathAction.factorial(5); // 120

// Pair/Impair
boolean even = MathAction.isEven(4); // true
boolean odd = MathAction.isOdd(4); // false
```

### Mapper une valeur

```java
// Mapper une valeur d'un intervalle à un autre
double mapped = MathAction.map(5, 0, 10, 0, 100); // 50
double mapped2 = MathAction.map(0.5, 0.0, 1.0, -1.0, 1.0); // 0
```

### 💡 Exemple - Barre de vie colorée

```java
public String getHealthBar(EntityPlayer player) {
    float health = PlayerAction.getHealth(player);
    float maxHealth = PlayerAction.getMaxHealth(player);
    
    // Mapper la santé sur 0-100
    double percent = MathAction.percentage(health, maxHealth);
    
    // Couleur selon le pourcentage
    EnumChatFormatting color;
    if (percent > 70) color = EnumChatFormatting.GREEN;
    else if (percent > 30) color = EnumChatFormatting.YELLOW;
    else color = EnumChatFormatting.RED;
    
    int bars = (int)MathAction.map(health, 0, maxHealth, 0, 10);
    String filled = ChatAction.repeat("█", bars);
    String empty = ChatAction.repeat("░", 10 - bars);
    
    return ChatAction.color(filled + empty, color);
}
```

---

## 📚 Exemples complets

### Système de trajectoire parabolique

```java
public void launchProjectile(World world, double startX, double startY, double startZ,
                            double targetX, double targetY, double targetZ) {
    // Calculer la direction
    Vec3 dir = MathAction.subtractVectors(
        targetX, targetY, targetZ,
        startX, startY, startZ
    );
    Vec3 normalized = MathAction.normalize(dir.xCoord, dir.yCoord, dir.zCoord);
    
    double distance = MathAction.distance3D(
        startX, startY, startZ,
        targetX, targetY, targetZ
    );
    
    // Créer des particules le long de la trajectoire
    for (int i = 0; i < 20; i++) {
        double t = i / 20.0;
        double smoothT = MathAction.smoothstep(0, 1, t);
        
        double x = MathAction.lerp(startX, targetX, smoothT);
        double y = MathAction.lerp(startY, targetY, smoothT) + 
                  Math.sin(smoothT * Math.PI) * 5; // Arc
        double z = MathAction.lerp(startZ, targetZ, smoothT);
        
        ParticleAction.spawnParticle(world, "flame", x, y, z, 1, 0, 0, 0);
    }
}
```

### Zone circulaire avec effet de bordure

```java
public void createCircularZone(World world, double centerX, double centerZ, 
                              double radius) {
    for (Object obj : world.playerEntities) {
        EntityPlayer player = (EntityPlayer) obj;
        
        double distance = MathAction.distance2D(
            player.posX, player.posZ, 
            centerX, centerZ
        );
        
        if (distance <= radius) {
            // Dans la zone - appliquer effet
            PlayerAction.addPotionEffect(player, Potion.moveSpeed, 20, 1);
            
            // Particules à la bordure
            if (distance > radius - 1) {
                double angle = Math.atan2(
                    player.posZ - centerZ, 
                    player.posX - centerX
                );
                
                double x = centerX + Math.cos(angle) * radius;
                double z = centerZ + Math.sin(angle) * radius;
                
                ParticleAction.spawnParticle(world, "portal", 
                    x, player.posY, z, 1, 0, 0, 0);
            }
        }
    }
}
```

### Courbe de Bézier pour animation

```java
public void animateAlongCurve(Entity entity, double[] p0, double[] p1, 
                             double[] p2, double[] p3, double t) {
    // Courbe de Bézier cubique
    double[] pos = MathAction.cubicBezier(t, p0, p1, p2, p3);
    
    entity.setPosition(pos[0], pos[1], pos[2]);
    
    // Particules le long de la courbe
    ParticleAction.spawnParticle(entity.worldObj, "portal", 
        pos[0], pos[1], pos[2], 2, 0.1, 0.1, 0.1);
}
```

---

## 📚 Voir aussi

- [PlayerAction](PlayerAction) - Pour appliquer les calculs aux joueurs
- [EntityAction](EntityAction) - Pour manipuler les entités
- [ParticleAction](ParticleAction) - Pour les effets visuels

[← Retour au Wiki](Home)