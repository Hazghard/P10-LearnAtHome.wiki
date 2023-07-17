## User stories

### <u>**Je ne suis pas connecté**</u>

Quand j'appuis sur le bouton de login

Alors Je reste sur la page, les champs à remplis sont mis en rouge, un message m'invite à fournir les informations requises.

### <u>**Je souhaite me connecter avec mes identifiants**</u>

Quand j'appuis sur le bouton de login

Alors je suis redirigé vers la page tableau de bord et mes informations sont affichées

### <u>**Je souhaite me connecter avec l'un de mes login via OAuth**</u>

Quand j'appuis sur le bouton de login

Alors je suis redirigé vers une modale ou page me permettant de saisir mes information de login
* Si la requête est un "success" alors je suis connecté
* Si la requête "fail" je reviens sur la page de login et les information de l'échec me sont fournies

### <u>**J'ai oublié mon mot de passe**</u>

Quand j'appuis sur l'option "mot de passe oublié"

Alors la modale de la page login change et les informations à fournir sont indiquée.
Puis je soumet le formulaire et : 
* Si les option donnent un résultat positif, un formulaire pour changer le mot de passe est fait
* Sinon je reviens sur la page de login et les information de l'échec me sont fournies

### <u>**J'ai rempli le formulaire de connexion mais n'ai pas coché la case "I agree the Terms and Conditions"**</u>

Quand j'appuis sur le bouton me connecter

Alors le formulaire est invalidé et l'erreur de case non cochée est mise en rouge, un texte m'invitant à cocher cette option est affiché

### <u>**Je veux m'inscrire sur le site**</u>

Quand j'appuis sur l'option sign-in

Alors le formulaire est mis à jour avec les informations à renseigner

### <u>**Je veux m'inscrire sur le site et ai fournis l'ensemble des informations requises**</u>

Quand j'appuis sur le bouton sign-in

Alors le formulaire est vérifié et si les informations sont correctement renseignée, la procédure d'enregistrement prends effet
*      Reste à définir si besoin de procéder à une vérification par email ? [KanbanCard](https://github.com/users/Hazghard/projects/2/views/1?pane=issue&itemId=33499640)


Si les informations sont mauvaise, les mauvais champs sont mis en rouge et une information pour chaque erreur m'est affichée

### <u>**Je veux m'inscrire sur le site et le fait via options OAuth**</u>

Quand j'appuis sur le bouton sign-in

Alors le formulaire est vérifié et si les informations sont correctement renseignée, la procédure d'enregistrement prends effet
Si les informations sont mauvaise, les mauvais champs sont mis en rouge et une information pour chaque erreur m'est affichée