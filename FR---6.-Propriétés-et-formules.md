# Liste des propriétés

Un BreadCrumb possède un ensemble de propriétés qui vont permettre de définir sa représentation et ses interactions avec le formulaire hôte. Dans ce chapitre, nous allons passer en revue les différentes propriétés existantes accessibles par une formule faisant office de **Setter** ou de **Getter** . 

:warning: Pour utiliser une formule en mode **Getter**, vous devez l'appeler sans paramètres, sauf quand le premier paramètre est une constante du composant (paramètre obligatoire)

Toutes les formules pourront être appelées au premier niveau de l’objet. 

Concernant les propriétés touchant aux couleurs, vous pouvez leur passer un code couleur sous forme d'une chaîne CSS ( Exemple: "blue" ou "#0000FF" ou "rgb(0,0,255)" )

```
$color:="blue:80"
$color:="#0000FF:80" 
$color:="rgb(0,0,255):80" 
```

Par défaut le facteur d'opacité appliqué aux couleurs est de 100%. Pour changer cette valeur à 80 % il suffit d'ajouter cette valeur à la chaîne définissant la couleur en la séparant par le caractère deux points". (Exemple : "blue:80)

Il est recommandé de ne pas modifier manuellement les propriétés dont les valeurs ne sont pas définies par des formules, car elles sont gérées en interne par le composant. Les propriétés liées aux sections seront traitées dans le chapitre de gestion des sections.


## Global

Propriétés globales se trouvant au deuxième niveau de l’objet : MyBC.breadCrumb.**global**

|  Formule | Description |
| --- | --- |
| **Name** -> string<br>_Par défaut_ : chaîne vide<br>_Paramètre_ :<br> * Nom de l’objet de formulaire  (string) | Nom du Breadcrumb et donc de l’objet de formulaire image. |
| **Model** -> string<br>_Par défaut_ : arrow<br>_Paramètre_ :<br> * Nom du modèle  (string) | Modèle à utiliser :<br>* simple <br>* arrow <br>* groupedButtons |
| **RTL** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Disposition des sections (boolean) | Les sections sont générées de droite à gauche (right to left) |
| **MaxSectionToDraw** -> longint<br>_Par défaut_ : -1<br>_Paramètre_ :<br> * Nombre maximum de sections à afficher (longint) | Nombre maximal de section à afficher. Sans limite correspond à -1 qui est la valeur par défaut. Il est possible d'afficher moins de sections que celles créées. |

<br>

## Boxes

Propriétés liées au conteneur se trouvant au deuxième niveau de l’objet : MyBC.breadCrumb.**box**

| Formule | Description |
| --- | --- |
| **BgColor** -> string<br>_Par défaut_ : #F0EEF1<br>_Paramètre_ :<br> * Couleur de fond (string) | Couleur de l’arrière-plan. Il est possible de définir un taux d’opacité (%) (Ex: black:80 - noir avec une opacité de 80%). |
| **IsCentered** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Centrage automatique (boolean) | Permet de centrer le Breadcrumb par rapport à la position et la taille de l’objet image définit dans l’éditeur de formulaire. Ne s’applique que si dynamicSize est activé. |
| **IsDynamicSize** -> boolean<br>_Par défaut_ : True<br>_Paramètre_ :<br> * Dimensionnement automatique (boolean) | Dimensionne la largeur du Breadcrumb automatiquement en fonction de la taille des sections.   |
| **BoxHeight** -> longint<br>_Par défaut_ : -1<br>_Paramètre_ :<br> * Hauteur du conteneur (longint) | Hauteur du Breadcrumb. Si valeur -1 alors il prend comme hauteur celle définie dans l’éditeur de formulaire. |
| **BoxWidth** -> longint<br>_Par défaut_ : -1<br>_Paramètre_ :<br> * Largeur du conteneur  (longint) | Largeur du Breadcrumb. Si valeur -1 alors il prend comme largeur celle définie dans l’éditeur de formulaire. |

