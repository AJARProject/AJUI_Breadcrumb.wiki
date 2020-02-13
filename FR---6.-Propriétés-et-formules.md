# Liste des propriétés

Un BreadCrumb possède un ensemble de propriétés qui vont permettre de définir sa représentation et ses interactions avec le formulaire hôte. Dans ce chapitre, nous allons passer en revue les différentes propriétés existantes accessibles par une formule faisant office de **Setter** ou de **Getter** . 

Pour utiliser une formule en mode **Getter**, vous devez l'appeler sans paramètres, sauf quand le premier paramètre est une constante du composant (paramètre obligatoire)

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

| Nom | Type |  Par défaut | Formule | Paramètres | Description |
| --- | :---: |  :---: | :---: | --- | --- |
| **name** | string | chaîne vide | Name | - Nom de l’objet de formulaire  (string) | Nom du Breadcrumb et donc de l’objet de formulaire image. |
| **model** | string | arrow | Model | - Nom du modèle  (string) | Modèle à utiliser :<br>* simple <br>* arrow <br>* groupedButtons |
| **rtl** | boolean | False | RTL | - Disposition des sections (boolean) | Les sections sont générées de droite à gauche (right to left) |
| **maxSectionToDraw** | longint | -1 | MaxSectionToDraw | - Nombre maximum de sections à afficher (longint) | Nombre maximal de section à afficher. Sans limite correspond à -1 qui est la valeur par défaut. Il est possible d'afficher moins de sections que celles créées. |

<br>

## Boxes

Propriétés liées au conteneur se trouvant au deuxième niveau de l’objet : MyBC.breadCrumb.**box**

| Nom | Type |  Par défaut | Formule | Paramètres | Description |
| --- | :---: |  :---: | :---: | --- | --- |
| **bgColor** | string | #F0EEF1 | BgColor | - Couleur de fond (string) | Couleur de l’arrière-plan. Il est possible de définir un taux d’opacité (%) (Ex: black:80 - noir avec une opacité de 80%). |
| **centered** | boolean | False | IsCentered | - Centrage automatique (boolean) | Permet de centrer le Breadcrumb par rapport à la position et la taille de l’objet image définit dans l’éditeur de formulaire. Ne s’applique que si dynamicSize est activé. |
| **dynamicSize** | boolean | True | IsDynamicSize | - Dimensionnement automatique (boolean) | Dimensionne la largeur du Breadcrumb automatiquement en fonction de la taille des sections.   |
| **height** | longint | -1 | BoxHeight | - Hauteur du conteneur (longint) | Hauteur du Breadcrumb. Si valeur -1 alors il prend comme hauteur celle définie dans l’éditeur de formulaire. |
| **width** | longint | -1 | BoxWidth | - Largeur du conteneur  (longint) | Largeur du Breadcrumb. Si valeur -1 alors il prend comme largeur celle définie dans l’éditeur de formulaire. |

<br>

## Box corner radius

Propriétés liées aux angles du conteneur se trouvant au troisième niveau de l’objet : MyBC. breadCrumb.box.**cornerRadius**

| Nom | Type |  Par défaut | Formule | Paramètres | Description |
| --- | :---: |  :---: | :---: | --- | --- |
| **left** | longint | 5 | CornerRadiusLeft | - Valeur du rayon côté gauche du conteneur (longint) | Valeur du rayon appliqué aux angles du côté gauche. |
| **right** | longint | 5 | CornerRadiusRight | - Valeur du rayon côté droit du conteneur (longint) | Valeur du rayon appliqué aux angles du côté droit. |

<br>

## Box border

Propriétés liées à la bordure du conteneur se trouvant au troisième niveau de l’objet : MyBC. breadCrumb.box.**border**

| Nom | Type |  Par défaut | Formule | Paramètres | Description |
| --- | :---: |  :---: | :---: | --- | --- |
| **color** | string | black | BorderColor | - Couleur de la bordure (string) | Couleur de la bordure du container. Il est possible de définir un taux d’opacité (%) (Ex: black:80 - noir avec une opacité de 80%). |
| **size** | longint | 2 | BorderSize | - Taille de la bordure (longint) | Taille de la bordure du container. |

<br>

## Box padding

Propriétés liées aux paddings du conteneur se trouvant au troisième niveau de l’objet : MyBC. breadCrumb.box.**padding**

| Nom | Type |  Par défaut | Formule | Paramètres | Description |
| --- | :---: |  :---: | :---: | --- | --- |
| **horizontal** | longint | 0 | PaddingH | - Padding horizontal (longint) | Padding horizontal. |
| **vertical** | longint | 0 | PaddingV | - Padding vertical (longint) | Padding vertical. |

<br>

## Divider

Propriétés du séparateur se trouvant au deuxième niveau de l’objet : MyBC.breadCrumb.**divider**

