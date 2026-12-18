# Dakar Découverte

Interface statique de l'application Web **Dakar Découverte**, réalisée avec HTML et Tailwind CSS dans le cadre du TP fil rouge (l'aspect dynamique avec Angular et un serveur JSON de test est prévu pour la suite).

## Lancer l'application

1. Cloner le dépôt :

   ```bash
   git clone https://github.com/Therealcheikh/dakar_decouverte.git
   cd dakar_decouverte
   ```

2. Installer Tailwind CSS et `@tailwindcss/cli` (si ce n'est pas déjà fait) :

   ```bash
   npm install tailwindcss @tailwindcss/cli
   ```

3. Compiler le fichier CSS de la page souhaitée vers `output.css` (ex. pour l'accueil) :

   ```bash
   npx tailwindcss -i accueil.css -o output.css --watch
   ```

4. Ouvrir `accueil.html` (ou `lieux.html`, `detail.html`, `proposer.html`) dans un navigateur Web.

## Captures d'écran

### Accueil (`accueil.html`)

![Capture d'écran de la page d'accueil - haut](<captures/accueil1.png>)
![Capture d'écran de la page d'accueil - bas](<captures/accueil2.png>)

### Liste des lieux (`lieux.html`)

![Capture d'écran de la liste des lieux - haut](<captures/liste des lieux1.png>)
![Capture d'écran de la liste des lieux - bas](<captures/liste des lieux2.png>)

### Fiche détaillée d'un lieu (`detail.html`)

![Capture d'écran de la fiche détaillée - haut](<captures/fiche détaillée1.png>)
![Capture d'écran de la fiche détaillée - bas](<captures/fiche détaillée2.png>)

### Formulaire de proposition d'un lieu (`proposer.html`)

![Capture d'écran du formulaire de proposition](<captures/proposer un lieu.png>)