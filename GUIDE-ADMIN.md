# Mode d'emploi : administrer le site « Lab Mobilités urbaines »

- **Le site** : https://bicmontpellier.github.io/lab-mobilites/
- **L'administration** : https://bicmontpellier.github.io/lab-mobilites/admin/

Tout se fait dans le navigateur, sans rien installer. Chaque modification enregistrée apparaît sur le site environ 1 à 2 minutes plus tard (rechargez la page).

---

## 1. Se connecter à l'administration

1. Ouvrez https://bicmontpellier.github.io/lab-mobilites/admin/
2. Cliquez sur **Sign In Using Access Token**. N'utilisez jamais « Sign In with GitHub » : ce bouton ne fonctionne pas.
3. Collez votre clé d'accès personnelle (voir la partie 5 pour la créer), puis validez.

Chaque personne utilise **sa propre clé**. Ne partagez jamais votre clé : c'est l'équivalent d'un mot de passe.

## 2. Ce que l'on peut modifier

| Menu de l'admin | Ce que cela change sur le site |
|---|---|
| **Actualités** | La page Actualités. Les 3 plus récentes s'affichent sur l'accueil. |
| **Projets au BIC** | La page Projets. Les 3 premiers (selon l'« Ordre d'affichage ») apparaissent sur l'accueil. |
| **Planning** | Les jours d'ouverture de la saison et les permanences datées. |
| **Pages** | Les pages « L'Atelier vélo » et « Tarifs ». |
| **Réglages** | Le texte d'accueil, le contact de l'Atelier, les chiffres clés, l'encadré « porteurs de projet » et le menu. |

## 3. Les gestes courants

### Publier une actualité
1. **Actualités**, puis **New Actualité** (Nouvelle actualité).
2. Remplissez **Titre**, **Date** et **Résumé** (2 ou 3 phrases, affichées sur l'accueil).
3. Facultatif : **Photo principale**, **Autres photos**, un **document PDF**, un **lien**, un **texte détaillé**.
4. **Save** (Enregistrer).

### Mettre à jour le planning
1. **Planning**, puis **Jours d'ouverture et permanences**.
2. **Titre de la saison** : par exemple « Saison 2026-2027 ».
3. **Jours d'ouverture habituels** : un jour par ligne. Cochez **À confirmer** pour un créneau optionnel (il s'affiche en gris).
4. **Permanences datées** : cliquez sur **Add** pour chaque date, puis indiquez le **créneau** (Matin, Après-midi, Journée portes ouvertes…) et les **horaires**.
5. **Save**. Inutile de supprimer les anciennes dates : elles passent seules dans les archives de la page Planning.

### Changer les tarifs
1. **Pages**, puis **Tarifs**.
2. Modifiez l'introduction, les cartes de révision ou les lignes du **Tableau de prix**.
3. Pour une nouvelle grille, déposez le nouveau PDF dans **PDF à télécharger** et changez son titre.
4. **Save**.

### Ajouter un projet
**Projets au BIC**, puis **New Projet** : nom, étiquette (ex. « Batteries »), site web, photo, présentation, puis **Save**.

### Supprimer un contenu
Ouvrez-le, menu **⋮** en haut à droite, puis **Delete**.

## 4. Mise en forme des textes

Les champs de texte long acceptent une mise en forme simple, avec les boutons de l'éditeur : gras, italique, listes à puces, liens. Pour un lien vers une page du site, écrivez l'adresse en commençant par `/`, par exemple `/planning/` ou `/tarifs/`.

## 5. Créer sa clé d'accès (fine-grained)

Le site est dans l'organisation GitHub **bicmontpellier**. Chaque éditeur crée une clé limitée à ce seul dépôt :

1. Sur github.com, cliquez sur votre photo de profil en haut à droite, puis **Settings**. Tout en bas, ouvrez **Developer settings**.
2. **Personal access tokens**, puis **Fine-grained tokens**, puis **Generate new token**.
3. Nom : « Admin Lab Mobilités ». Expiration : 1 an (notez la date dans votre agenda).
4. **Resource owner** : choisissez **bicmontpellier** (et non votre compte personnel).
5. **Repository access** : *Only select repositories*, puis choisissez **lab-mobilites**.
6. **Permissions**, puis **Repository permissions**, **Contents** : *Read and write*.
7. Cliquez sur **Generate token** et copiez la clé (elle commence par `github_pat_`). Elle ne sera plus jamais affichée : gardez-la dans votre gestionnaire de mots de passe.

Si l'organisation demande une validation des clés, la clé reste « pending » jusqu'à ce qu'un propriétaire de bicmontpellier l'approuve (**Settings** de l'organisation, puis **Personal access tokens**, puis **Pending requests**).

## 6. Ajouter ou retirer un éditeur

1. La personne crée un compte gratuit sur https://github.com si elle n'en a pas.
2. Un propriétaire de l'organisation l'ajoute comme **membre** de bicmontpellier : https://github.com/orgs/bicmontpellier/people, puis **Invite member**.
3. Il lui donne ensuite le droit d'écrire dans le dépôt : https://github.com/bicmontpellier/lab-mobilites/settings/access, puis **Add people**, rôle **Write**.
4. La personne accepte l'invitation reçue par e-mail, crée sa clé (partie 5) et se connecte (partie 1).

Une personne extérieure à l'organisation (« outside collaborator ») ne peut pas créer de clé fine-grained pour bicmontpellier. Si vous ne voulez pas l'ajouter comme membre, elle peut utiliser une clé **classic** : **Tokens (classic)**, puis **Generate new token (classic)**, en cochant **uniquement** la case **public_repo**.

Pour retirer un éditeur : sur la page d'accès du dépôt, cliquez sur **Remove** à côté de son nom. Sa clé cesse aussitôt de fonctionner sur le site.

## 7. En cas de souci

- **« Bad credentials » ou connexion refusée** : la clé a expiré, a été mal copiée, ou attend encore l'approbation de l'organisation. Créez-en une nouvelle si besoin.
- **La modification n'apparaît pas** : attendez 2 minutes, puis rechargez la page (Ctrl+F5). L'état des publications est visible sur https://github.com/bicmontpellier/lab-mobilites/actions. Une croix rouge signale un problème : prévenez Rom.
- **Une erreur à annuler** : chaque enregistrement est conservé dans l'historique du dépôt (https://github.com/bicmontpellier/lab-mobilites/commits/main). Rom peut revenir à une version précédente.
- **Deux personnes modifient le même contenu en même temps** : le second enregistrement est refusé. Rechargez la page et refaites la modification.
