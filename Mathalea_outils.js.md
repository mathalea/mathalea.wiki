## Functions

<dl>
<dt><a href="#liste_de_question_to_contenu">liste_de_question_to_contenu(argument)</a></dt>
<dd><p>Utilise this.liste_questions et this.liste_corrections pour remplir this.contenu et this.contenu_correction</p>
<p>La liste des questions devient une liste HTML ou LaTeX avec html_enumerate() ou tex_enumerate()</p>
</dd>
<dt><a href="#liste_de_question_to_contenu_sans_numero">liste_de_question_to_contenu_sans_numero(argument)</a></dt>
<dd><p>Utilise this.liste_questions et this.liste_corrections pour remplir this.contenu et this.contenu_correction</p>
<p>La liste des questions devient une liste HTML ou LaTeX avec html_ligne() ou tex_paragraphe()</p>
</dd>
<dt><a href="#creer_couples">creer_couples(E1, E2, nombre_de_couples_min)</a></dt>
<dd><p>Créé tous les couples possibles avec un élément de E1 et un élément de E2.
L&#39;ordre est pris en compte, donc on pourra avoir (3,4) et (4,3).
Si le nombre de couples possibles est inférieur à nombre_de_couples_min alors
    on concatène 2 fois la même liste mais avec des ordres différents.</p>