| Nom | Type |  Par défaut | Formule | Paramètres | Description |
| --- | :---: |  :---: | :---: | --- | --- |
| **margin** | longint | 0 | DividerMargin | - Marge du divider  (longint) | Marge du divider. |
| **text** | string | \> | Divider | - Séparateur (string) | Caractère(s) à utiliser comme séparateur pour le modèle simple. |

<br>

## Divider font

Propriétés du séparateur pour le modèle simple se trouvant au troisième niveau de l’objet : MyBC. breadCrumb. divider.**font**

| Nom | Type |  Par défaut | Formule | Paramètres | Description |
| --- | :---: |  :---: | :---: | --- | --- |
| **color** | string | blue | DividerFontColor | - Couleur de police  (string) | Couleur du séparateur. Il est possible de définir un taux d’opacité (%) (Ex: black:80 - noir avec une opacité de 80%). |
| **name** | string | Arial | DividerFontName | - Nom de police  (string) | Nom de la police à utiliser. Plusieurs polices peuvent être définies en les séparant par une virgule sans espace. Le composant recherchera la première police utilisable par rapport à votre OS.<br><br>Attention, certaines polices abaissent certain caractères et donc ceux-ci ne pourront pas être verticalement centrés au niveau du Breadcrumb. |
| **size** | longint | 24 | DividerFontSize | - Taille de police (longint) | Taille du séparateur. |
| **style** | string | none | DividerFontStyle | - Style de police  (string) | Style à appliquer au séparateur. Disponible :<br>* bold<br>* italic<br>* underline<br>* strikethrough<br><br> Il est possible d’utiliser plusieurs styles en les séparant par une virgule sans espace. |

<br>

## Divider arrow

Propriétés pour le modèle arrow se trouvant au troisième niveau de l’objet : MyBC. breadCrumb. divider.**arrow**

| Nom | Type |  Par défaut | Formule | Paramètres | Description |
| --- | :---: |  :---: | :---: | --- | --- |
| **borderSize** | longint | 4 | ArrowBorderSize | - Épaisseur de la flèche (longint) | Épaisseur de la flèche. |
| **color** | string | #0048AA | ArrowColor | - Couleur de la flèche  (string) | Couleur de la flèche. Il est possible de définir un taux d’opacité (%) (Ex: black:80 - noir avec une opacité de 80%). |
| **firstSectionWithArrow** | boolean | True | IsFirstSectionWithArrow | - Flèche à la première section  (boolean) | Si faux, la largeur de la flèche est à zéro pour la première section. |
| **lastSectionWithArrow** | boolean | False | IsLastSectionWithArrow | - Flèche à la dernière section (boolean) | Si faux, la largeur de la flèche est à zéro pour la dernière section. |
| **paddingH** | longint | 16 | ArrowPaddingH | - Padding de la section (longint) | Padding horizontal appliqué au niveau du contenu de la section dans un modèle arrow. |
| **width** | string | 50% | ArrowWidth | - Largeur de la flèche (longint) | Largeur de la flèche. |

<br>

## Section types

Propriétés liées aux états et types de section se trouvant au cinquième niveau de l’objet : MyBC. breadCrumb. **sectionTypes[Type][State]**

| Nom | Type |  Par défaut | Formule | Paramètres | Description |
| --- | :---: |  :---: | :---: | --- | --- |
| **bgColor** | string | D4E3FE | SectionBgColor | - Type et état (constante)<br>- Couleur de fond (string) | Couleur de l’arrière-plan. Il est possible de définir un taux d’opacité (%) (Ex: black:80 - noir avec une opacité de 80%). |
| **borderColor** | string | black| SectionBorderColor | - Type et état (constante)<br>- Couleur de bordure (string) | Couleur de la bordure. |
| **borderSize** | longint | 0 | SectionBorderSize | - Type et état (constante)<br>- Taille de bordure (longint) | Taille de la bordure. |
| **fontColor** | string | #0148AA | SectionFontColor | - Type et état (constante)<br>- Couleur de police (string) | Couleur de la police. Il est possible de définir un taux d’opacité (%) (Ex: black:80 - noir avec une opacité de 80%). |
| **fontName** | string | Arial | SectionFontName | - Type et état (constante)<br>- Nom de police (string) | Nom de la police. |
| **fontSize** | longint | 12 | SectionFontSize | - Type et état (constante)<br>- Taille de police (longint) | Taille de la police. |
| **fontStyle** | string | none | SectionFontStyle | - Type et état (constante)<br>- Style de police (string) | Style de la police. Disponible :<br>* bold<br>* italic<br>* underline<br>* strikethrough<br><br> Il est possible d’utiliser plusieurs styles en les séparant par une virgule sans espace. |
| **pictureOpacity** | longint | 100 | PictureOpacity | - Type et état (constante)<br>- Pourcentage d'opacité (longint) | Pourcentage d’opacité des images. |
| **replacingColor** | string | chaîne vide | ReplacingColor | - Type et état (constante)<br>- Couleur de remplacement (string) | Couleur devant remplacer la couleur actuelle dans une image de type SVG. |