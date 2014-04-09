Cette page a pour but de décrire la façon dont chacune des pages doit être intégrée pour correspondre à la structure globale et profiter pleinement de tous les éléments de design disponibles.



Introduction
============


Structure générale
------------------

La majeure partie des pages est composée de : 

- En-tête (header) qui se trouve dans le fichier `base.html`. Il n'y aucune raison d'y toucher. Elle contient : 
	- Logo ;
	- Menu ;
	- Boite de connexion (logbox) avec la messagerie, notifications, alertes (staff seulement), paramètres du compte ;
	- Fil d'Ariane (breadcrumb) ;
	- Recherche.
- Barre de menu latérale gauche (sidebar), composée de différents blocs modulable selon les pages. C'est le cœur de la navigation en dehors du menu global de l'en-tête : tout doit donc s'y trouver rapidement ;
- Corps, globalement différent sur toutes les pages, malgré certains éléments communs tels que le titre, mais il est contenu dans le fichier base.html (block `headline`) ;
- Il n'y a pas encore de pied de page (footer) à l'heure où ces lignes sont écrites.


Design fluide (responsive design)
---------------------------------

Le design est prévu dès le début pour être adapté à un maximum de supports (a priori tous). Ainsi, il faudra prendre garde à quelques détails si l'on souhaite un comportement idéal sur tablette et mobile.

Une différence notable sur les petits appareils est que la barre de navigation latérale gauche est masquée par défaut. Elle est disponible au glissé (swipe) du bord gauche vers la droite, ou directement via l'icône en haut. Il est à noter que sur les anciens navigateurs mobiles, ce menu n'est pas mis en place au profit de liens directement visibles mais de fait plus encombrants.

Cette barre latérale sera à soigner, sa structure HTML est relativement complexe principalement au niveau des attributs et classes à placer pour obtenir le comportement souhaité.



Généralités
===========

Toute vue doit étendre de ```base.html``` car ce template contient la structure générique qui sera la base de toutes les pages du site. Elle contient notamment :

- les liens vers les ressources statiques (CSS, JavaScript) ;
- les liens vers les flux RSS ;
- divers polyfills pour les navigateurs anciens ;
- la structure HTML globale : voir l'introduction ;

Comment étendre de `base.html` ?

Il faut simplement placer l'ordre suivant tout en haut de votre template :

```django
{% extends "base.html" %}
```

Vous aurez alors accès à tous les `blocks`, que vous *devrez* utiliser.


Les `blocks` importants
---------------------------

### Le titre (title)

`title` qui contient le titre : 

```django
{% block title %}
	Votre titre
{% endblock %}
```

