# Portfolio d'Othmane Zahri

Site statique en français et en anglais : un fichier `index.html`, sans installation
ni build. Contenu du dossier :

| Fichier | Rôle |
| --- | --- |
| `index.html` | Tout le site (textes, styles, animations) |
| `cv-othmane-zahri.pdf` | Votre CV, téléchargeable depuis la section Contact |
| `favicon.svg` | L'icône de l'onglet du navigateur |
| `vercel.json` | Réglages Vercel (adresses propres) |
| `photo.jpg` | **À ajouter** : votre photo |

## 1. Ajouter votre photo

1. Choisissez une photo portrait, de préférence carrée, d'au moins 400 × 400 pixels.
2. Renommez-la exactement `photo.jpg` (en minuscules) et placez-la dans ce dossier,
   à côté de `index.html`.
3. Tant que le fichier est absent, le site affiche vos initiales « OZ » à la place.

Pour un autre nom ou format (par exemple `moi.png`), modifiez la ligne `photo:` du bloc
`const PROFILE`, en bas de `index.html`.

## 2. Ajouter vos liens LinkedIn et GitHub

Ouvrez `index.html` avec VS Code ou le Bloc-notes, cherchez `const PROFILE` et remplissez :

```js
const PROFILE = {
  photo: "photo.jpg",
  linkedin: "https://www.linkedin.com/in/votre-profil",
  github: "https://github.com/votre-compte",
  cv: "cv-othmane-zahri.pdf"
};
```

Un lien laissé vide (`""`) n'est pas affiché.

## 3. Modifier les textes

Chaque texte existe en deux versions côte à côte :

```html
<span class="fr">Texte en français</span><span class="en">Text in English</span>
```

Modifiez les deux pour que les langues restent cohérentes. C'est aussi ainsi que vous
pouvez remplacer les extraits de la section « Carnet de lectures » : utilisez des textes
du domaine public, ou des citations très courtes accompagnées de leur source.

## 4. Tester sur votre ordinateur

Double-cliquez sur `index.html` : il s'ouvre dans votre navigateur. Testez aussi la
version téléphone : dans Chrome, faites F12, puis cliquez sur l'icône de téléphone.

## 5. Mettre le site en ligne sur Vercel

Vercel héberge gratuitement les sites statiques, avec HTTPS automatique.

Commencez par créer un compte gratuit sur https://vercel.com (**Sign Up**, offre **Hobby**),
en vous inscrivant avec GitHub : c'est ce qui rend la méthode A la plus simple.

### Méthode A : via GitHub (recommandée, chaque modification se publie toute seule)

1. Sur https://github.com, créez un dépôt public nommé `portfolio`
   (bouton **New repository**, sans README).
2. Sans ligne de commande : sur la page du dépôt vide, cliquez sur
   **uploading an existing file**, glissez tout le contenu de ce dossier
   (y compris `photo.jpg`), puis **Commit changes**.
   Avec Git, depuis ce dossier :
   ```bash
   git init
   git add .
   git commit -m "Premier envoi du portfolio"
   git branch -M main
   git remote add origin https://github.com/VOTRE-COMPTE/portfolio.git
   git push -u origin main
   ```
3. Sur https://vercel.com/new, cliquez sur **Import** à côté du dépôt `portfolio`.
4. Laissez **Framework Preset** sur **Other**, ne remplissez ni commande de build ni
   dossier de sortie, puis cliquez sur **Deploy**.
5. Au bout de quelques secondes, Vercel affiche l'adresse du site, du type
   `portfolio-abc123.vercel.app`.
6. Pour toute modification ultérieure : changez le fichier sur GitHub (icône crayon)
   ou faites `git push` ; Vercel republie automatiquement en moins d'une minute.

### Méthode B : en ligne de commande

Il faut Node.js (https://nodejs.org, version LTS).

```bash
npm install -g vercel
cd chemin/vers/portfolio-site
vercel            # première fois : connexion au compte, puis répondez aux questions
vercel --prod     # met en ligne la version de production
```

## 6. Choisir une belle adresse

- **Gratuit** : dans Vercel, ouvrez le projet, puis **Settings > Domains**, et saisissez
  par exemple `othmane-zahri.vercel.app` (si l'adresse est libre).
- **Nom de domaine personnel** (environ 10 à 15 € par an, par exemple `othmanezahri.com`) :
  achetez-le chez un registraire (Namecheap, OVH, Gandi…), ajoutez-le dans
  **Settings > Domains**, puis copiez chez le registraire les enregistrements DNS que
  Vercel affiche. Le certificat HTTPS se crée tout seul.

## 7. Après la mise en ligne

- Mettez l'adresse du site sur votre CV, votre profil LinkedIn et votre signature email.
- Le numéro de téléphone est visible publiquement : retirez le bloc « Téléphone » de la
  section Contact si vous recevez des appels indésirables.
- Pour suivre les visites, activez **Analytics** dans l'onglet du projet sur Vercel
  (gratuit pour un usage personnel).