</dd>
<dt><a href="#randint">randint(min, max, liste)</a></dt>
<dd><p>Choisit un nombre au hasard entre min et max sans appartenir à liste_a_eviter.</p>
</dd>
<dt><a href="#enleve_element">enleve_element(liste, element)</a></dt>
<dd><p>Enlève toutes les occurences d&#39;un élément d&#39;un tableau donné</p>
</dd>
<dt><a href="#choice">choice(liste, liste_a_eviter)</a></dt>
<dd><p>Retourne un élément au hasard de la liste sans appartenir à une liste donnée</p>
</dd>
<dt><a href="#range1">range1(max, liste)</a></dt>
<dd><p>Créé un tableau avec toutes les valeurs de 1 à max sauf celle de la liste à éviter</p>
</dd>
<dt><a href="#compare_fractions">compare_fractions()</a></dt>
<dd><p>Fonction de comparaison à utiliser avec tableau.sort(compare_fractions)</p>
<p>Le tableau doit être du type <code>[[num,den],[num2,den2]]</code></p>
</dd>
<dt><a href="#rien_si_1">rien_si_1()</a></dt>
<dd><p>N&#39;écrit pas un nombre s&#39;il est égal à 1</p>
</dd>
<dt><a href="#ecriture_nombre_relatif">ecriture_nombre_relatif()</a></dt>
<dd><p>Ajoute les parenthèses et le signe</p>
</dd>
<dt><a href="#ecriture_algebrique">ecriture_algebrique()</a></dt>
<dd><p>Ajoute le + devant les nombres positifs</p>
</dd>
<dt><a href="#ecriture_parenthese_si_negatif">ecriture_parenthese_si_negatif()</a></dt>
<dd><p>Ajoute des parenthèses aux nombres négatifs</p>
</dd>
<dt><a href="#signe">signe()</a></dt>
<dd><p>Retourne le signe d&#39;un nombre</p>
</dd>
<dt><a href="#somme_des_chiffre">somme_des_chiffre()</a></dt>
<dd><p>Retourne un string avec la somme des chiffres</p>
</dd>
<dt><a href="#arrondi">arrondi()</a></dt>
<dd><p>Retourne l&#39;arrondi (par défaut au centième près)</p>
</dd>
<dt><a href="#abs">abs()</a></dt>
<dd><p>Renvoit la valeur absolue</p>
</dd>
<dt><a href="#arrondi_virgule">arrondi_virgule()</a></dt>
<dd><p>Retourne un arrondi sous la forme d&#39;un string avec une virgule comme séparateur décimal</p>
</dd>
<dt><a href="#pgcd">pgcd()</a></dt>
<dd><p>Renvoit le PGCD de deux nombres</p>
</dd>
<dt><a href="#ppcm">ppcm()</a></dt>
<dd><p>Renvoit le PPCM de deux nombres</p>
</dd>
<dt><a href="#fraction_simplifiee">fraction_simplifiee()</a></dt>
<dd><p>Retourne le numérateur et le dénominateur de la fraction passée en argument sous la forme (numérateur,dénominateur)réduite au maximum dans un tableau [numérateur,dénominateur]</p>
</dd>
<dt><a href="#tex_fraction_reduite">tex_fraction_reduite()</a></dt>
<dd><p>Retourne le code LaTeX d&#39;une fraction simplifiée ou d&#39;un nombre entier</p>
</dd>
<dt><a href="#simplification_de_fraction_avec_etapes">simplification_de_fraction_avec_etapes()</a></dt>
<dd><p>Simplifie une fraction en montrant les étapes
Le résultat est un string qui doit être entouré de $ pour le mode mathématiques</p>
</dd>
<dt><a href="#quatrieme_proportionnelle">quatrieme_proportionnelle()</a></dt>
<dd><p>Retourne la quatrième proportionnelle de 3 nombres en fonction d&#39;une précision demandée
Le résultat est un string qui doit être entouré de $ pour le mode mathématiques</p>
</dd>
<dt><a href="#obtenir_liste_facteurs_premiers">obtenir_liste_facteurs_premiers()</a></dt>
<dd><p>Donne la liste des facteurs premiers d&#39;un nombre</p>
</dd>
<dt><a href="#calcul">calcul()</a></dt>
<dd><p>Utilise Algebrite pour s&#39;assurer qu&#39;il n&#39;y a pas d&#39;erreur dans les calculs avec des décimaux
Le 2e argument facultatif permet de préciser l&#39;arrondi souhaité</p>
</dd>
<dt><a href="#tex_nombrec">tex_nombrec()</a></dt>
<dd><p>Utilise Algebrite pour s&#39;assurer qu&#39;il n&#39;y a pas d&#39;erreur dans les calculs avec des décimaux et retourne un string avec la virgule comme séparateur décimal</p>
</dd>
<dt><a href="#somme_des_termes_par_signe">somme_des_termes_par_signe()</a></dt>
<dd><p>Renvoit un tableau (somme des termes positifs, somme des termes négatifs)</p>
</dd>
<dt><a href="#polygone">polygone()</a></dt>
<dd><p>Créé un string de nbsommets caractères dans l&#39;ordre alphabétique et en majuscule qui ne soit pas dans la liste donnée en 2e argument</p>
</dd>
<dt><a href="#est_deja_donne">est_deja_donne()</a></dt>
<dd><p>Vérifie dans une liste si un élément commence par premiersommet et renvoit true si c&#39;est le cas</p>
</dd>
<dt><a href="#lettre_depuis_chiffre">lettre_depuis_chiffre()</a></dt>
<dd><p>Renvoit une lettre majuscule depuis un nombre compris entre 1 et 702</p>
</dd>
<dt><a href="#lettre_minuscule_depuis_chiffre">lettre_minuscule_depuis_chiffre()</a></dt>
<dd><p>Renvoit une lettre majuscule depuis un nombre compris entre 1 et 702</p>
</dd>
<dt><a href="#minToHoraire">minToHoraire()</a></dt>
<dd></dd>
<dt><a href="#minToHour">minToHour()</a></dt>
<dd></dd>
<dt><a href="#prenomF">prenomF()</a></dt>
<dd><p>Renvoit un prénom féminin au hasard</p>
</dd>
<dt><a href="#prenomM">prenomM()</a></dt>
<dd><p>Renvoit un prénom masculin au hasard</p>
</dd>
<dt><a href="#prenom">prenom()</a></dt>
<dd><p>Renvoit un prénom au hasard</p>
</dd>
<dt><a href="#tirer_les_des">tirer_les_des(nombre_tirages, nombre_faces, nombre_des)</a></dt>
<dd><p>Renvoit un tableau avec les résultats des tirages successifs</p>
</dd>
<dt><a href="#liste_de_notes">liste_de_notes(nombre_notes, note_min, note_max)</a></dt>
<dd><p>Renvoit un tableau de nombres</p>
</dd>
<dt><a href="#jours_par_mois">jours_par_mois(n)</a></dt>
<dd><p>Renvoit le nombre de jour d&#39;un mois donné</p>
</dd>
<dt><a href="#un_mois_de_temperature">un_mois_de_temperature(base)</a></dt>
<dd><p>Renvoit un tableau de températures</p>
</dd>
<dt><a href="#nom_du_mois">nom_du_mois(n)</a></dt>
<dd><p>Renvoit le nom du mois</p>
</dd>
<dt><a href="#tex_enumerate">tex_enumerate()</a></dt>
<dd><ul>
<li>Retourne un environnement LaTeX enumerate à partir d&#39;une liste.</li>
<li><code>&lt;br&gt;</code>est remplacé par un saut de paragraphe</li>
<li><code>&lt;br&gt;&lt;br&gt;</code> est remplacé par un saut de paragraphe et un medskip</li>
<li>L&#39;espacement est généré avec spacing</li>
</ul>
</dd>
<dt><a href="#tex_enumerate_sans_numero">tex_enumerate_sans_numero()</a></dt>
<dd><ul>
<li>Retourne un environnement LaTeX enumerate à partir d&#39;une liste sans afficher les numéros.</li>
<li><code>&lt;br&gt;</code> est remplacé par un saut de paragraphe</li>
<li><code>&lt;br&gt;&lt;br&gt;</code> est remplacé par un saut de paragraphe et un medskip</li>
<li>L&#39;espacement est généré avec spacing</li>
</ul>
</dd>
<dt><a href="#tex_paragraphe">tex_paragraphe()</a></dt>
<dd><ul>
<li>Concatène les éléments d&#39;une liste avec un saut de ligne entre chaque élément</li>
<li><code>&lt;br&gt;</code> est remplacé par un saut de paragraphe</li>
<li><code>&lt;br&gt;&lt;br&gt;</code> est remplacé par un saut de paragraphe et un medskip</li>
</ul>
</dd>
<dt><a href="#html_enumerate">html_enumerate(liste, spacing)</a></dt>
<dd><p>Renvoit une liste HTML à partir d&#39;une liste</p>
</dd>
<dt><a href="#html_ligne">html_ligne(liste, spacing)</a></dt>
<dd><p>Renvoit un div HTML à partir d&#39;une liste découpée par des sauts de ligne</p>
</dd>
<dt><a href="#tex_multicols">tex_multicols()</a></dt>
<dd><p>Renvoit un environnent LaTeX multicolonnes</p>
</dd>
<dt><a href="#html_consigne">html_consigne()</a></dt>
<dd><p>Renvoit la consigne en titre 4</p>
</dd>
<dt><a href="#tex_consigne">tex_consigne()</a></dt>
<dd><p>Renvoit \exo{consigne}</p>
</dd>
<dt><a href="#tex_nombre">tex_nombre()</a></dt>
<dd><p>Renvoit un nombre dans le format français (séparateur de classes)</p>
</dd>
<dt><a href="#string_nombre">string_nombre()</a></dt>
<dd><p>Renvoit un nombre dans le format français (séparateur de classes) version sans Katex (pour les SVG)</p>
</dd>
<dt><a href="#mise_en_evidence">mise_en_evidence()</a></dt>
<dd><p>Met en couleur verte si sortie HTML et en rouge si sortie PDF</p>
</dd>
<dt><a href="#texte_en_couleur">texte_en_couleur(texte, couleur)</a></dt>
<dd><p>Met en couleur un texte</p>
</dd>
<dt><a href="#texte_en_couleur_et_gras">texte_en_couleur_et_gras(texte, couleur)</a></dt>
<dd><p>Met en couleur et gras un texte</p>
</dd>
<dt><a href="#href">href(texte, URL)</a></dt>
<dd><p>Affiche un lien vers une URL</p>
</dd>
<dt><a href="#tex_prix">tex_prix()</a></dt>
<dd><p>Pour bien afficher les centimes avec 2 chiffres après la virgule</p>
</dd>
<dt><a href="#nombre_de_chiffres_dans_la_partie_decimale">nombre_de_chiffres_dans_la_partie_decimale()</a></dt>
<dd><p>Renvoit le nombre de chiffres de la partie décimale</p>
</dd>
<dt><a href="#tex_fraction_signe">tex_fraction_signe()</a></dt>
<dd><p>Écrit une fraction avec - devant si le numérateur ou le dénominateur est négatif</p>
</dd>
<dt><a href="#tex_fraction_parentheses">tex_fraction_parentheses()</a></dt>
<dd><p>Met de grandes parenthèses autour de la fraction a/b si besoin pour inclure une fraction dans une expresion en fonction du signe</p>
</dd>
<dt><a href="#obtenir_liste_fractions_irreductibles">obtenir_liste_fractions_irreductibles()</a></dt>
<dd><p>Retourne une liste de fractions irréductibles</p>
</dd>
<dt><a href="#obtenir_liste_nombres_premiers">obtenir_liste_nombres_premiers()</a></dt>
<dd><p>Retourne la liste des nombres premiers inférieurs à 300</p>
</dd>
<dt><a href="#decomposition_facteurs_premiers">decomposition_facteurs_premiers()</a></dt>
<dd><p>Retourne le code LaTeX de la décomposition en produit de facteurs premiers d&#39;un nombre</p>
</dd>
<dt><a href="#liste_des_diviseurs">liste_des_diviseurs()</a></dt>
<dd><p>Retourne la liste des diviseurs d&#39;un entier</p>
</dd>
<dt><a href="#tex_fraction">tex_fraction()</a></dt>
<dd><p>Retourne le code LaTeX d&#39;une fraction a/b</p>
</dd>
<dt><a href="#tex_texte">tex_texte()</a></dt>
<dd><p>Écrit du texte en mode mathématiques</p>
</dd>
<dt><a href="#itemize">itemize()</a></dt>
<dd><p>Retourne un environnement LaTeX itemize à partir d&#39;une liste</p>
</dd>
<dt><a href="#MG32_modifie_figure">MG32_modifie_figure()</a></dt>
<dd><p>Récupère le code JS d&#39;un exercice qui modifie les valeurs d&#39;une figure MG32 et actualise la figure</p>
</dd>
<dt><a href="#MG32_modifie_toutes_les_figures">MG32_modifie_toutes_les_figures()</a></dt>
<dd><p>Actualise toutes les figures MG32 avec les nouvelles valeurs</p>
</dd>
<dt><a href="#MG32_ajouter_figure">MG32_ajouter_figure()</a></dt>
<dd><p>Ajoute une figure MG32 dans le code HTML de la page</p>
</dd>
<dt><a href="#MG32_tracer_toutes_les_figures">MG32_tracer_toutes_les_figures()</a></dt>
<dd><p>Pour chaque figure on récupère une promesse de chargement, 
on lance tout en parallèle, 
et quand toutes seront résolues on continue</p>
</dd>
<dt><a href="#SVG_graduation">SVG_graduation(pas, mon_svg, derniere_graduation, taille, y, color, width)</a></dt>
<dd><p>Trace une graduation sur le SVG</p>
</dd>
<dt><a href="#Latex_graduation">Latex_graduation(pas, taille, y, couleur, width)</a> ⇒ <code>string</code></dt>
<dd><p>Trace une série de graduations</p>
</dd>
<dt><a href="#SVG_label">SVG_label(liste_d_abscisses, couleur)</a></dt>
<dd><p>Ecris des nombres ou des textes à une position donnée dans un SVG</p>
</dd>
<dt><a href="#SVG_fraction">SVG_fraction(mon_svg, num, den, x, y, couleur)</a></dt>
<dd><p>Ecris une fraction dans un SVG</p>
</dd>
<dt><a href="#Latex_label">Latex_label(liste_d_abscisses, couleur)</a> ⇒ <code>string</code></dt>
<dd><p>Ecris des nombres ou des textes à une position donnée version Latex -&gt; String</p>
</dd>
<dt><a href="#SVG_tracer_point">SVG_tracer_point(mon_svg, x, y, nom, couleur)</a></dt>
<dd></dd>
<dt><a href="#Latex_tracer_point">Latex_tracer_point(x, nom, couleur, width)</a></dt>
<dd></dd>
<dt><a href="#SVG_tracer_fleche">SVG_tracer_fleche(mon_svg, x, y)</a></dt>
<dd><p>Trace une flèche dans le SVG pour une demi-droite graduée</p>
</dd>
<dt><a href="#SVG_reperage_sur_un_axe">SVG_reperage_sur_un_axe(origine, longueur, pas1, pas2, points_inconnus, points_connus, fraction)</a></dt>
<dd><p>Trace une graduation sur le SVG</p>
</dd>
<dt><a href="#Latex_reperage_sur_un_axe">Latex_reperage_sur_un_axe(origine, longueur, pas1, pas2, points_inconnus, points_connus, fraction)</a></dt>
<dd><p>Trace une graduation en Latex</p>
</dd>
<dt><a href="#simpExp">simpExp(b, e)</a></dt>
<dd><p>fonction pour simplifier l&#39;ecriture lorsque l&#39;exposant vaut 0 ou 1
retourne 1, la base ou rien</p>
</dd>
<dt><a href="#simpNotPuissance">simpNotPuissance(b, e)</a></dt>
<dd><p>fonction pour simplifier les notations puissance dans certains cas
si la base vaut 1 ou -1 quelque soit l&#39;exposant, retourne 1 ou -1,
si la base est négative on teste la parité de l&#39;exposant pour alléger la notation sans le signe
si l&#39;exposant vaut 0 ou 1 retourne 1, la base ou rien</p>
</dd>
<dt><a href="#eclatePuissance">eclatePuissance(b, e, couleur)</a></dt>
<dd><p>fonction pour écrire en couleur la forme éclatée d&#39;une puissance</p>
</dd>
<dt><a href="#reorganiseProduitPuissance">reorganiseProduitPuissance(b1, b2, e, couleur1, couleur2)</a></dt>
<dd><p>fonction pour écrire avec deux couleurs la forme éclatée d&#39;un produit de puissances de même exposant</p>
</dd>
<dt><a href="#creer_modal">creer_modal(numero_de_l_exercice, contenu, icone)</a></dt>
<dd><p>Fonction créant le bouton d&#39;aide utilisée par les différentes fonctions modal_ type de contenu</p>
</dd>
<dt><a href="#modal_texte_court">modal_texte_court(numero_de_l_exercice, texte, label_bouton, icone)</a></dt>
<dd><p>Créé un bouton pour une aide modale avec un texte court</p>
</dd>
<dt><a href="#modal_youtube">modal_youtube(numero_de_l_exercice, id_youtube, texte, label_bouton, icone)</a></dt>
<dd><p>Créé un bouton pour une aide modale avec un texte et une vidéo YouTube</p>
</dd>
<dt><a href="#modal_texte_long">modal_texte_long(numero_de_l_exercice, titre, label_bouton, icone)</a></dt>
<dd><p>Créé un bouton pour une aide modale avec un titre et un texte</p>
</dd>
<dt><a href="#modal_pdf">modal_pdf(numero_de_l_exercice, url_pdf, texte, label_bouton, icone)</a></dt>
<dd><p>Créé un bouton pour une aide modale avec un texte et une vidéo YouTube</p>
</dd>
</dl>