<br>

## Box corner radius

Propriétés liées aux angles du conteneur se trouvant au troisième niveau de l’objet : MyBC. breadCrumb.box.**cornerRadius**

| Formule | Description |
| --- | --- |
| **CornerRadiusLeft** -> longint<br>_Par défaut_ : 5<br>_Paramètre_ :<br> * Valeur du rayon côté gauche du conteneur (longint) | Valeur du rayon appliqué aux angles du côté gauche. |
| **CornerRadiusRight** -> longint<br>_Par défaut_ : 5<br>_Paramètre_ :<br> * Valeur du rayon côté droit du conteneur (longint) | Valeur du rayon appliqué aux angles du côté droit. |

<br>

## Box border

Propriétés liées à la bordure du conteneur se trouvant au troisième niveau de l’objet : MyBC. breadCrumb.box.**border**

| Formule | Description |
| --- | --- |
| **BorderColor** -> string<br>_Par défaut_ : black<br>_Paramètre_ :<br> * Couleur de la bordure (string) | Couleur de la bordure du container. Il est possible de définir un taux d’opacité (%) (Ex: black:80 - noir avec une opacité de 80%). |
| **BorderSize** -> longint<br>_Par défaut_ : 2<br>_Paramètre_ :<br> * Taille de la bordure (longint) | Taille de la bordure du container. |

<br>

## Box padding

Propriétés liées aux paddings du conteneur se trouvant au troisième niveau de l’objet : MyBC. breadCrumb.box.**padding**

| Formule | Description |
| --- | --- |
| **PaddingH** -> longint<br>_Par défaut_ : 0<br>_Paramètre_ :<br> * Padding horizontal (longint) | Padding horizontal. |
| **PaddingV** -> longint<br>_Par défaut_ : 0<br>_Paramètre_ :<br> * Padding vertical (longint) | Padding vertical. |

<br>

## Divider

Propriétés du séparateur se trouvant au deuxième niveau de l’objet : MyBC.breadCrumb.**divider**

| Formule | Description |
| --- | --- |
| **DividerMargin** -> longint<br>_Par défaut_ : 0<br>_Paramètre_ :<br> * Marge du divider  (longint) | Marge du divider. |
| **Divider** -> string<br>_Par défaut_ : \><br>_Paramètre_ :<br> * Séparateur (string) | Caractère(s) à utiliser comme séparateur pour le modèle simple. |

<br>

## Divider font

Propriétés du séparateur pour le modèle simple se trouvant au troisième niveau de l’objet : MyBC. breadCrumb. divider.**font**

| Formule | Description |
| --- | --- |
| **DividerFontColor** -> string<br>_Par défaut_ : blue<br>_Paramètre_ :<br> * Couleur de police  (string) | Couleur du séparateur. Il est possible de définir un taux d’opacité (%) (Ex: black:80 - noir avec une opacité de 80%). |
| **DividerFontName** -> string<br>_Par défaut_ : Arial<br>_Paramètre_ :<br> * Nom de police  (string) | Nom de la police à utiliser. Plusieurs polices peuvent être définies en les séparant par une virgule sans espace. Le composant recherchera la première police utilisable par rapport à votre OS.<br><br>Attention, certaines polices abaissent certain caractères et donc ceux-ci ne pourront pas être verticalement centrés au niveau du Breadcrumb. |
| **DividerFontSize** -> longint<br>_Par défaut_ : 24<br>_Paramètre_ :<br> * Taille de police (longint) | Taille du séparateur. |
| **DividerFontStyle** -> string<br>_Par défaut_ : none<br>_Paramètre_ :<br> * Style de police  (string) | Style à appliquer au séparateur. Disponible :<br>* bold<br>* italic<br>* underline<br>* strikethrough<br><br> Il est possible d’utiliser plusieurs styles en les séparant par une virgule sans espace. |

<br>

## Divider arrow

