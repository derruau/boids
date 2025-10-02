# Boids

Ce dépôt contient une implémentation du [programme de vie artificielle boids](https://en.wikipedia.org/wiki/Boids) développé par [Craig Reynolds](https://en.wikipedia.org/wiki/Craig_Reynolds_(computer_graphics)) en 1986.

![Capture d’écran](screenshot.png)

## Installation et Compilation

**ATTENTION:** Si vous êtes sur Windows, veuillez installer et compiler ce programme avec un émulateur natif comme MSYS2 ou WSL2.

L’application dépend de **GLib-2.0** et de **GTK+-3.0**, installez donc ces packages au préalable:

### 1. Cloner le repository
```bash
git clone https://github.com/derruau/boids && cd boids
```

### 2a. Installation des dépendances (MSYS2)

```bash
pacman -Syu
pacman -S mingw-w64-x86_64-glib2 mingw-w64-x86_64-gtk3
```

### 2b. Installation des dépendances (WSL2 Debian/Ubuntu)
```bash
sudo apt update
sudo apt install libglib2.0-dev libgtk-3-dev
```

### 2c. Installation des dépendances (MacOS avec homebrew)
```bash
brew update
brew install glib gtk+3
```

### 2d. Installation des dépendances (Linux (Ubuntu, Debian, Mint, etc...) )
```bash
sudo apt update
sudo apt install libglib2.0-dev libgtk-3-dev
```

### 3. Compilation 
Dans le dossier racine

```bash 
# Créer le dossier de compilation
mkdir bin && cd bin && cmake ..

# Compiler le programme
make
```

### 4. Execution du programme
```bash
./boids
```

## Comportement des Boids

### Règles

Les poissons obéissent à 3 règles principales :
- **Évitement** : un poisson évite ses voisins très proches  
- **Alignement** : un poisson s’aligne avec ses voisins  
- **Cohésion** : les poissons ont tendance à s’agréger ensemble  

Vous pouvez activer/désactiver les règles avec leurs cases à cocher correspondantes.

Il existe également une règle qui définit l’**angle mort du champ de vision** du poisson. C’est l’angle derrière celui-ci dans lequel il ne peut pas voir ses voisins.

### Obstacles

Vous pouvez ajouter des **obstacles** en cliquant dans le champ. Utilisez Ctrl+clic sur un **obstacle** pour le supprimer.

Vous pouvez également ajouter des **murs** grâce à la case à cocher correspondante.
