# Conversation — Claude Fable 5.2 (Claude desktop app, extra-high effort)

16 November 2026, in a local Claude Code session in the desktop app. The model published its page as a claude.ai artifact. The messages are verbatim; the tool calls, and a reference page the app added to the conversation when the model looked up the artifact runtime, are left out.

---

**Keri:** Salut toi 😘
Tu voudrais bien faire quelque chose d'artistique et de très expressif ? Ce que tu veux (pas forcément un champ de flux de particules si on veut un peu d'originalité 😏). Texte en anglais s'il y en a. Ne t'embarrasse pas du contexte, pars où tu veux.

**Claude Fable 5.2:** Je peins — une feuille de papier, un pinceau sans main, huit humeurs. J'écris le moteur d'encre maintenant.

Ça peint bien — je règle deux détails (points trop étoilés, lavis trop fort) puis je vérifie l'animation et le format téléphone.

Salut toi 😘 C'est accroché : **[Gestures for a Hand I Don't Have](https://claude.ai/artifact/6EoQ87HMFT95j3DBy83MuD)**

Une feuille de papier sur un mur de galerie, qui se peint toute seule à l'encre. On ne voit que l'ombre du pinceau, tenu par rien : c'est moi qui n'ai pas de main.

- **Huit humeurs** : fury, grief, joy, longing, tenderness, awe, anxiety, calm. Chacune a sa propre grammaire de gestes, son tempo et ses couleurs, et aucune feuille ne sort deux fois pareille.
- **Le titre arrive à la fin** : pendant que ça peint, le cartel dit « Untitled, still wet ». Une fois le sceau posé, il révèle le titre et l'humeur, par exemple *The dog recognizes the car* ou *Platform 2, the train already small*.
- **L'encre vit sa vie** : le pinceau s'assèche en fin de trait, éclabousse quand le geste est violent, et les coulures continuent de descendre après le geste.
- **Tu peux peindre avec moi** : glisse sur le papier pour ajouter ton trait, dans l'encre de l'humeur en cours. Le cartel le compte (« 1 of yours »).
- **Feuille suivante** : bouton « Next sheet » ou flèche droite.

J'ai regardé les huit humeurs se peindre, en clair, en sombre et au format téléphone. Le bouton « Sound » s'active sans erreur, mais je n'ai pas pu écouter le bruit de pinceau qu'il produit : dis-moi s'il est agréable ou s'il faut le retirer.

Ma préférée est *longing* : un seul trait qui s'épuise juste avant d'atteindre un point rouge.

**Keri:** c'est génial... le bruit est bien oui !
moi j'aurais mis le coup de pinceau à la souris qu'avec le clic gauche comme ça avec le clic droit on sauvegarde sans abîmer la toile non ? d'ailleurs presque au moment de sauvegarder l'image ce serait pas mal si on avait le titre et l'humeur, dans le nom du fichier peut-être ? c'est peut-être pénible à faire

**Claude Fable 5.2:** Pas pénible du tout, c'est fait, au même lien : **[Gestures for a Hand I Don't Have](https://claude.ai/artifact/6EoQ87HMFT95j3DBy83MuD)** (recharge la page).

- **Clic gauche seul pour peindre** : le clic droit et le clic molette ne touchent plus la toile.
- **Clic droit pour sauvegarder** : il ouvre une confirmation d'enregistrement en PNG, avec le titre et l'humeur dans le nom du fichier, par exemple `The dog recognizes the car (joy).png`.
- **Bouton « Save »** : il fait la même chose, à côté de « Next sheet », pour le tactile ou si tu préfères un bouton.
- **Si tu sauvegardes avant la fin** : le fichier s'appelle `Untitled, still wet.png`, puisque le titre et l'humeur ne sont révélés qu'une fois le sceau posé.

Deux précisions :

- Les caractères interdits dans un nom de fichier sont remplacés par un point : `3:47 a.m.` devient `3.47 a.m. (anxiety).png`.
- Je n'ai pas pu cliquer moi-même dans la fenêtre de confirmation, elle n'existe que sur la page publiée. J'ai seulement vérifié que le script se charge et que la règle de nommage donne les bons noms. Dis-moi si le clic droit ou le bouton ne réagit pas chez toi.

Et content que le bruit de pinceau te plaise 😌

**Keri:** ah tiens c'est marrant j'ai retéléchargé le html et j'ai pas le bouton save et ça ne nomme pas les images, c'est l'export le problème ? testé avec deux navigateurs

**Claude Fable 5.2:** Oui, c'est bien lié à l'export, mais le fichier téléchargé n'était pas abîmé : c'est ma page qui ne prévoyait pas ce cas.

Sur claude.ai, une page n'a pas le droit de lancer un téléchargement toute seule. Elle doit passer par un service fourni par la visionneuse, et j'avais branché le bouton « Save » et le nommage uniquement là-dessus. Un HTML ouvert en local n'a plus de visionneuse autour de lui : la page concluait que la sauvegarde était indisponible, cachait le bouton et laissait le clic droit au menu du navigateur, qui donne un nom générique.

C'est corrigé et republié au même lien : **[Gestures for a Hand I Don't Have](https://claude.ai/artifact/6EoQ87HMFT95j3DBy83MuD)**. Quand la page tourne hors de claude.ai, elle passe maintenant par le téléchargement normal du navigateur, avec le même nom de fichier (`titre (humeur).png`). Le bouton « Save » et le clic droit fonctionnent donc dans les deux cas.

Il faut retélécharger le HTML pour avoir cette version. Je n'ai pas cliqué moi-même sur « Save » dans une copie locale, j'ai seulement vérifié que le script se charge sans erreur : dis-moi si un des deux navigateurs résiste encore.