<a name="liste_de_question_to_contenu"></a>

## liste\_de\_question\_to\_contenu(argument)
Utilise this.liste\_questions et this.liste\_corrections pour remplir this.contenu et this.contenu_correction

La liste des questions devient une liste HTML ou LaTeX avec html\_enumerate() ou tex\_enumerate()

**Kind**: global function  
**Author**: Rémi Angot  

| Param | Type |
| --- | --- |
| argument | <code>exercice</code> | 

<a name="liste_de_question_to_contenu_sans_numero"></a>

## liste\_de\_question\_to\_contenu\_sans\_numero(argument)
Utilise this.liste\_questions et this.liste\_corrections pour remplir this.contenu et this.contenu_correction

La liste des questions devient une liste HTML ou LaTeX avec html\_ligne() ou tex\_paragraphe()

**Kind**: global function  
**Author**: Rémi Angot  

| Param | Type |
| --- | --- |
| argument | <code>exercice</code> | 

<a name="creer_couples"></a>

## creer\_couples(E1, E2, nombre_de_couples_min)
Créé tous les couples possibles avec un élément de E1 et un élément de E2.
L'ordre est pris en compte, donc on pourra avoir (3,4) et (4,3).
Si le nombre de couples possibles est inférieur à nombre_de_couples_min alors
	on concatène 2 fois la même liste mais avec des ordres différents.

