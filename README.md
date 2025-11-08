## title: "TP React – Gestion d’état et événements avec useState et useEffect"
author: "Jamila Dabachine"
school: "ENS Marrakech – Master Technologies Émergentes en Éducation"
year: "2025"

# objectif:
 **** description: >
    Ce TP a pour but d'apprendre la gestion de l’état local et les interactions utilisateur
    dans React à l’aide des hooks `useState` et `useEffect`.
 # notions_abordees:
    - Gestion de l’état local avec `useState`
    - Gestion des événements avec `onClick`, `onChange`, `onSubmit`
    - Formulaires contrôlés
    - Utilisation simple de `useEffect`
    - Respect du flux unidirectionnel des données

# structure_du_projet:
  dossier: "tp-state/"
 <img width="481" height="651" alt="image" src="https://github.com/user-attachments/assets/a34e6533-eeba-4dfe-a3e6-f36b38b6c320" />


# etapes:
  - etape: 1
    titre: "Préparer le projet React"
    commandes:
      - "npx create-react-app tp-state"
      - "cd tp-state"
      - "npm start"

  # - etape: 2
    titre: "Créer un composant Compteur simple (useState)"
    fichier: "Compteur.js"
    description: >
      Un compteur qui augmente à chaque clic grâce à `useState`.
    apercu_code: |
      const [compte, setCompte] = useState(0);
      <button onClick={() => setCompte(compte + 1)}>Incrémenter</button>

#   - etape: 3
    titre: "Créer un composant MessageBouton avec événement onClick"
    fichier: "MessageBouton.js"
    description: >
      Un bouton qui affiche un message différent après le clic.

#  - etape: 4
    titre: "Créer un formulaire contrôlé"
    fichier: "FormulaireNom.js"
    description: >
      Un champ texte contrôlé dont la valeur est gérée par `useState` et affichée avec `alert()` à la soumission.

 #  - etape: 5
    titre: "Ajouter un compteur avec useEffect"
    fichier: "CompteurEffet.js"
    description: >
      Le hook `useEffect` est utilisé pour afficher la valeur du compteur dans la console
      à chaque mise à jour.

 # - etape: 6
    titre: "Exercices pratiques"
    exercices:
      - nom: "Affichage dynamique"
        fichier: "TexteDynamique.js"
        objectif: "Changer le texte affiché à chaque clic."
      - nom: "Formulaire d’inscription"
        fichier: "FormulaireInscription.js"
        objectif: "Saisir prénom + email et afficher dans une alerte."
      - nom: "Compteur avec effet personnalisé"
        fichier: "CompteurTitre.js"
        objectif: "Changer le titre du document selon le nombre de clics."

# execution:
  lancement:
    commande: "npm start"
   # navigateur: "http://localhost:3000"
 #  verification:
    - "Le compteur s’incrémente correctement."
    - "Les messages changent après clic."
    - "Les formulaires affichent une alerte."
    - "Le titre du navigateur se met à jour avec useEffect."

# presentation:
![Capture d’écran_8-11-2025_172841_localhost](https://github.com/user-attachments/assets/94ca29d2-2ee0-4c09-ae71-612bc6113405)


#   titre_page: "🧩 TP React – useState & useEffect"
  organisation:
    - Section 1 : Compteur simple
    - Section 2 : MessageBouton
    - Section 3 : Formulaire contrôlé
    - Section 4 : Compteur avec effet
    - Section 5 : Exercices pratiques
#   style:
    font: "Arial, sans-serif"
    couleur_principale: "#61DAFB"
    alignement: "center"

# ***synthese:
  points_appris:
    - "Comprendre le rôle de `useState` pour gérer l’état local."
    - "Mettre en place des interactions utilisateur (clic, saisie, soumission)."
    - "Découvrir `useEffect` pour gérer les effets secondaires."
    - "Respecter le flux unidirectionnel des données."
#   prochain_objectif: >
    Explorer des hooks plus avancés (`useContext`, `useReducer`) et les patterns
    de gestion d’état complexes dans React.



 # license: "Projet académique – usage pédagogique uniquement"