Propriétés pour le modèle arrow se trouvant au troisième niveau de l’objet : MyBC. breadCrumb. divider.**arrow**

| Formule | Description |
| --- | --- |
| **ArrowBorderSize** -> longint<br>_Par défaut_ : 4<br>_Paramètre_ :<br> * Épaisseur de la flèche (longint) | Épaisseur de la flèche. |
| **ArrowColor** -> string<br>_Par défaut_ : #0048AA<br>_Paramètre_ :<br> * Couleur de la flèche  (string) | Couleur de la flèche. Il est possible de définir un taux d’opacité (%) (Ex: black:80 - noir avec une opacité de 80%). |
| **IsFirstSectionWithArrow** -> boolean<br>_Par défaut_ : True<br>_Paramètre_ :<br> * Flèche à la première section  (boolean) | Si faux, la largeur de la flèche est à zéro pour la première section. |
| **IsLastSectionWithArrow** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Flèche à la dernière section (boolean) | Si faux, la largeur de la flèche est à zéro pour la dernière section. |
| **ArrowPaddingH** -> longint<br>_Par défaut_ : 16<br>_Paramètre_ :<br> * Padding de la section (longint) | Padding horizontal appliqué au niveau du contenu de la section dans un modèle arrow. |
| **ArrowWidth** -> string<br>_Par défaut_ : 50%<br>_Paramètre_ :<br> * Largeur de la flèche (string) | Largeur de la flèche. Vous pouvez passer une valeur en pixel ou en pourcentage (exemple : 50% ou 20px) |

<br>

## Section types

Propriétés liées aux états et types de section se trouvant au cinquième niveau de l’objet : MyBC. breadCrumb. **sectionTypes[Type][State]**

| Formule | Description |
| --- | --- |
| **SectionBgColor** -> string<br>_Par défaut_ : #D4E3FE<br>_Paramètre_ :<br> * Type et état (constante)<br> * Couleur de fond (string) | Couleur de l’arrière-plan. Il est possible de définir un taux d’opacité (%) (Ex: black:80 - noir avec une opacité de 80%). |
| **SectionBorderColor** -> string<br>_Par défaut_ : black<br>_Paramètre_ :<br> * Type et état (constante)<br> * Couleur de bordure (string) | Couleur de la bordure. |
| **SectionBorderSize** -> longint<br>_Par défaut_ : 0<br>_Paramètre_ :<br> * Type et état (constante)<br> * Taille de bordure (longint) | Taille de la bordure. |
| **SectionFontColor** -> string<br>_Par défaut_ : #0148AA<br>_Paramètre_ :<br> * Type et état (constante)<br> * Couleur de police (string) | Couleur de la police. Il est possible de définir un taux d’opacité (%) (Ex: black:80 - noir avec une opacité de 80%). |
| **SectionFontName** -> string<br>_Par défaut_ : Arial<br>_Paramètre_ :<br> * Type et état (constante)<br> * Nom de police (string) | Nom de la police. |
| **SectionFontSize** -> longint<br>_Par défaut_ : 12<br>_Paramètre_ :<br> * Type et état (constante)<br> * Taille de police (longint) | Taille de la police. |
| **SectionFontStyle** -> string<br>_Par défaut_ : none<br>_Paramètre_ :<br> * Type et état (constante)<br> * Style de police (string) | Style de la police. Disponible :<br>* bold<br>* italic<br>* underline<br>* strikethrough<br><br> Il est possible d’utiliser plusieurs styles en les séparant par une virgule sans espace. |
| **PictureOpacity** -> longint<br>_Par défaut_ : 100<br>_Paramètre_ :<br> * Type et état (constante)<br>- Pourcentage d'opacité (longint) | Pourcentage d’opacité des images. |
| **ReplacingColor** -> string<br>_Par défaut_ : chaîne vide<br>_Paramètre_ :<br> * Type et état (constante)<br> * Couleur de remplacement (string) | Couleur devant remplacer la couleur actuelle dans une image de type SVG. |