**Kind**: global function  
**Author**: Rémi Angot  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| E1 | <code>liste</code> |  | Liste |
| E2 | <code>liste</code> |  | Liste |
| nombre_de_couples_min | <code>int</code> | <code>10</code> | Nombre de couples souhaités |

<a name="randint"></a>

## randint(min, max, liste)
Choisit un nombre au hasard entre min et max sans appartenir à liste\_a\_eviter.

**Kind**: global function  
**Source**: https://gist.github.com/pc035860/6546661  
**Author**: Rémi Angot  

| Param | Type | Description |
| --- | --- | --- |
| min | <code>int</code> |  |
| max | <code>int</code> |  |
| liste | <code>liste</code> | Tous les éléments que l'on souhaite supprimer |

**Example**  
```js
// Renvoit 1, 2 ou 3
randint(1,3)
```
**Example**  
```js
// Renvoit -1 ou 1
randint(-1,1,[0])
```
<a name="enleve_element"></a>

## enleve\_element(liste, element)
Enlève toutes les occurences d'un élément d'un tableau donné

**Kind**: global function  
**Author**: Rémi Angot  

| Param |
| --- |
| liste | 
| element | 

<a name="choice"></a>

## choice(liste, liste_a_eviter)
Retourne un élément au hasard de la liste sans appartenir à une liste donnée