À placer de préférence en haut de votre template (avant le contenu, mais après l'`extends`).

### Le fil d'Ariane (breadcrumb)

Le block `breadcrumb` contient simplement une liste, chaque élément de la liste doit contenir un lien (sauf le dernier élément puisqu'il représente la page courante). Voici un exemple :

```html+django
{% block breadcrumb %}
    <li><a href="{{ url }}">{{ titre }}</a></li>
    <li>Page courante</li>
{% endblock %}
```

### La barre latérale gauche

`sidebar` qui contient la barre latérale gauche, dite "sidebar" donc. Le code minimal est le suivant : 

```html+django
{% block sidebar %}
	<aside class="sidebar">
		<!-- Votre code HTML -->
	</aside>
{% endblock %}
```

### Titre et sous-titre (h1, h2)

`headline` qui n'est autre que le titre principal de la page (obligatoire) : 

```django
{% block headline %}
	Forum général
{% endblock %}
```

Attention : Ne mettre que du texte. Le balisage est géré dans `base.html`

`headlinesub` se comporte exactement comme le précédant, à ceci près qu'il est facultatif.

### Contenu

`content` contient le corps de la page.

```html+django
{% block content %}
	<!-- Votre contenu HTML -->
{% endblock %}
```


Consignes
---------

Tous ces blocks sont obligatoires (mis à part le sous-titre `headlinesub`).

N'oubliez pas de tester ou de faire tester vos modifications sur les supports mobiles. Il serait dommage qu'une page ou deux ne fonctionnent pas tandis qu'un modèle commun profitable à toutes les pages est fourni.



Les parties en détails
======================


Parties génériques
------------------

### Icônes

Une palette d'icône est disponible. Elles seront principalement utilisées dans la sidebar mais peuvent être utilisés à quelques autres endroits dans le contenu. Pour les utiliser, il suffit d'ajouter la classe `ico-after` accompagné d'une des classes suivantes, voire de la variante de couleur en plus. Voici la liste des icônes disponibles actuellement :

Forme (gris) | Bleu | Rouge | Vert | Jaune | Utilisable dans la sidebar mobile
-------------|------|-------|------|-------|----------------------------------
`.view` (œil)  | `.blue` | | | | **Oui**
`.edit` (crayon)  | | | | | Non
`.alert` (triangle /!\\) | | | | | Non
`.cite` (bulle message) | | | | | Non
`.tick` (coche) | | | `.active` | | **Oui**
`.upvote` (pouce vers le haut) | | | `.voted` | | Non
`.downvote` (pour vers le bas) | | `.voted` | | | Non
`.lock` (cadenas) | `.blue` | | | | **Oui**
`.cross` (croix) | `.blue` | `.red` | | | **Oui**
`.pin` (punaise) | `.blue` | | | | **Oui**
`.arrow-right` (flèche vers la droite) | `.blue` | | | | **Oui**
`.star` (étoile) | `.blue` | | | `.yellow` | **Oui**


Le contenu en détail
--------------------

Le contenu peut être divers et varié, mais certaines parties sont communes. Il y a donc des structures génériques adaptables dans plusieurs cas.

### Flux de messages

Utilisable pour le forum, des commentaires, messagerie privée, etc. Se décompose comme suit :

```html
<article class="forum-message">
	<!-- À terme la div user suivante devra être une template à inclure pour avoir un affichage uniforme et centralisé -->
	<div class="user">
		<!-- Le lien vers le profil de l'utilisateur, sans oublier la classe avatar-link -->
		<a href="#" class="avatar-link">
			<!-- Avatar de l'utilisateur, sans oublier le alt vide et la classe avatar -->
			<img src="http://lorempicsum.com/up/60/60/9" alt="" class="avatar">
		</a>

		<!-- Le badge seulement si nécessaire -->
		<span class="badge staff">Staff</span>

		<!-- Métadonnées pour le staff/admin uniquement -->
		<div class="user-metadata">
			<a href="#" class="user-karma">0</a>
			<a href="#">IPs</a>
		</div>
	</div>

	<div class="message">
		<ul class="message-actions">
			<!-- Attention, ces liens sont à afficher aux personnes en ayant les droits uniquement -->
			<!-- Pas plus de 4 liens, sinon cela ne rentre plus sur mobile pour les staffeux -->
			<li><a href="#" class="ico-after view">Masquer</a></li>
			<li><a href="#" class="ico-after edit">Editer</a></li>
			<li><a href="#" class="ico-after alert">Signaler</a></li>
			<li><a href="#" class="ico-after cite">Citer</a></li>
		</ul>

		<div class="message-metadata">
			<a href="#" class="username"><!-- Nom de l'utilisateur --></a>
			<a href="#" class="date"><!-- Date (relative) du message --></a>
		</div>

		<div class="message-content">
			<!-- Le message formaté par le parseur markdown (avec chaque paragraphe dans un <p> etc.) -->
		</div>

		<div class="message-bottom">
			<p class="signature">
				<!-- Le texte de la signature, sans conteneur (pas de <p> ni de <div>) -->
			</p>
                	<div class="message-karma">
				<a href="#" class="tick ico-after">Cette réponse m'a aidé</a>
				<a href="#" class="upvote voted ico-after">+12</a>
				<a href="#" class="downvote ico-after">-2</a>
			</div>
		</div>
	</div>
</article>
```

### Formulaires

Il n'y aucune raison de générer un formulaire dans les templates, ceux-ci étant gérés par `crispy`.

Toutefois, voici la structure et les différentes classes CSS disponibles.

La balise `form` peut bénéficier de la classe `form-alone` qui centrera le formulaire et réduira sa largeur, utile pour les pages ayant des champs cours (connexion, inscription, ...).

Chaque champ doit se placer dans cette structure :

```html
<p>
    <label for="votreid">Texte</label>
    <input type="text" id="votreid" placeholder="Le placeholder n'est pas obligatoire">
</p>
```

Dans le cas d'une erreur, après retour de formulaire, il est possible de l'indiquer comme suit :

```html
<p>
	<label for="votreid">Texte</label>
	<input type="text" id="votreid" placeholder="Le placeholder n'est pas obligatoire" class="field-error">
	<span class="form-error">Message de l'erreur sur ce champ</span>
</p>
```

Les paragraphes peuvent être contenus dans des `fieldset` si nécessaire. N'oubliez pas de mettre une `legend` à chacun de vos `fieldset`.

#### Editeur markdown

Le seul "champ" un peu spécial est le textarea qui se verra agrémenté d'un tas d'outils d'aide à la rédaction du Markdown. Il devra simplement avoir la classe `md_editor` :

```html
<p>
	<label for="monediteur">Mon super éditeur</label>
	<textarea name="monediteur" id="monediteur" cols="30" rows="10" class="md_editor"></textarea>
</p>
```

Notez qu'il doit être contenu dans un paragraphe également.


### Tags

La liste des tags est une simple liste :

```html
<ul class="taglist">
	<li><a href="#">SitesWeb</a></li>
	<li><a href="#">JavaScript</a></li>
</ul>
```

Le `#` qui se place devant chaque tag est rajouté en CSS, inutile de le mettre ici.

Attention, la liste des tags se place **avant** la liste des auteurs s'il y en a une.


### Auteurs

Sur un article ou un tutoriels (et peut-être d'autres pages) pour afficher la liste des auteurs il faut utiliser la structure suivante : 

```html
<div class="authors content-wrapper">
	<span class="authors-label">Auteurs : </span>
	<ul>
		<!-- Répétez autant de fois que nécessaire ce modèle de <li> -->
		<li>
			<a href="lien-vers-le-profil">
				<!-- Le 'alt' vide est important, ne pas l’omettre -->
				<img src="http://lorempicsum.com/nemo/30/30/1" alt="" class="avatar">
				<!-- Nom de l'auteur 1 -->
				Toto
			</a>
		</li>
	</ul>
</div>
```

Attention, la liste des auteurs se place **après** la liste des tags s'il y en a une.


Barre latérale gauche
---------------------

Cette partie est relativement complexe, notamment car la sidebar est différente selon les supports mais que tout est géré par le CSS/JS. Il faut donc bien veiller à tout respecter et ne rien oublier.

### Les blocs de la sidebar

La barre latérale est divisible en un nombre infini de parties. Il est préférable de ne pas dépasser 3 blocs. Chaque bloc est construit de la façon suivante :

```html
<!-- Cette div est présente dans le but de décrire le comportement de ce bloc pour la sidebar mobile/tablette. -->
<div class="mobile-menu-bloc mobile-all-links mobile-show-ico" data-title="Actions sur ce sujet">
	<!-- Le titre de chaque bloc est obligatoire. Le span ayant la class wide ajoute du texte sur les écrans larges -->
	<h3>Actions <span class="wide">sur ce sujet</span></h3>
	
	<!-- Lorsqu'il n'y a pas de sous-titre, il faut ajouter la classe sidebar-standalone à la liste pour qu'elle soit correctement positionnée -->
	<ul class="sidebar-standalone">
		<!-- Les différents liens, le contenu de l'attribut class est facultatif. Il permet ici de rajouter une icône -->
		<li><a href="#" class="ico-after view blue">Suivre ce sujet</a></li>
		<li><a href="#" class="ico-after tick active">Marquer comme résolu</a></li>
	</ul>
</div>
```

Voici en détail l'utilité des classes et attributs de la div globale :

- `mobile-menu-bloc` créera un bloc dans la barre latérale mobile ;
- `mobile-all-links` signifie que tous les liens du bloc seront reportés dans la barre latérale ;
	- Il est possible de ne pas utiliser cette classe, et de rajouter la classe `mobile-menu-link` sur les liens de la liste à reporter dans la barre latérale mobile ;
	- Dans le cas où les liens sont sélectionnés un à un, il est préférable d'ajouter la classe `mobile-menu-hide` sur le bloc global, de façon à le cacher complètement. Par défaut, seuls les liens/blocs reportés (`mobile-menu-link` ou `mobile-all-links`) sont masqués.
- `mobile-show-ico` indique qu'il faut afficher les icônes dans la barre latérale mobile (dans leur version blanche, géré automatiquement). Veillez à vérifier que toutes les icônes utilisées soient disponibles (cf : le tableau plus haut sur les icônes).
- L'attribut `data-title` contient le titre du bloc qui sera affiché dans la sidebar mobile/tablette.

### Sommaires

Les pages qui possèdent un sommaire dans leur barre latérale doivent avoir la classe `sommaire` sur la balise `<aside>`.

Il est possible d'avoir un niveau de plus pour mettre des sous-liens. Pour ce faire, les sous-liens devront avoir la classe `mobile-menu-sublink`.

Tous les `<h4>` du sommaire (parties) doivent avoir un attribut `data-num` pour numéroter les chapitres (chiffres romains). Il en va de même pour les sous-parties, mais directement sur le lien (chiffres arabes).

### Accordéon

Pour rendre un bloc / toute la sidebar comme un accordéon, il suffit d'ajouter la classe `accordeon` sur le conteneur.

Les listes ayant un lien défini comme "current" (comme dans le sommaire d'un tutoriels) ne seront pas rétractée par défaut.

Voir l'exemple ci-dessous.

### Autres

Pour mettre en valeur un sujet non-lu ou le chapitre courant, utiliser la classe `unread` sur le lien concerné.

Dans certains cas, il n'y a pas besoin de sous-titre (niveau h4). Il faut donc ajouter la classe `sidebar-standalone` sur la liste (ul) pour que les marges s'ajustent correctement.

### Exemple

Exemple de code d'un sommaire, ayant une boite en dessous, à peu près tout ce qui est a été détaillé est utilisé ci-dessous :

```html
{% block sidebar %}
	<aside class="sidebar sommaire mobile-menu-hide">
		<!-- La classe accordeon va rendre le contenu de ce bloc tel un accordéon (basé sur les h4 + ul) -->
		<div class="mobile-menu-bloc accordeon" data-title="Sommaire du tutoriel">
			<h3>Sommaire</h3>
			<h4 data-num="I"><a href="#" class="mobile-menu-link">Les bases du JavaScript</a></h4>
			<ul>
				<li><a href="#" data-num="1" class="mobile-menu-link mobile-menu-sublink">Lorem ipsum dolor sit amet.</a></li>
				<li><a href="#" data-num="2" class="mobile-menu-link mobile-menu-sublink">Lorem ipsum dolor.</a></li>
			</ul>
			<h4 data-num="II"><a href="#" class="mobile-menu-link">Modelez vos pages web</a></h4>
			<!-- Ce <ul> ne sera pas rétracté car il possède un <li> qui a la classe 'current' -->
			<ul>
				<li class="current">
					<a href="#" data-num="1" class="mobile-menu-link mobile-menu-sublink unread">Manipuler le code HTML (Partie 1/2)</a>
					<ul class="mobile-menu-bloc mobile-all-links" data-title="Sommaire du chapitre">
						<li><a href="#">Naviguer entre les noeuds</a></li>
						<li><a href="#">Créer et insérer des éléments</a></li>
						<li><a href="#">Notions sur les références</a></li>
					</ul>
				</li>
				<li><a href="#" data-num="2" class="mobile-menu-link mobile-menu-sublink">Lorem ipsum dolor.</a></li>
				<li><a href="#" data-num="3" class="mobile-menu-link mobile-menu-sublink">Lorem ipsum dolor sit.</a></li>
				<li><a href="#" data-num="4" class="mobile-menu-link mobile-menu-sublink">Lorem ipsum dolor sit amet.</a></li>
			</ul>
		</div>

		<h3>Validation</h3>
		<ul class="sidebar-standalone mobile-menu-bloc mobile-all-links mobile-show-ico" data-title="Validation">
			<li><a href="#" class="ico-after arrow-right blue">Version hors ligne</a></li>
			<li><a href="#" class="ico-after blue">Historique</a></li>
		</ul>
	</aside>
{% endblock %}
```

--------------

La suite à venir...