**Kind**: global function  
**Author**: Rémi Angot  

| Param | Type |
| --- | --- |
| liste | <code>liste</code> | 
| liste_a_eviter | <code>liste\_a\_eviter</code> | 

**Example**  
```js
// Renvoit 1, 2 ou 3
choice[(1,2,3)]
```
**Example**  
```js
// Renvoit Rémi ou Léa
choice(['Rémi','Léa'])
```
<a name="range1"></a>

## range1(max, liste)
Créé un tableau avec toutes les valeurs de 1 à max sauf celle de la liste à éviter

**Kind**: global function  
**Author**: Rémi Angot  

| Param | Type | Description |
| --- | --- | --- |
| max | <code>int</code> |  |
| liste | <code>liste</code> | valeurs à éviter |

<a name="compare_fractions"></a>

## compare\_fractions()
Fonction de comparaison à utiliser avec tableau.sort(compare_fractions)

Le tableau doit être du type `[[num,den],[num2,den2]]`

**Kind**: global function  
**Author**: Rémi Angot  
<a name="rien_si_1"></a>

## rien\_si\_1()
N'écrit pas un nombre s'il est égal à 1

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
//rien_si_1(1)+'x' -> x
//rien_si_1(-1)+'x' -> -x
```
<a name="ecriture_nombre_relatif"></a>

## ecriture\_nombre\_relatif()
Ajoute les parenthèses et le signe

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
//(+3) ou (-3)
```
<a name="ecriture_algebrique"></a>

## ecriture\_algebrique()
Ajoute le + devant les nombres positifs

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
//+3 ou -3
```
<a name="ecriture_parenthese_si_negatif"></a>

## ecriture\_parenthese\_si\_negatif()
Ajoute des parenthèses aux nombres négatifs

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
// 3 ou (-3)
```
<a name="signe"></a>

## signe()
Retourne le signe d'un nombre

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
// + ou -
```
<a name="somme_des_chiffre"></a>

## somme\_des\_chiffre()
Retourne un string avec la somme des chiffres

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
somme_des_chiffres(123)
// 6
```
<a name="arrondi"></a>

## arrondi()
Retourne l'arrondi (par défaut au centième près)

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="abs"></a>

## abs()
Renvoit la valeur absolue

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="arrondi_virgule"></a>

## arrondi\_virgule()
Retourne un arrondi sous la forme d'un string avec une virgule comme séparateur décimal

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="pgcd"></a>

## pgcd()
Renvoit le PGCD de deux nombres

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="ppcm"></a>

## ppcm()
Renvoit le PPCM de deux nombres

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="fraction_simplifiee"></a>

## fraction\_simplifiee()
Retourne le numérateur et le dénominateur de la fraction passée en argument sous la forme (numérateur,dénominateur)réduite au maximum dans un tableau [numérateur,dénominateur]

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_fraction_reduite"></a>

## tex\_fraction\_reduite()
Retourne le code LaTeX d'une fraction simplifiée ou d'un nombre entier

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="simplification_de_fraction_avec_etapes"></a>

## simplification\_de\_fraction\_avec\_etapes()
Simplifie une fraction en montrant les étapes
Le résultat est un string qui doit être entouré de $ pour le mode mathématiques

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="quatrieme_proportionnelle"></a>

## quatrieme\_proportionnelle()
Retourne la quatrième proportionnelle de 3 nombres en fonction d'une précision demandée
Le résultat est un string qui doit être entouré de $ pour le mode mathématiques

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="obtenir_liste_facteurs_premiers"></a>

## obtenir\_liste\_facteurs\_premiers()
Donne la liste des facteurs premiers d'un nombre

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="calcul"></a>

## calcul()
Utilise Algebrite pour s'assurer qu'il n'y a pas d'erreur dans les calculs avec des décimaux
Le 2e argument facultatif permet de préciser l'arrondi souhaité

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_nombrec"></a>

## tex\_nombrec()
Utilise Algebrite pour s'assurer qu'il n'y a pas d'erreur dans les calculs avec des décimaux et retourne un string avec la virgule comme séparateur décimal

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="somme_des_termes_par_signe"></a>

## somme\_des\_termes\_par\_signe()
Renvoit un tableau (somme des termes positifs, somme des termes négatifs)

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="polygone"></a>

## polygone()
Créé un string de nbsommets caractères dans l'ordre alphabétique et en majuscule qui ne soit pas dans la liste donnée en 2e argument

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="est_deja_donne"></a>

## est\_deja\_donne()
Vérifie dans une liste si un élément commence par premiersommet et renvoit true si c'est le cas

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="lettre_depuis_chiffre"></a>

## lettre\_depuis\_chiffre()
Renvoit une lettre majuscule depuis un nombre compris entre 1 et 702

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
// 0 -> @ 1->A ; 2->B...
// 27->AA ; 28 ->AB ...
```
<a name="lettre_minuscule_depuis_chiffre"></a>

## lettre\_minuscule\_depuis\_chiffre()
Renvoit une lettre majuscule depuis un nombre compris entre 1 et 702

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
// 0 -> @ 1->a ; 2->b...
// 27->aa ; 28 ->ab ...
```
<a name="minToHoraire"></a>

## minToHoraire()
**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
//0h24 est accepté
```
<a name="minToHour"></a>

## minToHour()
**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
//on écrira 24 minutes plutôt que 0h24
```
<a name="prenomF"></a>

## prenomF()
Renvoit un prénom féminin au hasard

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="prenomM"></a>

## prenomM()
Renvoit un prénom masculin au hasard

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="prenom"></a>

## prenom()
Renvoit un prénom au hasard

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tirer_les_des"></a>

## tirer\_les\_des(nombre_tirages, nombre_faces, nombre_des)
Renvoit un tableau avec les résultats des tirages successifs

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Description |
| --- | --- |
| nombre_tirages | Combien de tirages ? |
| nombre_faces | Pour spécifier le type de dés |
| nombre_des | Combien de dés à chaque tirage ? |

<a name="liste_de_notes"></a>

## liste\_de\_notes(nombre_notes, note_min, note_max)
Renvoit un tableau de nombres

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param |
| --- |
| nombre_notes | 
| note_min | 
| note_max | 

<a name="jours_par_mois"></a>

## jours\_par\_mois(n)
Renvoit le nombre de jour d'un mois donné

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Description |
| --- | --- |
| n | quantième du mois (janvier=1...) |

<a name="un_mois_de_temperature"></a>

## un\_mois\_de\_temperature(base)
Renvoit un tableau de températures

**Kind**: global function  
**Mois**: quantième du mois (janvier=1...)  
**Annee**: pour déterminer si elle est bissextile ou non  
**Auteur**: Jean-Claude Lhote  

| Param | Description |
| --- | --- |
| base | température médiane |

<a name="nom_du_mois"></a>

## nom\_du\_mois(n)
Renvoit le nom du mois

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Description |
| --- | --- |
| n | quantième du mois |

<a name="tex_enumerate"></a>

## tex\_enumerate()
* Retourne un environnement LaTeX enumerate à partir d'une liste.
* `<br>`est remplacé par un saut de paragraphe
* `<br><br>` est remplacé par un saut de paragraphe et un medskip
* L'espacement est généré avec spacing

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_enumerate_sans_numero"></a>

## tex\_enumerate\_sans\_numero()
* Retourne un environnement LaTeX enumerate à partir d'une liste sans afficher les numéros.
* `<br>` est remplacé par un saut de paragraphe
* `<br><br>` est remplacé par un saut de paragraphe et un medskip
* L'espacement est généré avec spacing

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_paragraphe"></a>

## tex\_paragraphe()
* Concatène les éléments d'une liste avec un saut de ligne entre chaque élément
* `<br>` est remplacé par un saut de paragraphe
* `<br><br>` est remplacé par un saut de paragraphe et un medskip

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="html_enumerate"></a>

## html\_enumerate(liste, spacing)
Renvoit une liste HTML à partir d'une liste

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Description |
| --- | --- |
| liste | une liste de questions |
| spacing | interligne (line-height en css) |

<a name="html_ligne"></a>

## html\_ligne(liste, spacing)
Renvoit un div HTML à partir d'une liste découpée par des sauts de ligne

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Description |
| --- | --- |
| liste | une liste de questions |
| spacing | interligne (line-height en css) |

<a name="tex_multicols"></a>

## tex\_multicols()
Renvoit un environnent LaTeX multicolonnes

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="html_consigne"></a>

## html\_consigne()
Renvoit la consigne en titre 4

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_consigne"></a>

## tex\_consigne()
Renvoit \exo{consigne}

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_nombre"></a>

## tex\_nombre()
Renvoit un nombre dans le format français (séparateur de classes)

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="string_nombre"></a>

## string\_nombre()
Renvoit un nombre dans le format français (séparateur de classes) version sans Katex (pour les SVG)

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="mise_en_evidence"></a>

## mise\_en\_evidence()
Met en couleur verte si sortie HTML et en rouge si sortie PDF

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="texte_en_couleur"></a>

## texte\_en\_couleur(texte, couleur)
Met en couleur un texte

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| texte | <code>string</code> |  | à mettre en couleur |
| couleur | <code>string</code> | <code>&quot;#f15929&quot;</code> | en anglais ou code couleur hexadécimal par défaut c'est le orange de CoopMaths |

<a name="texte_en_couleur_et_gras"></a>

## texte\_en\_couleur\_et\_gras(texte, couleur)
Met en couleur et gras un texte

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| texte | <code>string</code> |  | à mettre en couleur |
| couleur | <code>string</code> | <code>&quot;#f15929&quot;</code> | en anglais ou code couleur hexadécimal par défaut c'est le orange de CoopMaths |

<a name="href"></a>

## href(texte, URL)
Affiche un lien vers une URL

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Type | Description |
| --- | --- | --- |
| texte | <code>string</code> | à afficher |
| URL | <code>string</code> |  |

<a name="tex_prix"></a>

## tex\_prix()
Pour bien afficher les centimes avec 2 chiffres après la virgule

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="nombre_de_chiffres_dans_la_partie_decimale"></a>

## nombre\_de\_chiffres\_dans\_la\_partie\_decimale()
Renvoit le nombre de chiffres de la partie décimale

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_fraction_signe"></a>

## tex\_fraction\_signe()
Écrit une fraction avec - devant si le numérateur ou le dénominateur est négatif

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="tex_fraction_parentheses"></a>

## tex\_fraction\_parentheses()
Met de grandes parenthèses autour de la fraction a/b si besoin pour inclure une fraction dans une expresion en fonction du signe

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="obtenir_liste_fractions_irreductibles"></a>

## obtenir\_liste\_fractions\_irreductibles()
Retourne une liste de fractions irréductibles

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="obtenir_liste_nombres_premiers"></a>

## obtenir\_liste\_nombres\_premiers()
Retourne la liste des nombres premiers inférieurs à 300

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="decomposition_facteurs_premiers"></a>

## decomposition\_facteurs\_premiers()
Retourne le code LaTeX de la décomposition en produit de facteurs premiers d'un nombre

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="liste_des_diviseurs"></a>

## liste\_des\_diviseurs()
Retourne la liste des diviseurs d'un entier

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_fraction"></a>

## tex\_fraction()
Retourne le code LaTeX d'une fraction a/b

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_texte"></a>

## tex\_texte()
Écrit du texte en mode mathématiques

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="itemize"></a>

## itemize()
Retourne un environnement LaTeX itemize à partir d'une liste

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="MG32_modifie_figure"></a>

## MG32\_modifie\_figure()
Récupère le code JS d'un exercice qui modifie les valeurs d'une figure MG32 et actualise la figure

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="MG32_modifie_toutes_les_figures"></a>

## MG32\_modifie\_toutes\_les\_figures()
Actualise toutes les figures MG32 avec les nouvelles valeurs

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="MG32_ajouter_figure"></a>

## MG32\_ajouter\_figure()
Ajoute une figure MG32 dans le code HTML de la page

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="MG32_tracer_toutes_les_figures"></a>

## MG32\_tracer\_toutes\_les\_figures()
Pour chaque figure on récupère une promesse de chargement, 
on lance tout en parallèle, 
et quand toutes seront résolues on continue

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="SVG_graduation"></a>

## SVG\_graduation(pas, mon_svg, derniere_graduation, taille, y, color, width)
Trace une graduation sur le SVG

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Description |
| --- | --- |
| pas |  |
| mon_svg | Objet SVG |
| derniere_graduation |  |
| taille | taille verticale |
| y | ordonnée de la droite |
| color |  |
| width |  |

<a name="Latex_graduation"></a>

## Latex\_graduation(pas, taille, y, couleur, width) ⇒ <code>string</code>
Trace une série de graduations

**Kind**: global function  
**Returns**: <code>string</code> - La série de commandes Latex Tikz.  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| pas | <code>number</code> |  | intervalle entre deux graduations |
| taille | <code>number</code> | <code>1</code> | hauteur des graduations |
| y | <code>number</code> | <code>0</code> | ordonnée de la graduation (centre) |
| couleur | <code>string</code> |  | couleur de la graduation |
| width | <code>number</code> |  | épaisseur de la graduation |

<a name="SVG_label"></a>

## SVG\_label(liste_d_abscisses, couleur)
Ecris des nombres ou des textes à une position donnée dans un SVG

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Type | Description |
| --- | --- | --- |
| liste_d_abscisses | <code>array</code> | [[nombre à écrire,abscisse,ordonnée]] |
| couleur | <code>string</code> | couleur du nombre |

<a name="SVG_fraction"></a>

## SVG\_fraction(mon_svg, num, den, x, y, couleur)
Ecris une fraction dans un SVG

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Type | Description |
| --- | --- | --- |
| mon_svg | <code>any</code> | l'Id du SVG |
| num | <code>number</code> | le numérateur de la fraction |
| den | <code>number</code> | le dénominateur de la fraction |
| x | <code>number</code> | l'abscisse de sa position |
| y | <code>number</code> | l'ordonnée de sa position |
| couleur | <code>string</code> | la couleur de la fraction |

<a name="Latex_label"></a>

## Latex\_label(liste_d_abscisses, couleur) ⇒ <code>string</code>
Ecris des nombres ou des textes à une position donnée version Latex -> String

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| liste_d_abscisses | <code>array</code> | [[nombre à écrire,abscisse,ordonnée]] |
| couleur | <code>string</code> | couleur du nombre |

<a name="SVG_tracer_point"></a>

## SVG\_tracer\_point(mon_svg, x, y, nom, couleur)
**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Type | Description |
| --- | --- | --- |
| mon_svg | <code>any</code> | L'id du SVG |
| x | <code>number</code> | l'abscisse du point |
| y | <code>number</code> | l'ordonnée du point |
| nom | <code>string</code> | le nom du point |
| couleur | <code>string</code> | la couleur du point |

<a name="Latex_tracer_point"></a>

## Latex\_tracer\_point(x, nom, couleur, width)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type |
| --- | --- |
| x | <code>number</code> | 
| nom | <code>string</code> | 
| couleur | <code>string</code> | 
| width | <code>number</code> | 

<a name="SVG_tracer_fleche"></a>

## SVG\_tracer\_fleche(mon_svg, x, y)
Trace une flèche dans le SVG pour une demi-droite graduée

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| mon_svg | <code>any</code> | l'identifiant du SVG |
| x | <code>number</code> | l'abscisse de la pointe |
| y | <code>number</code> | l'ordonnée de la pointe |

<a name="SVG_reperage_sur_un_axe"></a>

## SVG\_reperage\_sur\_un\_axe(origine, longueur, pas1, pas2, points_inconnus, points_connus, fraction)
Trace une graduation sur le SVG

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Description |
| --- | --- |
| origine | la première abscisse de la droite ou demi-droite |
| longueur | le nombre d'intervalles entre l'origine et la dernière graduation |
| pas1 | le fractionnement de l'unité utilisé : 10 pour 0,1 ; 2 pour 0,5 ... |
| pas2 | Idem pas1 pour la petite graduation |
| points_inconnus | tableau tableau [Nom,nb_pas1,nb_pas2,affiche_ou_pas] |
| points_connus | tableau [valeur,nb_pas1,nb_pas2] |
| fraction | booléen : true pour fractions, false pour décimaux |

<a name="Latex_reperage_sur_un_axe"></a>

## Latex\_reperage\_sur\_un\_axe(origine, longueur, pas1, pas2, points_inconnus, points_connus, fraction)
Trace une graduation en Latex

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Description |
| --- | --- |
| origine | la première abscisse de la droite ou demi-droite |
| longueur | le nombre d'intervalles entre l'origine et la dernière graduation |
| pas1 | le fractionnement de l'unité utilisé : 10 pour 0,1 ; 2 pour 0,5 ... |
| pas2 | Idem pas1 pour la petite graduation |
| points_inconnus | tableau tableau [Nom,nb_pas1,nb_pas2,affiche_ou_pas] |
| points_connus | tableau [valeur,nb_pas1,nb_pas2] |
| fraction | booléen : true pour fraction, false pour décimaux |

<a name="simpExp"></a>

## simpExp(b, e)
fonction pour simplifier l'ecriture lorsque l'exposant vaut 0 ou 1
retourne 1, la base ou rien

**Kind**: global function  
**Auteur**: Sébastien Lozano  

| Param | Description |
| --- | --- |
| b | base |
| e | exposant |

<a name="simpNotPuissance"></a>

## simpNotPuissance(b, e)
fonction pour simplifier les notations puissance dans certains cas
si la base vaut 1 ou -1 quelque soit l'exposant, retourne 1 ou -1,
si la base est négative on teste la parité de l'exposant pour alléger la notation sans le signe
si l'exposant vaut 0 ou 1 retourne 1, la base ou rien

**Kind**: global function  
**Auteur**: Sébastien Lozano  

| Param | Description |
| --- | --- |
| b | base |
| e | exposant |

<a name="eclatePuissance"></a>

## eclatePuissance(b, e, couleur)
fonction pour écrire en couleur la forme éclatée d'une puissance

**Kind**: global function  
**Auteur**: Sébastien Lozano  

| Param | Description |
| --- | --- |
| b | base |
| e | exposant |
| couleur |  |

<a name="reorganiseProduitPuissance"></a>

## reorganiseProduitPuissance(b1, b2, e, couleur1, couleur2)
fonction pour écrire avec deux couleurs la forme éclatée d'un produit de puissances de même exposant

**Kind**: global function  
**Auteur**: Sébastien Lozano  

| Param | Description |
| --- | --- |
| b1 | base1 |
| b2 | base2 |
| e | exposant |
| couleur1 |  |
| couleur2 |  |

<a name="creer_modal"></a>

## creer\_modal(numero_de_l_exercice, contenu, icone)
Fonction créant le bouton d'aide utilisée par les différentes fonctions modal_ type de contenu

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Description |
| --- | --- |
| numero_de_l_exercice |  |
| contenu | code HTML |
| icone |  |

<a name="modal_texte_court"></a>

## modal\_texte\_court(numero_de_l_exercice, texte, label_bouton, icone)
Créé un bouton pour une aide modale avec un texte court

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Default | Description |
| --- | --- | --- |
| numero_de_l_exercice |  |  |
| texte |  | Texte court qui sera affiché comme un titre |
| label_bouton | <code>Aide</code> | Titre du bouton (par défaut Aide) |
| icone | <code>info circle</code> | Nom de l'icone (par défaut c'est info circle icon), liste complète sur https://semantic-ui.com/elements/icon.html |

<a name="modal_youtube"></a>

## modal\_youtube(numero_de_l_exercice, id_youtube, texte, label_bouton, icone)
Créé un bouton pour une aide modale avec un texte et une vidéo YouTube

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Default | Description |
| --- | --- | --- |
| numero_de_l_exercice |  |  |
| id_youtube |  |  |
| texte |  | Texte court qui sera affiché comme un titre |
| label_bouton | <code>Aide - Vidéo</code> | Titre du bouton (par défaut Aide) |
| icone | <code>youtube</code> | Nom de l'icone (par défaut c'est youtube icon), liste complète sur https://semantic-ui.com/elements/icon.html |

<a name="modal_texte_long"></a>

## modal\_texte\_long(numero_de_l_exercice, titre, label_bouton, icone)
Créé un bouton pour une aide modale avec un titre et un texte

**Kind**: global function  
**Parma**: texte  
**Auteur**: Rémi Angot  

| Param | Default | Description |
| --- | --- | --- |
| numero_de_l_exercice |  |  |
| titre |  |  |
| label_bouton | <code>Aide</code> | Titre du bouton (par défaut Aide) |
| icone | <code>info circle</code> | Nom de l'icone (par défaut c'est info circle icon), liste complète sur https://semantic-ui.com/elements/icon.html |

<a name="modal_pdf"></a>

## modal\_pdf(numero_de_l_exercice, url_pdf, texte, label_bouton, icone)
Créé un bouton pour une aide modale avec un texte et une vidéo YouTube

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Default | Description |
| --- | --- | --- |
| numero_de_l_exercice |  |  |
| url_pdf |  |  |
| texte | <code>Aide</code> | Texte court qui sera affiché comme un titre |
| label_bouton | <code>Aide - PDF</code> | Titre du bouton (par défaut Aide) |
| icone | <code>file pdf</code> | Nom de l'icone (par défaut c'est file pdf icon), liste complète sur https://semantic-ui.com/elements/icon.html |

