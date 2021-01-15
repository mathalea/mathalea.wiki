## Classes

<dl>
<dt><a href="#Triangles">Triangles</a></dt>
<dd><p>Classe Triangles - Méthodes utiles pour les triangles *  </p>
<ul>
<li>@param {number} l1 une des longueurs du triangle </li>
<li>@param {number} l2 une des longueurs du triangle </li>
<li>@param {number} l3 une des longueurs du triangle </li>
<li>@param {number} a1 un des angles du triangle</li>
<li>@param {number} a2 un des angles du triangle</li>
<li>@param {number} a3  un des angles du triangle</li>
</ul>
</dd>
<dt><a href="#Relatif">Relatif</a></dt>
<dd><p>Classe Relatif - Méthodes utiles sur les relatifs</p>
</dd>
<dt><a href="#ListeFraction">ListeFraction</a></dt>
<dd><p>Classe Fraction - Méthodes utiles sur les collections de fractions</p>
</dd>
<dt><a href="#Construit un objet Fraction(a,b)">b)</a></dt>
<dd></dd>
<dt><a href="#Fraction">Fraction</a></dt>
<dd><p>Méthodes utiles sur les fractions</p>
</dd>
</dl>

## Constants

<dl>
<dt><a href="#epsilon">epsilon</a></dt>
<dd><p>fonctions de comparaison pour les nombres en virgule flottante afin d&#39;éviter les effets de la conversion en virgule flottante.</p>
</dd>
<dt><a href="#nomsPossibles">nomsPossibles</a> : <code>array</code></dt>
<dd><p>liste de noms possibles pour un triangle</p>
</dd>
<dt><a href="#denominateurs_amis">denominateurs_amis</a> : <code>array</code></dt>
<dd><p>tableau de tableaux de dénominateurs qui vont bien ensemble pour les calculs
le tableau [12,2,3,4,6] faisait planter 4C25-0</p>
</dd>
<dt><a href="#Frac">Frac</a> : <code>object</code></dt>
<dd><p>objet générique pour accéder à tout moment aux méthodes et proprétés de la classe Fraction()</p>
</dd>
</dl>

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
<dt><a href="#liste_de_question_to_contenu_sans_numero_et_sans_consigne">liste_de_question_to_contenu_sans_numero_et_sans_consigne(argument)</a></dt>
<dd><p>Utilise this.liste_questions et this.liste_corrections pour remplir this.contenu et this.contenu_correction</p>
<p>Uniquement en version LaTeX
La liste des questions devient une liste HTML ou LaTeX avec html_ligne() ou tex_paragraphe()</p>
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
<dt><a href="#strRandom">strRandom()</a></dt>
<dd><p>Créé un string aléatoire </p>
<p>strRandom({
 includeUpperCase: true,
 includeNumbers: true,
 length: 5,
 startsWithLowerCase: true
});</p>
<p>// renvoie par exemple : &quot;iL0v3&quot;</p>
</dd>
<dt><a href="#enleve_element">enleve_element(liste, element)</a></dt>
<dd><p>Enlève toutes les occurences d&#39;un élément d&#39;un tableau donné</p>
</dd>
<dt><a href="#enleve_element_bis">enleve_element_bis()</a></dt>
<dd><p>Enlève toutes les occurences d&#39;un élément d&#39;un tableau donné mais sans modifier le tableau en paramètre et renvoie le tableau modifié</p>
</dd>
<dt><a href="#enleve_element_No">enleve_element_No()</a></dt>
<dd><p>Enlève l&#39;élément index d&#39;un tableau</p>
</dd>
<dt><a href="#enleve_element_No_bis">enleve_element_No_bis()</a></dt>
<dd><p>Enlève l&#39;élément index d&#39;un tableau sans modifier le tableau et retourne le résultat</p>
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
<dt><a href="#compare_nombres">compare_nombres()</a></dt>
<dd><p>Fonction de comparaison à utiliser avec tableau.sort(compare_nombres)</p>
</dd>
<dt><a href="#rien_si_1">rien_si_1()</a></dt>
<dd><p>N&#39;écrit pas un nombre s&#39;il est égal à 1</p>
</dd>
<dt><a href="#exposant">exposant()</a></dt>
<dd><p>Gère l&#39;écriture de l&#39;exposant en mode text</p>
</dd>
<dt><a href="#ecriture_nombre_relatif">ecriture_nombre_relatif()</a></dt>
<dd><p>Ajoute les parenthèses et le signe</p>
</dd>
<dt><a href="#ecriture_nombre_relatifc">ecriture_nombre_relatifc(a)</a></dt>
<dd><p>Idem ecriture_nombre_relatif avec le code couleur : vert si positif, rouge si négatif, noir si nul</p>
</dd>
<dt><a href="#ecriture_algebrique">ecriture_algebrique()</a></dt>
<dd><p>Ajoute le + devant les nombres positifs</p>
</dd>
<dt><a href="#ecriture_algebriquec">ecriture_algebriquec(a)</a></dt>
<dd><p>Idem ecriture_algebrique mais retourne le nombre en couleur (vert si positif, rouge si négatif et noir si nul)</p>
</dd>
<dt><a href="#ecriture_parenthese_si_negatif">ecriture_parenthese_si_negatif()</a></dt>
<dd><p>Ajoute des parenthèses aux nombres négatifs</p>
</dd>
<dt><a href="#ecriture_parenthese_si_moins">ecriture_parenthese_si_moins()</a></dt>
<dd><p>Ajoute des parenthèses si une expression commence par un moins</p>
</dd>
<dt><a href="#valeur_base">valeur_base()</a></dt>
<dd><p>Renvoie la valeur du chiffre (8-&gt;8, A-&gt;10, B-&gt;11...)</p>
</dd>
<dt><a href="#produit_matrice_vecteur_3x3">produit_matrice_vecteur_3x3(matrice, vecteur)</a></dt>
<dd></dd>
<dt><a href="#produit_matrice_matrice_3x3">produit_matrice_matrice_3x3(matrice1, matrice2)</a></dt>
<dd></dd>
<dt><a href="#changement_de_base_ortho_tri">changement_de_base_ortho_tri(point)</a></dt>
<dd></dd>
<dt><a href="#changement_de_base_tri_ortho">changement_de_base_tri_ortho(point)</a></dt>
<dd></dd>
<dt><a href="#image_point_par_transformation">image_point_par_transformation(transformation, pointA, pointO, vecteur, rapport)</a></dt>
<dd></dd>
<dt><a href="#signe">signe()</a></dt>
<dd><p>Retourne le signe d&#39;un nombre</p>
</dd>
<dt><a href="#unSiPositifMoinsUnSinon">unSiPositifMoinsUnSinon(a)</a></dt>
<dd></dd>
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
<ul>
<li><strong>ATTENTION Fonction clonée dans la classe Fraction()</strong></li>
</ul>
</dd>
<dt><a href="#tex_fraction_reduite">tex_fraction_reduite()</a></dt>
<dd><p>Retourne le code LaTeX d&#39;une fraction simplifiée ou d&#39;un nombre entier</p>
</dd>
<dt><a href="#simplification_de_fraction_avec_etapes">simplification_de_fraction_avec_etapes()</a></dt>
<dd><p>Simplifie une fraction en montrant les étapes
Le résultat est un string qui doit être entouré de $ pour le mode mathématiques</p>
</dd>
<dt><a href="#produits_en_croix">produits_en_croix()</a></dt>
<dd><p>Retourne l&#39;égalité des produits en croix à partir d&#39;un tableau contenant les deux fractions [[a,b],[c,d]] pour a/b=c/d retourne ad=bc
Le résultat est un string en mode maths inline</p>
</dd>
<dt><a href="#quatrieme_proportionnelle">quatrieme_proportionnelle()</a></dt>
<dd><p>Retourne la quatrième proportionnelle de 3 nombres en fonction d&#39;une précision demandée
Le résultat est un string qui doit être entouré de $ pour le mode mathématiques</p>
</dd>
<dt><a href="#reduire_ax_plus_b">reduire_ax_plus_b(a, b)</a></dt>
<dd><p>renvoie une chaine correspondant à l&#39;écriture réduite de ax+b selon les valeurs de a et b</p>
</dd>
<dt><a href="#obtenir_liste_facteurs_premiers">obtenir_liste_facteurs_premiers()</a></dt>
<dd><p>Donne la liste des facteurs premiers d&#39;un nombre</p>
</dd>
<dt><a href="#calcul">calcul()</a></dt>
<dd><p>Utilise Algebrite pour s&#39;assurer qu&#39;il n&#39;y a pas d&#39;erreur dans les calculs avec des décimaux
Le 2e argument facultatif permet de préciser l&#39;arrondi souhaité</p>
</dd>
<dt><a href="#nombreDecimal">nombreDecimal()</a></dt>
<dd><p>Utilise Algebrite pour s&#39;assurer qu&#39;il n&#39;y a pas d&#39;erreur dans les calculs avec des décimaux
Le 2e argument facultatif permet de préciser l&#39;arrondi souhaité</p>
</dd>
<dt><a href="#tex_nombrec">tex_nombrec()</a></dt>
<dd><p>Utilise Algebrite pour s&#39;assurer qu&#39;il n&#39;y a pas d&#39;erreur dans les calculs avec des décimaux et retourne un string avec la virgule comme séparateur décimal</p>
</dd>
<dt><a href="#tex_nombrecoul">tex_nombrecoul(expression)</a></dt>
<dd><p>renvoie le résultat de l&#39;expression en couleur (vert=positif, rouge=négatif, noir=nul)</p>
</dd>
<dt><a href="#somme_des_termes_par_signe">somme_des_termes_par_signe()</a></dt>
<dd><p>Renvoit un tableau (somme des termes positifs, somme des termes négatifs)</p>
</dd>
<dt><a href="#trie_positifs_negatifs">trie_positifs_negatifs(liste)</a></dt>
<dd><p>prend une liste de nombres relatifs et la retourne avec les positifs au début et les négatifs à la fin.</p>
</dd>
<dt><a href="#creerNomDePolygone">creerNomDePolygone()</a></dt>
<dd><p>Créé un string de nbsommets caractères dans l&#39;ordre alphabétique et en majuscule qui ne soit pas dans la liste donnée en 2e argument</p>
</dd>
<dt><a href="#possedeUnCaractereInterdit">possedeUnCaractereInterdit()</a></dt>
<dd><p>Vérifie dans un texte si un de ses caractères appartient à une liste à éviter</p>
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
<dt><a href="#tex_introduction">tex_introduction()</a></dt>
<dd><ul>
<li>Recopie le texte.</li>
<li><code>&lt;br&gt;</code> est remplacé par un saut de paragraphe</li>
<li><code>&lt;br&gt;&lt;br&gt;</code> est remplacé par un saut de paragraphe et un medskip</li>
</ul>
</dd>
<dt><a href="#html_enumerate">html_enumerate(liste, spacing)</a></dt>
<dd><p>Renvoit une liste HTML à partir d&#39;une liste</p>
</dd>
<dt><a href="#enumerate">enumerate(liste, spacing)</a></dt>
<dd><p>Renvoit une liste HTML ou LaTeX suivant le contexte</p>
</dd>
<dt><a href="#html_paragraphe">html_paragraphe(string)</a></dt>
<dd><p>Renvoit un paragraphe HTML à partir d&#39;un string</p>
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
<dt><a href="#sp">sp()</a></dt>
<dd><p>Renvoie un espace insécable pour le mode texte suivant la sorite html ou Latex.</p>
</dd>
<dt><a href="#nombre_avec_espace">nombre_avec_espace()</a></dt>
<dd><p>Renvoit un nombre dans le format français (séparateur de classes)
Fonctionne sans le mode maths contrairement à tex_nombre()</p>
</dd>
<dt><a href="#string_nombre">string_nombre()</a></dt>
<dd><p>Renvoit un nombre dans le format français (séparateur de classes) version sans Katex (pour les SVG)</p>
</dd>
<dt><a href="#mise_en_evidence">mise_en_evidence()</a></dt>
<dd><p>Met en couleur et en gras</p>
</dd>
<dt><a href="#texte_en_couleur">texte_en_couleur(texte, couleur)</a></dt>
<dd><p>Met en couleur un texte</p>
</dd>
<dt><a href="#texte_en_couleur_et_gras">texte_en_couleur_et_gras(texte, couleur)</a></dt>
<dd><p>Met en couleur et gras un texte</p>
</dd>
<dt><a href="#texte_gras">texte_gras(texte)</a></dt>
<dd><p>Met gras un texte</p>
</dd>
<dt><a href="#href">href(texte, URL)</a></dt>
<dd><p>Affiche un lien vers une URL</p>
</dd>
<dt><a href="#tex_prix">tex_prix()</a></dt>
<dd><p>Pour bien afficher les centimes avec 2 chiffres après la virgule</p>
</dd>
<dt><a href="#premiere_lettre_en_majuscule">premiere_lettre_en_majuscule()</a></dt>
<dd><p>Convertit en majuscule la première lettre</p>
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
<dt><a href="#printlatex">printlatex()</a></dt>
<dd><p>Utilise printlatex et quote de Algebrite</p>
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
<dt><a href="#SVG_Axe_vertical">SVG_Axe_vertical(mon_svg, start, end, absO, DeltaY)</a></dt>
<dd><p>Trace un axe vertical gradué</p>
</dd>
<dt><a href="#SVG_Axe_horizontal">SVG_Axe_horizontal(mon_svg, start, end, absO, DeltaX)</a></dt>
<dd><p>Trace un axe horizontal gradué</p>
</dd>
<dt><a href="#SVG_grille">SVG_grille(mon_svg, absO, ordO, tailleX, tailleY, DeltaX, DeltaY, subX, subY)</a></dt>
<dd><p>Place une grille de points dans un repère au sein d&#39;un SVG</p>
</dd>
<dt><a href="#SVG_graduation">SVG_graduation(mon_svg, origine, pas, derniere_graduation, taille, y, couleur, width)</a></dt>
<dd><p>Trace une graduation sur le SVG</p>
</dd>
<dt><a href="#SVG_label">SVG_label(liste_d_abscisses, y, couleur, opacite)</a></dt>
<dd><p>Ecris des nombres ou des textes à une position donnée dans un SVG</p>
</dd>
<dt><a href="#SVG_fraction">SVG_fraction(mon_svg, num, den, x, y, couleur)</a></dt>
<dd><p>Ecris une fraction dans un SVG</p>
</dd>
<dt><a href="#SVG_tracer_point">SVG_tracer_point(mon_svg, x, y, nom, couleur, shiftxnom, shiftynom, montrer_coord)</a></dt>
<dd></dd>
<dt><a href="#SVG_tracer_flecheH">SVG_tracer_flecheH(mon_svg, x, y)</a></dt>
<dd><p>Trace une flèche dans le SVG pour une demi-droite graduée</p>
</dd>
<dt><a href="#SVG_tracer_flecheV">SVG_tracer_flecheV(mon_svg, x, y)</a></dt>
<dd></dd>
<dt><a href="#SVG_tracer_droite_flecheV">SVG_tracer_droite_flecheV(mon_svg, x1, y1, x2, y2, couleur, pointilles)</a></dt>
<dd></dd>
<dt><a href="#SVG_tracer_droite_flecheH">SVG_tracer_droite_flecheH(mon_svg, x1, y1, x2, y2, couleur, pointilles)</a></dt>
<dd></dd>
<dt><a href="#SVG_Tracer_droite">SVG_Tracer_droite(mon_svg, tailleX, tailleY, Xmin, Xmax, Ymin, Ymax, OrdX0, Pente, couleur, nom)</a></dt>
<dd></dd>
<dt><a href="#Latex_Tracer_droite">Latex_Tracer_droite(Xmin, Xmax, Ymin, Ymax, OrdX0, Pente, couleur, nom)</a> ⇒ <code>string</code></dt>
<dd></dd>
<dt><a href="#SVG_repere">SVG_repere(mon_svg, Xmin, Xmax, Ymin, Ymax, subX, subY, tailleX, tailleY, grille)</a> ⇒</dt>
<dd></dd>
<dt><a href="#Latex_repere">Latex_repere(Xmin, Xmax, Ymin, Ymax, subX, subY, grille)</a> ⇒ <code>string</code></dt>
<dd><p>Trace un repère en Latex avec une grille</p>
</dd>
<dt><a href="#SVG_reperage_sur_un_axe">SVG_reperage_sur_un_axe(origine, longueur, pas1, pas2, points_inconnus, points_connus, fraction)</a></dt>
<dd><p>Trace une graduation sur le SVG</p>
</dd>
<dt><a href="#Latex_reperage_sur_un_axe">Latex_reperage_sur_un_axe(origine, pas1, pas2, points_inconnus, points_connus, fraction)</a></dt>
<dd><p>Trace un axe gradué horizontal avec des points placés dessus en Latex</p>
</dd>
<dt><a href="#tex_graphique">tex_graphique(string)</a></dt>
<dd><p>Utilise pgfplots pour tracer la courbe représentative de f dans le repère avec -10 &lt; x &lt; 10 et -8 &lt; y &lt; 8</p>
</dd>
<dt><a href="#MatriceCarree">MatriceCarree()</a></dt>
<dd><p>Classe MatriceCarree</p>
</dd>
<dt><a href="#determinant">determinant()</a></dt>
<dd><p>Méthode : Calcule le déterminant de la matrice carrée</p>
</dd>
<dt><a href="#matrice_reduite">matrice_reduite()</a></dt>
<dd><p>Méthode : m=M.matrice_reduite(l,c) retourne une nouvelle matrice obtenue à partir de la matrice M (carrée) en enlevant la ligne l et la colonne c
(Utilisée dans le calcul du déterminant d&#39;une matrice carrée.)</p>
</dd>
<dt><a href="#resol_sys_lineaire_2x2">resol_sys_lineaire_2x2()</a></dt>
<dd><p>Fonction qui retourne les coefficients a et b de f(x)=ax²+bx+c à partir des données de x1,x2,f(x1),f(x2) et c.</p>
</dd>
<dt><a href="#resol_sys_lineaire_3x3">resol_sys_lineaire_3x3()</a></dt>
<dd><p>Fonction qui retourne les coefficients a, b et c de f(x)=ax^3 + bx² + cx + d à partir des données de x1,x2,x3,f(x1),f(x2),f(x3) et d (entiers !)
sous forme de fraction irréductible. Si pas de solution (déterminant nul) alors retourne [[0,0],[0,0],[0,0]]</p>
</dd>
<dt><a href="#crible_polynome_entier">crible_polynome_entier()</a></dt>
<dd><p>Fonction qui cherche une fonction polynomiale de degré 3 dont les coefficients a, b et c de f(x)=ax^3 + bx² + cx + d
sont des fractions dont le dénominateur est inférieur à 10 et pour laquelle l&#39;image de 3 entiers compris entre -10 et 10 
sont des entiers compris eux aussi entre -10 et 10</p>
</dd>
<dt><a href="#cherche_min_max_f">cherche_min_max_f()</a></dt>
<dd><p>Fonction qui cherche les minimas et maximas d&#39;une fonction polynomiale f(x)=ax^3 + bx² + cx + d
retourne [] si il n&#39;y en a pas, sinon retourne [[x1,f(x1)],[x2,f(x2)] ne précise pas si il s&#39;agit d&#39;un minima ou d&#39;un maxima.</p>
</dd>
<dt><a href="#cherche_polynome_deg3_a_extrema_fixes">cherche_polynome_deg3_a_extrema_fixes()</a></dt>
<dd><p>retourne les coefficients d&#39;un polynome de degré 3 dont la dérivée s&#39;annule en  x1 et x2 et tel que f(x1)=y1 et f(x2)=y2.</p>
</dd>
<dt><a href="#simpExp">simpExp(b, e)</a></dt>
<dd><p>Fonction pour simplifier l&#39;ecriture lorsque l&#39;exposant vaut 0 ou 1
retourne 1, la base ou rien</p>
</dd>
<dt><a href="#simpNotPuissance">simpNotPuissance(b, e)</a></dt>
<dd><p>Fonction pour simplifier les notations puissance dans certains cas
si la base vaut 1 ou -1 quelque soit l&#39;exposant, retourne 1 ou -1,
si la base est négative on teste la parité de l&#39;exposant pour alléger la notation sans le signe
si l&#39;exposant vaut 0 ou 1 retourne 1, la base ou rien</p>
</dd>
<dt><a href="#eclatePuissance">eclatePuissance(b, e, couleur)</a></dt>
<dd><p>Fonction pour écrire en couleur la forme éclatée d&#39;une puissance</p>
</dd>
<dt><a href="#reorganiseProduitPuissance">reorganiseProduitPuissance(b1, b2, e, couleur1, couleur2)</a></dt>
<dd><p>Fonction pour écrire avec deux couleurs la forme éclatée d&#39;un produit de puissances de même exposant</p>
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
<dt><a href="#modal_texte_long">modal_texte_long(numero_de_l_exercice, titre, texte, label_bouton, icone)</a></dt>
<dd><p>Créé un bouton pour une aide modale avec un titre et un texte</p>
</dd>
<dt><a href="#modal_url">modal_url(numero_de_l_exercice, titre, texte, label_bouton, icone)</a></dt>
<dd><p>Créé un bouton pour une aide modale avec un titre et un texte</p>
</dd>
<dt><a href="#modal_pdf">modal_pdf(numero_de_l_exercice, url_pdf, texte, label_bouton, icone)</a></dt>
<dd><p>Créé un bouton pour une aide modale avec un texte et une vidéo YouTube</p>
</dd>
<dt><a href="#modal_video">modal_video(id_du_modal, url_video, texte, label_bouton, icone)</a></dt>
<dd><p>Créé un bouton pour une aide modale avec une vidéo</p>
</dd>
<dt><a href="#modal_image">modal_image(numero_de_l_exercice, url_image, texte, label_bouton, icone)</a></dt>
<dd></dd>
<dt><a href="#liste_diviseurs">liste_diviseurs(n)</a></dt>
<dd><p>Renvoie un tableau contenant les diviseurs d&#39;un nombre entier, rangés dans l&#39;ordre croissant</p>
</dd>
<dt><a href="#tikz_machine_maths">tikz_machine_maths(nom, etape1, etape2, etape3, x_ligne1, x_ligne2, y_ligne1, y_ligne2)</a></dt>
<dd><p>Crée une machine mathématique Tikz pour la version LaTeX</p>
</dd>
<dt><a href="#tikz_machine_diag">tikz_machine_diag(nom, x_ant, etapes_expressions)</a></dt>
<dd><p>Crée un diagramme tikz pour une machine maths</p>
</dd>
<dt><a href="#katex_Popup">katex_Popup(texte, titrePopup, textePopup)</a></dt>
<dd><p>Crée un popup html avec un icon info, éventuellement avec du contenu LaTeX</p>
</dd>
<dt><a href="#sansAccent">sansAccent(str)</a></dt>
<dd><p>Ecrit un string sans accents</p>
</dd>
<dt><a href="#katex_Popup2">katex_Popup2(numero, type, titrePopup, texte, textePopup)</a></dt>
<dd><p>Crée un popup html avec une icône info ou un bouton modal suivant le type donné :0=Latex inline compatible, 1=bouton modal texte long, 2=bouton modal image.
ATTENTION la variable texte doit exactement correspondre au nom de l&#39;image sans l&#39;extension  et etre au format png</p>
</dd>
<dt><a href="#num_alpha">num_alpha(k)</a></dt>
<dd><p>Crée une liste de questions alphabétique</p>
</dd>
<dt><a href="#SVG_fleche_machine_maths">SVG_fleche_machine_maths(groupe, chemin, couleur)</a></dt>
<dd><p>Crée une flèche orange pour la fonction machine</p>
</dd>
<dt><a href="#SVG_chemin">SVG_chemin(groupe, chemin, couleur)</a></dt>
<dd><p>Trace un chemin pour un groupe donné avec une couleur donnée</p>
</dd>
<dt><a href="#SVG_machine_diag_3F1_act_mono">SVG_machine_diag_3F1_act_mono(id_du_div, w, h, nom, x_ant, etapes_expressions)</a></dt>
<dd><p>Crée un diagramme pour une fonction arithmétique à une étape produit</p>
</dd>
<dt><a href="#my_svg_font">my_svg_font(font, interligne, ancre, f_style, f_weight)</a></dt>
<dd><p>Fonction pour particulariser une police svg et ses paramètres</p>
</dd>
<dt><a href="#SVG_machine_maths">SVG_machine_maths(id_du_div, w, h, nom, etape1, etape2, etape3, x_ligne1, x_ligne2, y_ligne1, y_ligne2)</a></dt>
<dd><p>Fonction pour créer une machine mathématique SVG, une fonction!
gestion du rendu KaTeX temporaire avec insertion manuelle de balises foreignObject pour les textes
ATTENTION BUG SVG DONC LES ANIMATIONS SONT FILMEES A PARTIR DE CELLES GENEREES PAR LA FONCTION SVG_machine_maths() SOUS FIREFOX
DE FACON A AVOIR UN RENDU UNIFORME QUEL QUE SOIT LE NAVIGATEUR ON REND LES ANIMATIONS PAR DES VIDEOS
ON LAISSE LA PIROUETTE DE DETECTION DU USERAGENT EN COMMENTAIRE EN ATTENDANT DE TROUVER UNE SOLUTION DE RENDU LATEX DANS SVG UNIVERSELLE</p>
</dd>
<dt><a href="#tex_cadre_par_orange">tex_cadre_par_orange(texte)</a></dt>
<dd><p>crée un cadre orange autour d&#39;un paragraphe
utilisé notamment dans 3F12 pour entourer les programmes de calcul</p>
</dd>
<dt><a href="#SVG_machine_diag_3F12">SVG_machine_diag_3F12(id_du_div, w, h, nom, x_ant, etapes_expressions)</a></dt>
<dd><p>Crée un diagramme pour une fonction arithmétique à deux étapes produit puis somme</p>
</dd>
<dt><a href="#machine_maths_video">machine_maths_video(url_video)</a></dt>
<dd><p>affiche une video centrée dans une div
ATTENTION BUG SVG DONC LES ANIMATIONS SONT FILMEES A PARTIR DE CELLES GENEREES PAR LA FONCTION SVG_machine_maths() SOUS FIREFOX
DE FACON A AVOIR UN RENDU UNIFORME QUEL QUE SOIT LE NAVIGATEUR ON REND LES ANIMATIONS PAR DES VIDEOS
ON LAISSE LA PIROUETTE DE DETECTION DU USERAGENT EN COMMENTAIRE EN ATTENDANT DE TROUVER UNE SOLUTION DE RENDU LATEX DANS SVG UNIVERSELLE</p>
</dd>
<dt><a href="#detect_safari_chrome_browser">detect_safari_chrome_browser()</a></dt>
<dd><p>détecte si le navigateur et safari ou chrome et renvoie un booléen</p>
</dd>
<dt><a href="#premierMultipleSuperieur">premierMultipleSuperieur(k, n)</a></dt>
<dd><p>Retourne la liste des nombres premiers inférieurs à N N&lt;300 N exclu</p>
</dd>
<dt><a href="#liste_nb_premiers_strict_jusqua">liste_nb_premiers_strict_jusqua(borneSup)</a></dt>
<dd><p>Retourne la liste des nombres premiers inférieurs à N N&lt;300 N exclu</p>
</dd>
<dt><a href="#crible_eratosthene_n">crible_eratosthene_n(n)</a></dt>
<dd><p>Liste les nombres premiers jusque n avec la méthode du crible d&#39;Eratosthene optimisée</p>
</dd>
<dt><a href="#premiers_entre_bornes">premiers_entre_bornes(min, max)</a></dt>
<dd><p>Liste les premiers compris entre min et max au sens large,
min est inclu
max est inclu.</p>
</dd>
<dt><a href="#texte_ou_pas">texte_ou_pas(texte)</a></dt>
<dd><p>tire à pile ou face pour écrire ou non un texte</p>
</dd>
<dt><a href="#tab_C_L">tab_C_L(tab_entetes_colonnes, tab_entetes_lignes, tab_lignes)</a></dt>
<dd><p>Crée un tableau avec un nombre de lignes et de colonnes déterminées par la longueur des tableaux des entetes passés en paramètre
Les contenus sont en mode maths par défaut, il faut donc penser à remplir les tableaux en utilisant éventuellement la commande \text{}</p>
</dd>
<dt><a href="#warn_message">warn_message(texte, couleur, titre)</a></dt>
<dd><p>Renvoie un encart sur fond d&#39;alert semantic ui en HTML ou dans un cadre bclogo en LaTeX avec le texte</p>
</dd>
<dt><a href="#info_message">info_message()</a> ⇒</dt>
<dd></dd>
<dt><a href="#lampe_message">lampe_message()</a> ⇒</dt>
<dd></dd>
<dt><a href="#SVG_engrenages">SVG_engrenages(id_du_div, w, h)</a></dt>
<dd><p>Renvoie deux engrenages en HTML pour le moment</p>
</dd>
<dt><a href="#decomp_fact_prem_array">decomp_fact_prem_array(n)</a></dt>
<dd><p>renvoie un tableau avec la decomposition en facteurs premiers sous forme développée</p>
</dd>
<dt><a href="#intro_LaTeX">intro_LaTeX(Le)</a></dt>
<dd><p>Renvoie un texte avec le préambule d&#39;un fichier LaTeX</p>
</dd>
<dt><a href="#intro_LaTeX_coop">intro_LaTeX_coop()</a></dt>
<dd><p>Renvoie un texte avec le préambule d&#39;un fichier LaTeX avec le style CoopMaths</p>
</dd>
</dl>

<a name="Triangles"></a>

## Triangles
Classe Triangles - Méthodes utiles pour les triangles *  
* @param {number} l1 une des longueurs du triangle 
* @param {number} l2 une des longueurs du triangle 
* @param {number} l3 une des longueurs du triangle 
* @param {number} a1 un des angles du triangle
* @param {number} a2 un des angles du triangle
* @param {number} a3  un des angles du triangle

**Kind**: global class  
**Author**: Sébastien Lozano  

* [Triangles](#Triangles)
    * _instance_
        * [.nom](#Triangles+nom)
    * _inner_
        * [~getNom()](#Triangles..getNom) ⇒ <code>string</code>
        * [~getCotes()](#Triangles..getCotes) ⇒ <code>array</code>
        * [~getLongueurs()](#Triangles..getLongueurs) ⇒ <code>array</code>
        * [~getLongueursValeurs()](#Triangles..getLongueursValeurs) ⇒ <code>array</code>
        * [~getAngles()](#Triangles..getAngles) ⇒ <code>array</code>
        * [~getAnglesValeurs()](#Triangles..getAnglesValeurs) ⇒ <code>array</code>
        * [~getSommets()](#Triangles..getSommets) ⇒ <code>array</code>
        * [~getPerimetre()](#Triangles..getPerimetre) ⇒ <code>array</code>
        * [~isTrueTriangleLongueurs()](#Triangles..isTrueTriangleLongueurs) ⇒ <code>array</code>
        * [~isPlatTriangleLongueurs()](#Triangles..isPlatTriangleLongueurs) ⇒ <code>array</code>
        * [~isTrueTriangleAngles()](#Triangles..isTrueTriangleAngles) ⇒ <code>array</code>
        * [~isPlatTriangleAngles()](#Triangles..isPlatTriangleAngles) ⇒ <code>array</code>
        * [~isQuelconque()](#Triangles..isQuelconque)

<a name="Triangles+nom"></a>

### triangles.nom
**Kind**: instance property of [<code>Triangles</code>](#Triangles)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| nom | <code>string</code> | nom du triangle, tiré au hasard dans un tableau |

<a name="Triangles..getNom"></a>

### Triangles~getNom() ⇒ <code>string</code>
**Kind**: inner method of [<code>Triangles</code>](#Triangles)  
**Returns**: <code>string</code> - Renvoie le nom du triangle tiré au hasard 
* les strings sont EN MODE MATHS le premier caractère du string est un $  
**Example**  
```js
si triangle est une instance de la classe Triangle() triangle.getNom() renvoie le string '$AMI$' si AMI est le nom tiré au hasard 
```
<a name="Triangles..getCotes"></a>

### Triangles~getCotes() ⇒ <code>array</code>
**Kind**: inner method of [<code>Triangles</code>](#Triangles)  
**Returns**: <code>array</code> - Renvoie un tableau contenant le nom des côtés, segments, du triangle tiré au hasard
* les strings sont EN MODE MATHS le premier caractère du string est un $  
**Example**  
```js
si triangle est une instance de la classe Triangle() triangle.getCotes() renvoie le tableau de strings ['$[AM]$','$[MI]$','$[IA]$'] dans cet ordre si AMI est le nom tiré au hasard  
```
<a name="Triangles..getLongueurs"></a>

### Triangles~getLongueurs() ⇒ <code>array</code>
**Kind**: inner method of [<code>Triangles</code>](#Triangles)  
**Returns**: <code>array</code> - Renvoie un tableau contenant le nom des longueurs des côtés du triangle tiré au hasard
* les strings sont EN MODE MATHS le premier caractère du string est un $  
**Example**  
```js
si triangle est une instance de la classe Triangle() triangle.getCotes() renvoie le tableau de strings ['$AM$','$MI$','$IA$'] dans cet ordre si AMI est le nom tiré au hasard  
```
<a name="Triangles..getLongueursValeurs"></a>

### Triangles~getLongueursValeurs() ⇒ <code>array</code>
**Kind**: inner method of [<code>Triangles</code>](#Triangles)  
**Returns**: <code>array</code> - Renvoie un tableau avec les valeurs des longueurs des côtés du triangle passées en paramètre à l'instance de la classe  
<a name="Triangles..getAngles"></a>

### Triangles~getAngles() ⇒ <code>array</code>
**Kind**: inner method of [<code>Triangles</code>](#Triangles)  
**Returns**: <code>array</code> - Renvoie un tableau de strings avec les noms des angles du triangle.
* les strings sont EN MODE MATHS le premier caractère du string est un $  
<a name="Triangles..getAnglesValeurs"></a>

### Triangles~getAnglesValeurs() ⇒ <code>array</code>
**Kind**: inner method of [<code>Triangles</code>](#Triangles)  
**Returns**: <code>array</code> - Renvoie un tableau avec les valeurs des angles du triangle passées en paramètre à l'instance de la classe  
<a name="Triangles..getSommets"></a>

### Triangles~getSommets() ⇒ <code>array</code>
**Kind**: inner method of [<code>Triangles</code>](#Triangles)  
**Returns**: <code>array</code> - Renvoie un tableau de strings avec les noms des sommets du triangle.
* les strings sont EN MODE MATHS le premier caractère du string est un $  
<a name="Triangles..getPerimetre"></a>

### Triangles~getPerimetre() ⇒ <code>array</code>
**Kind**: inner method of [<code>Triangles</code>](#Triangles)  
**Returns**: <code>array</code> - Renvoie le périmètre de l'instance de la classe Triangle() avec les valeurs des longueurs des côtés du triangle passées en paramètre à l'instance  
**Example**  
```js
let triangle = new Triangle();
* triangle.l1 = 2;
* triangle.l2 = 3;
* triangle.l3 = 4
* triangle.getPerimetre() renvoie 9
```
<a name="Triangles..isTrueTriangleLongueurs"></a>

### Triangles~isTrueTriangleLongueurs() ⇒ <code>array</code>
**Kind**: inner method of [<code>Triangles</code>](#Triangles)  
**Returns**: <code>array</code> - Renvoie un booleen selon que les trois longueurs passées à l'instance de la classe forment un vrai triangle ou non  
**Example**  
```js
let triangle = new Triangle();
* triangle.l1 = 2;
* triangle.l2 = 3;
* triangle.l3 = 7
* triangle.isTrueTriangleLongueurs() renvoie false
```
**Example**  
```js
let triangle = new Triangle();
* triangle.l1 = 2;
* triangle.l2 = 3;
* triangle.l3 = 4
* triangle.isTrueTriangleLongueurs() renvoie true
```
<a name="Triangles..isPlatTriangleLongueurs"></a>

### Triangles~isPlatTriangleLongueurs() ⇒ <code>array</code>
**Kind**: inner method of [<code>Triangles</code>](#Triangles)  
**Returns**: <code>array</code> - Renvoie un booleen selon que les trois longueurs passées à l'instance de la classe forment un triangle plat ou non  
**Example**  
```js
let triangle = new Triangle();
* triangle.l1 = 2;
* triangle.l2 = 3;
* triangle.l3 = 5
* triangle.isTrueTriangleLongueurs() renvoie true
```
**Example**  
```js
let triangle = new Triangle();
* triangle.l1 = 2;
* triangle.l2 = 3;
* triangle.l3 = 4
* triangle.isTrueTriangleLongueurs() renvoie false
```
<a name="Triangles..isTrueTriangleAngles"></a>

### Triangles~isTrueTriangleAngles() ⇒ <code>array</code>
**Kind**: inner method of [<code>Triangles</code>](#Triangles)  
**Returns**: <code>array</code> - Renvoie un booleen selon que les trois angles passés à l'instance de la classe forment un vrai triangle ou non  
**Example**  
```js
let triangle = new Triangle();
* triangle.a1 = 100;
* triangle.a2 = 40;
* triangle.a3 = 50
* triangle.isTrueTriangleAngles() renvoie false
```
**Example**  
```js
let triangle = new Triangle();
* triangle.a1 = 80;
* triangle.a2 = 40;
* triangle.a3 = 60
* triangle.isTrueTriangleAngles() renvoie true
```
<a name="Triangles..isPlatTriangleAngles"></a>

### Triangles~isPlatTriangleAngles() ⇒ <code>array</code>
**Kind**: inner method of [<code>Triangles</code>](#Triangles)  
**Returns**: <code>array</code> - Renvoie un booleen selon que les trois angles passés à l'instance de la classe forment un triangle plat ou non  
**Example**  
```js
let triangle = new Triangle();
* triangle.a1 = 0;
* triangle.a2 = 0;
* triangle.a3 = 180
* triangle.isTrueTriangleAngles() renvoie true
```
**Example**  
```js
let triangle = new Triangle();
* triangle.a1 = 80;
* triangle.a2 = 40;
* triangle.a3 = 60
* triangle.isTrueTriangleAngles() renvoie false
```
<a name="Triangles..isQuelconque"></a>

### Triangles~isQuelconque()
Méthode non finalisée

**Kind**: inner method of [<code>Triangles</code>](#Triangles)  
<a name="Relatif"></a>

## Relatif
Classe Relatif - Méthodes utiles sur les relatifs

**Kind**: global class  
**Author**: Sébastien Lozano  

* [Relatif](#Relatif)
    * [new Relatif(...relatifs)](#new_Relatif_new)
    * [~getSigneNumber()](#Relatif..getSigneNumber) ⇒ <code>array</code>
    * [~getSigneString()](#Relatif..getSigneString) ⇒ <code>array</code>
    * [~getSigneProduitNumber(...n)](#Relatif..getSigneProduitNumber) ⇒ <code>number</code>
    * [~getSigneProduitString(...n)](#Relatif..getSigneProduitString) ⇒ <code>string</code>
    * [~getCardNegatifs(...n)](#Relatif..getCardNegatifs) ⇒ <code>string</code>
    * [~orth_facteurs_négatifs(n)](#Relatif..orth_facteurs_négatifs) ⇒
    * [~setRegleSigneProduit(...n)](#Relatif..setRegleSigneProduit) ⇒ <code>string</code>
    * [~setRegleSigneQuotient(...num, ...den)](#Relatif..setRegleSigneQuotient) ⇒ <code>string</code>

<a name="new_Relatif_new"></a>

### new Relatif(...relatifs)

| Param | Type | Description |
| --- | --- | --- |
| ...relatifs | <code>any</code> | est un paramètre du reste |

<a name="Relatif..getSigneNumber"></a>

### Relatif~getSigneNumber() ⇒ <code>array</code>
* Récupère le signe de chaque relatif déclaré dans le paramètre du reste relatifs, 
* Si 0 fait partie des relatifs on renvoie une erreur

**Kind**: inner method of [<code>Relatif</code>](#Relatif)  
**Returns**: <code>array</code> - Renvoie un tableau de -1 ou 1  
**Example**  
```js
getSigneNumber(-1,-2,8,-9,4) renvoie [-1,-1,1,-1,1]
```
<a name="Relatif..getSigneString"></a>

### Relatif~getSigneString() ⇒ <code>array</code>
* Récupère le signe de chaque relatif déclaré dans le paramètre du reste relatifs

**Kind**: inner method of [<code>Relatif</code>](#Relatif)  
**Returns**: <code>array</code> - Renvoie un tableau de strings valant 'négatif' ou 'positif'  
**Example**  
```js
getSigneNumber(-1,-2,8,-9,4) renvoie le tableau de strings [négatif,négatif,positif,négatif,positif]
```
<a name="Relatif..getSigneProduitNumber"></a>

### Relatif~getSigneProduitNumber(...n) ⇒ <code>number</code>
**Kind**: inner method of [<code>Relatif</code>](#Relatif)  
**Returns**: <code>number</code> - Renvoie le signe du produit des nombres de cette liste. 1 ou -1  

| Param | Type | Description |
| --- | --- | --- |
| ...n | <code>any</code> | une liste de deux ou plus de nombres relatifs |

**Example**  
```js
getSigneProduitNumber(1,-4,-7) renvoie 1
```
<a name="Relatif..getSigneProduitString"></a>

### Relatif~getSigneProduitString(...n) ⇒ <code>string</code>
**Kind**: inner method of [<code>Relatif</code>](#Relatif)  
**Returns**: <code>string</code> - Renvoie un string désignant le signe du produit des nombres de cette liste. postif1 ou négatif  

| Param | Type | Description |
| --- | --- | --- |
| ...n | <code>any</code> | une liste de deux ou plus de nombres relatifs |

**Example**  
```js
getSigneProduitNumber(1,-4,-7) renvoie le string positif
```
<a name="Relatif..getCardNegatifs"></a>

### Relatif~getCardNegatifs(...n) ⇒ <code>string</code>
**Kind**: inner method of [<code>Relatif</code>](#Relatif)  
**Returns**: <code>string</code> - Renvoie le nombre d'éléments négatifs des nombres de cette liste.
* la liste d'entiers doit être passé dans un tableau  

| Param | Type | Description |
| --- | --- | --- |
| ...n | <code>any</code> | une liste de deux ou plus de nombres relatifs |

**Example**  
```js
getCardNegatifs([1,-4,-7]) renvoie 2
```
**Example**  
```js
getCardNegatifs([4,-5,7,7,-8,-9]) renvoie 3
```
<a name="Relatif..orth_facteurs_négatifs"></a>

### Relatif~orth\_facteurs\_négatifs(n) ⇒
Fonction locale

**Kind**: inner method of [<code>Relatif</code>](#Relatif)  
**Returns**: un string au singulier ou au pluriel  

| Param | Type | Description |
| --- | --- | --- |
| n | <code>integer</code> | un entier désignant le cardinal de facteurs négatifs dans un produit |

**Example**  
```js
orth_facteurs_negatifs(0) ou orth_facteurs_negatifs(1) renvoie 'facteur negatif'
```
**Example**  
```js
orth_facteurs_negatifs(7) renvoie 'facteurs negatifs'
```
<a name="Relatif..setRegleSigneProduit"></a>

### Relatif~setRegleSigneProduit(...n) ⇒ <code>string</code>
**Kind**: inner method of [<code>Relatif</code>](#Relatif)  
**Returns**: <code>string</code> - Renvoie la règle qui permet de justifier le signe d'un produit de relatifs adaptée à la liste passée en paramètre.  

| Param | Type | Description |
| --- | --- | --- |
| ...n | <code>any</code> | une liste de deux ou plus de nombres relatifs qui constituent les facteurs du produit |

**Example**  
```js
setRegleProduitFacteurs([1,-2,-8,5]) renvoie le string 'Il y a 2 facteurs négatifs, le nombre de facteurs négatifs est pair donc le produit est positif.'
```
<a name="Relatif..setRegleSigneQuotient"></a>

### Relatif~setRegleSigneQuotient(...num, ...den) ⇒ <code>string</code>
**Kind**: inner method of [<code>Relatif</code>](#Relatif)  
**Returns**: <code>string</code> - Renvoie la règle qui permet de justifier le signe d'un produit de relatifs adaptée à la liste passée en paramètre.  

| Param | Type | Description |
| --- | --- | --- |
| ...num | <code>any</code> | une liste de deux ou plus de nombres relatifs qui constituent les facteurs du numérateur |
| ...den | <code>any</code> | une liste de deux ou plus de nombres relatifs qui constituent les facteurs du dénominateur |

**Example**  
```js
setRegleProduitQuotient([1,-2],[-8,5]) renvoie le string 'La somme des facteurs négatifs du numérateur et des facteurs négatifs du dénominateur vaut 2, ce nombre est pair donc le quotient est positif.'
```
<a name="ListeFraction"></a>

## ListeFraction
Classe Fraction - Méthodes utiles sur les collections de fractions

**Kind**: global class  
**Author**: Sébastien Lozano  

* [ListeFraction](#ListeFraction)
    * [~sortFractions(...fractions)](#ListeFraction..sortFractions) ⇒ <code>array</code>
    * [~ppcm(n)](#ListeFraction..ppcm) ⇒ <code>number</code>
    * [~reduceSameDenominateur(...fractions)](#ListeFraction..reduceSameDenominateur) ⇒ <code>array</code>
    * [~fraction_simplifiee()](#ListeFraction..fraction_simplifiee) ⇒

<a name="ListeFraction..sortFractions"></a>

### ListeFraction~sortFractions(...fractions) ⇒ <code>array</code>
**Kind**: inner method of [<code>ListeFraction</code>](#ListeFraction)  
**Returns**: <code>array</code> - renvoie un tableau avec les numérateurs et les dénominateurs triés selon la croissance des quotients [n_frac_min,d_frac_min,...,n_frac_max,d_frac_max]  

| Param | Type | Description |
| --- | --- | --- |
| ...fractions | <code>any</code> | contient la liste des numérateurs et denominateurs dans l'ordre n1,d1,n2,d2, ... de deux ou plus de fractions |

**Example**  
```js
sortFraction(1,2,1,5,1,4,1,3) renvoie [1,5,1,4,1,3,1,2] 
```
<a name="ListeFraction..ppcm"></a>

### ListeFraction~ppcm(n) ⇒ <code>number</code>
fonction locale pour trouver le ppcm d'un nombre indeterminé d'entiers

**Kind**: inner method of [<code>ListeFraction</code>](#ListeFraction)  
**Returns**: <code>number</code> - renvoie le ppcm des nombres entiers passés dans le paramètre du reste n  

| Param | Type | Description |
| --- | --- | --- |
| n | <code>integer</code> | parametre du reste contenant une liste d'entiers * la liste d'entiers doit être passé dans un tableau |

**Example**  
```js
ppcm(2,6,4,15) renvoie 60
```
<a name="ListeFraction..reduceSameDenominateur"></a>

### ListeFraction~reduceSameDenominateur(...fractions) ⇒ <code>array</code>
**Kind**: inner method of [<code>ListeFraction</code>](#ListeFraction)  
**Returns**: <code>array</code> - renvoie un tableau de numérateurs et de dénominateurs avec le même dénominateur dans l'ordre initial.
* Le dénominateur choisi est toujours le ppcm
* Les fractions ne sont pas réduites  

| Param | Type | Description |
| --- | --- | --- |
| ...fractions | <code>any</code> | contient la liste des numérateurs et des dénominateurs dans l'ordre n1,d1,n2,d2, ... de deux ou plus de fractions |

**Example**  
```js
reduceSameDenominateur(1,2,1,5,2,3) renvoie [15,30,6,30,20,30]
```
<a name="ListeFraction..fraction_simplifiee"></a>

### ListeFraction~fraction\_simplifiee() ⇒
**ATTENTION Fonction clonée dans la boîte à outils**

**Kind**: inner method of [<code>ListeFraction</code>](#ListeFraction)  
**Returns**: Retourne le numérateur et le dénominateur de la fraction passée en argument sous la forme (numérateur,dénominateur)réduite au maximum dans un tableau [numérateur,dénominateur]  
**Author**: Rémi Angot  
<a name="Fraction"></a>

## Fraction
Méthodes utiles sur les fractions

**Kind**: global class  
**Author**: Jean-Claude Lhote et Sébastien Lozano  

* [Fraction](#Fraction)
    * [new Fraction(num, den)](#new_Fraction_new)
    * [.num](#Fraction+num)
    * [.den](#Fraction+den)
    * [.representation(depart, type)](#Fraction+representation)
    * [.multiplieEntier(n)](#Fraction+multiplieEntier) ⇒ <code>object</code>
    * [.multiplieEntierIrred(n)](#Fraction+multiplieEntierIrred) ⇒ <code>object</code>

<a name="new_Fraction_new"></a>

### new Fraction(num, den)

| Param | Type | Description |
| --- | --- | --- |
| num | <code>number</code> | numérateur |
| den | <code>number</code> | dénominateur |

<a name="Fraction+num"></a>

### fraction.num
**Kind**: instance property of [<code>Fraction</code>](#Fraction)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| numérateur | <code>integer</code> | optionnel, par défaut la valeur vaut 0 |

<a name="Fraction+den"></a>

### fraction.den
**Kind**: instance property of [<code>Fraction</code>](#Fraction)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| dénominateur | <code>integer</code> | optionnel, par défaut la valeur vaut 1 |

<a name="Fraction+representation"></a>

### fraction.representation(depart, type)
**Kind**: instance method of [<code>Fraction</code>](#Fraction)  

| Param | Type | Description |
| --- | --- | --- |
| depart | <code>number</code> | N° de la première part coloriée (0 correspond à la droite du centre) |
| type | <code>\*</code> | 'gateau' ou 'segment' ou 'barre' |

<a name="Fraction+multiplieEntier"></a>

### fraction.multiplieEntier(n) ⇒ <code>object</code>
**Kind**: instance method of [<code>Fraction</code>](#Fraction)  
**Returns**: <code>object</code> - fraction multipliée par n  

| Param | Type | Description |
| --- | --- | --- |
| n | <code>integer</code> | entier par lequel multiplier la fraction |

<a name="Fraction+multiplieEntierIrred"></a>

### fraction.multiplieEntierIrred(n) ⇒ <code>object</code>
**Kind**: instance method of [<code>Fraction</code>](#Fraction)  
**Returns**: <code>object</code> - fraction multipliée par n simplifiée  

| Param | Type | Description |
| --- | --- | --- |
| n | <code>integer</code> | entier par lequel multiplier la fraction |

<a name="epsilon"></a>

## epsilon
fonctions de comparaison pour les nombres en virgule flottante afin d'éviter les effets de la conversion en virgule flottante.

**Kind**: global constant  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>number</code> | premier nombre |
| b | <code>number</code> | deuxième nombre |
| tolerance | <code>number</code> | seuil positif en dessous duquel une valeur est considérée comme nulle valeur de tolérance par défaut : 0.000001 = constante epsilon définie ci-dessous. |

<a name="nomsPossibles"></a>

## nomsPossibles : <code>array</code>
liste de noms possibles pour un triangle

**Kind**: global constant  
<a name="denominateurs_amis"></a>

## denominateurs\_amis : <code>array</code>
tableau de tableaux de dénominateurs qui vont bien ensemble pour les calculs
le tableau [12,2,3,4,6] faisait planter 4C25-0

**Kind**: global constant  
<a name="Frac"></a>

## Frac : <code>object</code>
objet générique pour accéder à tout moment aux méthodes et proprétés de la classe Fraction()

**Kind**: global constant  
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

<a name="liste_de_question_to_contenu_sans_numero_et_sans_consigne"></a>

## liste\_de\_question\_to\_contenu\_sans\_numero\_et\_sans\_consigne(argument)
Utilise this.liste\_questions et this.liste\_corrections pour remplir this.contenu et this.contenu_correction

Uniquement en version LaTeX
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
<a name="strRandom"></a>

## strRandom()
Créé un string aléatoire 

strRandom({
 includeUpperCase: true,
 includeNumbers: true,
 length: 5,
 startsWithLowerCase: true
});

// renvoie par exemple : "iL0v3"

**Kind**: global function  
**Source**: https://www.equinode.com/blog/article/generer-une-chaine-de-caracteres-aleatoire-avec-javascript  
<a name="enleve_element"></a>

## enleve\_element(liste, element)
Enlève toutes les occurences d'un élément d'un tableau donné

**Kind**: global function  
**Author**: Rémi Angot  

| Param |
| --- |
| liste | 
| element | 

<a name="enleve_element_bis"></a>

## enleve\_element\_bis()
Enlève toutes les occurences d'un élément d'un tableau donné mais sans modifier le tableau en paramètre et renvoie le tableau modifié

**Kind**: global function  
**Auteur**: Rémi Angot & Jean-Claude Lhote  
<a name="enleve_element_No"></a>

## enleve\_element\_No()
Enlève l'élément index d'un tableau

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="enleve_element_No_bis"></a>

## enleve\_element\_No\_bis()
Enlève l'élément index d'un tableau sans modifier le tableau et retourne le résultat

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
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
<a name="compare_nombres"></a>

## compare\_nombres()
Fonction de comparaison à utiliser avec tableau.sort(compare_nombres)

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
<a name="exposant"></a>

## exposant()
Gère l'écriture de l'exposant en mode text

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
// 'dm'+exposant(3)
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
<a name="ecriture_nombre_relatifc"></a>

## ecriture\_nombre\_relatifc(a)
Idem ecriture_nombre_relatif avec le code couleur : vert si positif, rouge si négatif, noir si nul

**Kind**: global function  

| Param | Type |
| --- | --- |
| a | <code>number</code> | 

<a name="ecriture_algebrique"></a>

## ecriture\_algebrique()
Ajoute le + devant les nombres positifs

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
//+3 ou -3
```
<a name="ecriture_algebriquec"></a>

## ecriture\_algebriquec(a)
Idem ecriture_algebrique mais retourne le nombre en couleur (vert si positif, rouge si négatif et noir si nul)

**Kind**: global function  

| Param | Type |
| --- | --- |
| a | <code>number</code> | 

<a name="ecriture_parenthese_si_negatif"></a>

## ecriture\_parenthese\_si\_negatif()
Ajoute des parenthèses aux nombres négatifs

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
// 3 ou (-3)
```
<a name="ecriture_parenthese_si_moins"></a>

## ecriture\_parenthese\_si\_moins()
Ajoute des parenthèses si une expression commence par un moins

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
// (-3x)
```
<a name="valeur_base"></a>

## valeur\_base()
Renvoie la valeur du chiffre (8->8, A->10, B->11...)

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="produit_matrice_vecteur_3x3"></a>

## produit\_matrice\_vecteur\_3x3(matrice, vecteur)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| matrice | <code>array</code> | M tableau 3x3 nombres |
| vecteur | <code>array</code> | A tableau 3 nombres Fonction pouvant être utilisée en 2d avec des coordonnées homogènes elle retourne le vecteur [x,y,z] résultat de M.A |

<a name="produit_matrice_matrice_3x3"></a>

## produit\_matrice\_matrice\_3x3(matrice1, matrice2)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| matrice1 | <code>array</code> | Matrice A |
| matrice2 | <code>array</code> | Matrice B retourne la matrice A.B |

<a name="changement_de_base_ortho_tri"></a>

## changement\_de\_base\_ortho\_tri(point)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| point | <code>array</code> | calcule les coordonnées d'un point donné par ses coordonnées en repère orthonormal en repère (O,I,J) tel que IOJ=60° |

<a name="changement_de_base_tri_ortho"></a>

## changement\_de\_base\_tri\_ortho(point)
**Kind**: global function  
**Auteur**: Jean-CLaude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| point | <code>array</code> | Changement de base inverse de la fonction précédente |

<a name="image_point_par_transformation"></a>

## image\_point\_par\_transformation(transformation, pointA, pointO, vecteur, rapport)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| transformation | <code>number</code> |  | Entier déterminant la transformation voulue  * 1=symétrie / passant par O *2=symétrie \ passant par O *3=symétrie _ passant par O *4=symétrie | passant par O *5= rotation 90° anti-horaire centre O *6= rotation 90° horaire centre O *7= symétrie centrale centre O *11= rotation 60° anti-horaire centre O *12= rotation 60° horaire centre O *13= rotation 120° anti-horaire centre O *14= rotation 120° horaire centre O *8= translation coordonnées de O = vecteur de translation *9= homothétie. centre O rapport k *10= homothétie. centre O rapport 1/k |
| pointA | <code>array</code> |  | Point dont on cherche l'image |
| pointO | <code>array</code> |  | Centre du repère local pour les symétries, centre pour les rotations et les homothéties |
| vecteur | <code>array</code> |  | Vecteur de la translation |
| rapport | <code>number</code> | <code>1</code> | rapport d'homothétie |

<a name="signe"></a>

## signe()
Retourne le signe d'un nombre

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
// + ou -
```
<a name="unSiPositifMoinsUnSinon"></a>

## unSiPositifMoinsUnSinon(a)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>number</code> | -1 si a est négatif, 1 sinon. |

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
* **ATTENTION Fonction clonée dans la classe Fraction()**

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
<a name="produits_en_croix"></a>

## produits\_en\_croix()
Retourne l'égalité des produits en croix à partir d'un tableau contenant les deux fractions [[a,b],[c,d]] pour a/b=c/d retourne ad=bc
Le résultat est un string en mode maths inline

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="quatrieme_proportionnelle"></a>

## quatrieme\_proportionnelle()
Retourne la quatrième proportionnelle de 3 nombres en fonction d'une précision demandée
Le résultat est un string qui doit être entouré de $ pour le mode mathématiques

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="reduire_ax_plus_b"></a>

## reduire\_ax\_plus\_b(a, b)
renvoie une chaine correspondant à l'écriture réduite de ax+b selon les valeurs de a et b

**Kind**: global function  

| Param | Type |
| --- | --- |
| a | <code>number</code> | 
| b | <code>number</code> | 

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
<a name="nombreDecimal"></a>

## nombreDecimal()
Utilise Algebrite pour s'assurer qu'il n'y a pas d'erreur dans les calculs avec des décimaux
Le 2e argument facultatif permet de préciser l'arrondi souhaité

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_nombrec"></a>

## tex\_nombrec()
Utilise Algebrite pour s'assurer qu'il n'y a pas d'erreur dans les calculs avec des décimaux et retourne un string avec la virgule comme séparateur décimal

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_nombrecoul"></a>

## tex\_nombrecoul(expression)
renvoie le résultat de l'expression en couleur (vert=positif, rouge=négatif, noir=nul)

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| expression | <code>string</code> | l'expression à calculer |

<a name="somme_des_termes_par_signe"></a>

## somme\_des\_termes\_par\_signe()
Renvoit un tableau (somme des termes positifs, somme des termes négatifs)

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="trie_positifs_negatifs"></a>

## trie\_positifs\_negatifs(liste)
prend une liste de nombres relatifs et la retourne avec les positifs au début et les négatifs à la fin.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| liste | <code>array</code> | la liste de nombres à trier |

<a name="creerNomDePolygone"></a>

## creerNomDePolygone()
Créé un string de nbsommets caractères dans l'ordre alphabétique et en majuscule qui ne soit pas dans la liste donnée en 2e argument

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="possedeUnCaractereInterdit"></a>

## possedeUnCaractereInterdit()
Vérifie dans un texte si un de ses caractères appartient à une liste à éviter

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
<a name="tex_introduction"></a>

## tex\_introduction()
* Recopie le texte.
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

<a name="enumerate"></a>

## enumerate(liste, spacing)
Renvoit une liste HTML ou LaTeX suivant le contexte

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Description |
| --- | --- |
| liste | une liste de questions |
| spacing | interligne (line-height en css) |

<a name="html_paragraphe"></a>

## html\_paragraphe(string)
Renvoit un paragraphe HTML à partir d'un string

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param |
| --- |
| string | 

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
<a name="sp"></a>

## sp()
Renvoie un espace insécable pour le mode texte suivant la sorite html ou Latex.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="nombre_avec_espace"></a>

## nombre\_avec\_espace()
Renvoit un nombre dans le format français (séparateur de classes)
Fonctionne sans le mode maths contrairement à tex_nombre()

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="string_nombre"></a>

## string\_nombre()
Renvoit un nombre dans le format français (séparateur de classes) version sans Katex (pour les SVG)

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="mise_en_evidence"></a>

## mise\_en\_evidence()
Met en couleur et en gras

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

<a name="texte_gras"></a>

## texte\_gras(texte)
Met gras un texte

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Type | Description |
| --- | --- | --- |
| texte | <code>string</code> | à mettre en gras |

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
<a name="premiere_lettre_en_majuscule"></a>

## premiere\_lettre\_en\_majuscule()
Convertit en majuscule la première lettre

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
<a name="printlatex"></a>

## printlatex()
Utilise printlatex et quote de Algebrite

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
<a name="SVG_Axe_vertical"></a>

## SVG\_Axe\_vertical(mon_svg, start, end, absO, DeltaY)
Trace un axe vertical gradué

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| mon_svg | <code>string</code> | l'id du svg |
| start | <code>number</code> | ordonnée du début de l'axe en pixels (end-start=longueur del'axe) |
| end | <code>number</code> | ordonnée de fin del'axe en pixels |
| absO | <code>number</code> | position en abscisse de l'axe en pixels |
| DeltaY | <code>number</code> | Nombre entier de graduations à faire sur la longueur de l'axe. |

<a name="SVG_Axe_horizontal"></a>

## SVG\_Axe\_horizontal(mon_svg, start, end, absO, DeltaX)
Trace un axe horizontal gradué

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| mon_svg | <code>string</code> | l'id du svg |
| start | <code>number</code> | abscisse du début de l'axe en pixels (end-start=longueur del'axe) |
| end | <code>number</code> | abscisse de fin del'axe en pixels |
| absO | <code>number</code> | position en ordonnée de l'axe en pixels |
| DeltaX | <code>number</code> | Nombre entier de graduations à faire sur la longueur de l'axe. |

<a name="SVG_grille"></a>

## SVG\_grille(mon_svg, absO, ordO, tailleX, tailleY, DeltaX, DeltaY, subX, subY)
Place une grille de points dans un repère au sein d'un SVG

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| mon_svg | <code>string</code> | l'id du svg |
| absO | <code>number</code> | abscisse du point de départ de la grille (normalement 0) |
| ordO | <code>number</code> | ordonnée du point de départ de la grille (normalement 0) |
| tailleX | <code>number</code> | largeur totale de la grille en pixels |
| tailleY | <code>number</code> | hauteur totale de la grille en pixels |
| DeltaX | <code>number</code> | nombre de graduations horizontales |
| DeltaY | <code>number</code> | nombre de graduations verticales |
| subX | <code>number</code> | coefficient de fractionnement de la grille en abscisse |
| subY | <code>number</code> | coefficient de fractionnement de la grille en ordonéée |

<a name="SVG_graduation"></a>

## SVG\_graduation(mon_svg, origine, pas, derniere_graduation, taille, y, couleur, width)
Trace une graduation sur le SVG

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Default | Description |
| --- | --- | --- |
| mon_svg |  | Objet SVG |
| origine |  | abscisse en pixel de la première graduation |
| pas |  | distance en pixels entre deux graduations |
| derniere_graduation |  | abscisse limite en pixel |
| taille | <code>10</code> | taille verticale |
| y | <code>50</code> | ordonnée de la droite |
| couleur | <code>black</code> | couleur de la graduation |
| width | <code>5</code> | largeur de la graduation |

<a name="SVG_label"></a>

## SVG\_label(liste_d_abscisses, y, couleur, opacite)
Ecris des nombres ou des textes à une position donnée dans un SVG

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Type | Description |
| --- | --- | --- |
| liste_d_abscisses | <code>array</code> | [[nombre à écrire,abscisse,ordonnée]] |
| y | <code>number</code> | leading pour position du texte sur la ligne |
| couleur | <code>string</code> | couleur du nombre |
| opacite | <code>number</code> | valeur d'opacité entre 0 et 1 |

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

<a name="SVG_tracer_point"></a>

## SVG\_tracer\_point(mon_svg, x, y, nom, couleur, shiftxnom, shiftynom, montrer_coord)
**Kind**: global function  
**Auteur**: Rémi Angot et Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| mon_svg | <code>any</code> | L'id du SVG |
| x | <code>number</code> | l'abscisse du point |
| y | <code>number</code> | l'ordonnée du point |
| nom | <code>string</code> | le nom du point |
| couleur | <code>string</code> | la couleur du point |
| shiftxnom | <code>number</code> | décallage en abscisse pour le nom du point |
| shiftynom | <code>number</code> | décallage en ordonnée pour le nom du point |
| montrer_coord | <code>array</code> | cas 1 : [false] rien n'est ajouté, cas 2 : [true, absAxeX, ordAxeY] trace des flèches jusqu'aux axes |

<a name="SVG_tracer_flecheH"></a>

## SVG\_tracer\_flecheH(mon_svg, x, y)
Trace une flèche dans le SVG pour une demi-droite graduée

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Type | Description |
| --- | --- | --- |
| mon_svg | <code>any</code> | l'identifiant du SVG |
| x | <code>number</code> | l'abscisse de la pointe |
| y | <code>number</code> | l'ordonnée de la pointe |

<a name="SVG_tracer_flecheV"></a>

## SVG\_tracer\_flecheV(mon_svg, x, y)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| mon_svg | <code>string</code> | l'identifiant du SVG |
| x | <code>number</code> | l'abscisse de la pointe de la flèche |
| y | <code>number</code> | l'ordonnée de la pointe de la flèche |

<a name="SVG_tracer_droite_flecheV"></a>

## SVG\_tracer\_droite\_flecheV(mon_svg, x1, y1, x2, y2, couleur, pointilles)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| mon_svg | <code>string</code> | l'identifiant du SVG |
| x1 | <code>number</code> | (x1,y1)=point de départ de la flèche verticale (x1=x2 en général) |
| y1 | <code>number</code> |  |
| x2 | <code>number</code> | (x2,y2)=point d'arrivée de la flèche |
| y2 | <code>number</code> |  |
| couleur | <code>string</code> | couleur de la flèche |
| pointilles | <code>number</code> | longueur des pointillés et des espaces entre les pointillés |

<a name="SVG_tracer_droite_flecheH"></a>

## SVG\_tracer\_droite\_flecheH(mon_svg, x1, y1, x2, y2, couleur, pointilles)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| mon_svg | <code>string</code> | l'identifiant du SVG |
| x1 | <code>number</code> | (x1,y1)=point de départ de la flèche horizontale (y1=y2 en général) |
| y1 | <code>number</code> |  |
| x2 | <code>number</code> | (x2,y2)=point d'arrivée de la flèche |
| y2 | <code>number</code> |  |
| couleur | <code>string</code> | couleur de la flèche |
| pointilles | <code>number</code> | longueur des pointillés et des espaces entre les pointillés |

<a name="SVG_Tracer_droite"></a>

## SVG\_Tracer\_droite(mon_svg, tailleX, tailleY, Xmin, Xmax, Ymin, Ymax, OrdX0, Pente, couleur, nom)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| mon_svg | <code>string</code> | l'identifiant du SVG |
| tailleX | <code>number</code> | largeur en pixels du SVG |
| tailleY | <code>number</code> | hauteur en pixels du SVG |
| Xmin | <code>number</code> | l'abscisse minimale du repère |
| Xmax | <code>number</code> | l'abscisse maximale du repère |
| Ymin | <code>number</code> | l'ordonnée minimale du repère |
| Ymax | <code>number</code> | l'ordonnée maximale du repère |
| OrdX0 | <code>number</code> | l'ordonnée à l'origine de la droite à tracer |
| Pente | <code>number</code> | la Pente de la droite à tracer. |
| couleur | <code>string</code> | la couleur de la droite à tracer |
| nom | <code>string</code> | le nom de la droite à tracer |

<a name="Latex_Tracer_droite"></a>

## Latex\_Tracer\_droite(Xmin, Xmax, Ymin, Ymax, OrdX0, Pente, couleur, nom) ⇒ <code>string</code>
**Kind**: global function  
**Returns**: <code>string</code> - Le code Latex à intégrer dans un environnement {tikzpicture}  
**Auteur**: Jean-Claude Lhote et Rémi Angot  

| Param | Type | Description |
| --- | --- | --- |
| Xmin | <code>number</code> | l'abscisse minimum du repère |
| Xmax | <code>number</code> | l'abscisse maximum du repère |
| Ymin | <code>number</code> | l'ordonnée minimum du repère |
| Ymax | <code>number</code> | l'ordonnée maximum du repère |
| OrdX0 | <code>number</code> | l'ordonnée à l'origine de la droite à tracer |
| Pente | <code>number</code> | le coefficient directeur de la droite à tracer |
| couleur | <code>string</code> | la couleur de la droite à tracer |
| nom | <code>string</code> | le nom de la droite |

<a name="SVG_repere"></a>

## SVG\_repere(mon_svg, Xmin, Xmax, Ymin, Ymax, subX, subY, tailleX, tailleY, grille) ⇒
**Kind**: global function  
**Returns**: Les coordonnées des axes dans le SVG  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| mon_svg | <code>string</code> | l'Identifiant du SVG |
| Xmin | <code>number</code> | l'abscisse minimum (doit être entier. Si positif, on prendra 0 comme minimum) |
| Xmax | <code>number</code> | l'abscisse maximum (doit être entier > Xmin) |
| Ymin | <code>number</code> | l'ordonnée minimum (doit être entier. Si positif, on prendra 0 comme minimum) |
| Ymax | <code>number</code> | l'ordonnée maximum (doit être entier > Ymin) |
| subX | <code>number</code> | coefficient de fractionnement de l'unité en X |
| subY | <code>number</code> | coefficient de fractionnement de l'unité en Y |
| tailleX | <code>number</code> | Nombre de pixels de largeur pour le SVG (>100 !) |
| tailleY | <code>number</code> | Nombre de pixels de hauteur pour le SVG  (>100 !) |
| grille | <code>boolean</code> | Faut-il dessiner une grille ? true si Oui false si Non. |

<a name="Latex_repere"></a>

## Latex\_repere(Xmin, Xmax, Ymin, Ymax, subX, subY, grille) ⇒ <code>string</code>
Trace un repère en Latex avec une grille

**Kind**: global function  
**Returns**: <code>string</code> - Renvoie le code Latex correspondant  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| Xmin | <code>number</code> | l'abscisse minimum (doit être entier. Si positif, on prendra 0 comme minimum) |
| Xmax | <code>number</code> | l'abscisse maximum (doit être entier > Xmin) |
| Ymin | <code>number</code> | l'ordonnée minimum (doit être entier. Si positif, on prendra 0 comme minimum) |
| Ymax | <code>number</code> | l'ordonnée maximum (doit être entier > Ymin) |
| subX | <code>number</code> | coefficient de fractionnement de l'unité en X |
| subY | <code>number</code> | coefficient de fractionnement de l'unité en Y |
| grille | <code>boolean</code> | Faut-il dessiner une grille ? true si Oui false si Non. |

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

## Latex\_reperage\_sur\_un\_axe(origine, pas1, pas2, points_inconnus, points_connus, fraction)
Trace un axe gradué horizontal avec des points placés dessus en Latex

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Description |
| --- | --- |
| origine | la première abscisse de la droite ou demi-droite |
| pas1 | le fractionnement de l'unité utilisé : 10 pour 0,1 ; 2 pour 0,5 ... |
| pas2 | Idem pas1 pour la petite graduation |
| points_inconnus | tableau tableau [Nom,nb_pas1,nb_pas2,affiche_ou_pas] |
| points_connus | tableau [valeur,nb_pas1,nb_pas2] |
| fraction | booléen : true pour fraction, false pour décimaux |

<a name="tex_graphique"></a>

## tex\_graphique(string)
Utilise pgfplots pour tracer la courbe représentative de f dans le repère avec -10 < x < 10 et -8 < y < 8

**Kind**: global function  
**Author**: Rémi Angot  

| Param | Description |
| --- | --- |
| string | expression de fonction |

<a name="MatriceCarree"></a>

## MatriceCarree()
Classe MatriceCarree

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="determinant"></a>

## determinant()
Méthode : Calcule le déterminant de la matrice carrée

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="matrice_reduite"></a>

## matrice\_reduite()
Méthode : m=M.matrice_reduite(l,c) retourne une nouvelle matrice obtenue à partir de la matrice M (carrée) en enlevant la ligne l et la colonne c
(Utilisée dans le calcul du déterminant d'une matrice carrée.)

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="resol_sys_lineaire_2x2"></a>

## resol\_sys\_lineaire\_2x2()
Fonction qui retourne les coefficients a et b de f(x)=ax²+bx+c à partir des données de x1,x2,f(x1),f(x2) et c.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="resol_sys_lineaire_3x3"></a>

## resol\_sys\_lineaire\_3x3()
Fonction qui retourne les coefficients a, b et c de f(x)=ax^3 + bx² + cx + d à partir des données de x1,x2,x3,f(x1),f(x2),f(x3) et d (entiers !)
sous forme de fraction irréductible. Si pas de solution (déterminant nul) alors retourne [[0,0],[0,0],[0,0]]

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="crible_polynome_entier"></a>

## crible\_polynome\_entier()
Fonction qui cherche une fonction polynomiale de degré 3 dont les coefficients a, b et c de f(x)=ax^3 + bx² + cx + d
sont des fractions dont le dénominateur est inférieur à 10 et pour laquelle l'image de 3 entiers compris entre -10 et 10 
sont des entiers compris eux aussi entre -10 et 10

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="cherche_min_max_f"></a>

## cherche\_min\_max\_f()
Fonction qui cherche les minimas et maximas d'une fonction polynomiale f(x)=ax^3 + bx² + cx + d
retourne [] si il n'y en a pas, sinon retourne [[x1,f(x1)],[x2,f(x2)] ne précise pas si il s'agit d'un minima ou d'un maxima.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="cherche_polynome_deg3_a_extrema_fixes"></a>

## cherche\_polynome\_deg3\_a\_extrema\_fixes()
retourne les coefficients d'un polynome de degré 3 dont la dérivée s'annule en  x1 et x2 et tel que f(x1)=y1 et f(x2)=y2.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="simpExp"></a>

## simpExp(b, e)
Fonction pour simplifier l'ecriture lorsque l'exposant vaut 0 ou 1
retourne 1, la base ou rien

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Description |
| --- | --- |
| b | base |
| e | exposant |

<a name="simpNotPuissance"></a>

## simpNotPuissance(b, e)
Fonction pour simplifier les notations puissance dans certains cas
si la base vaut 1 ou -1 quelque soit l'exposant, retourne 1 ou -1,
si la base est négative on teste la parité de l'exposant pour alléger la notation sans le signe
si l'exposant vaut 0 ou 1 retourne 1, la base ou rien

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Description |
| --- | --- |
| b | base |
| e | exposant |

<a name="eclatePuissance"></a>

## eclatePuissance(b, e, couleur)
Fonction pour écrire en couleur la forme éclatée d'une puissance

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Description |
| --- | --- |
| b | base |
| e | exposant |
| couleur |  |

<a name="reorganiseProduitPuissance"></a>

## reorganiseProduitPuissance(b1, b2, e, couleur1, couleur2)
Fonction pour écrire avec deux couleurs la forme éclatée d'un produit de puissances de même exposant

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

## modal\_texte\_long(numero_de_l_exercice, titre, texte, label_bouton, icone)
Créé un bouton pour une aide modale avec un titre et un texte

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Default | Description |
| --- | --- | --- |
| numero_de_l_exercice |  |  |
| titre |  |  |
| texte |  |  |
| label_bouton | <code>Aide</code> | Titre du bouton (par défaut Aide) |
| icone | <code>info circle</code> | Nom de l'icone (par défaut c'est info circle icon), liste complète sur https://semantic-ui.com/elements/icon.html |

<a name="modal_url"></a>

## modal\_url(numero_de_l_exercice, titre, texte, label_bouton, icone)
Créé un bouton pour une aide modale avec un titre et un texte

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Description |
| --- | --- |
| numero_de_l_exercice |  |
| titre |  |
| texte |  |
| label_bouton | Titre du bouton (par défaut Aide) |
| icone | Nom de l'icone (par défaut c'est info circle icon), liste complète sur https://semantic-ui.com/elements/icon.html |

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

<a name="modal_video"></a>

## modal\_video(id_du_modal, url_video, texte, label_bouton, icone)
Créé un bouton pour une aide modale avec une vidéo

**Kind**: global function  
**Auteur**: Sébastien Lozano  

| Param | Default | Description |
| --- | --- | --- |
| id_du_modal |  | désigne l'id du modal qui doit être unique |
| url_video |  |  |
| texte |  | Texte court qui sera affiché comme un titre |
| label_bouton | <code>Vidéo</code> | Titre du bouton (par défaut Vidéo) |
| icone | <code>file video outline</code> | Nom de l'icone (par défaut c'est file video outline icon), liste complète sur https://semantic-ui.com/elements/icon.html |

<a name="modal_image"></a>

## modal\_image(numero_de_l_exercice, url_image, texte, label_bouton, icone)
**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| numero_de_l_exercice | <code>number</code> |  |  |
| url_image | <code>string</code> |  |  |
| texte | <code>string</code> |  | = ce qui est écrit sur le bouton à côté de l'icône d'image. |
| label_bouton | <code>string</code> | <code>&quot;Illustration&quot;</code> | = ce qui est écrit en titre de l'image |
| icone | <code>string</code> | <code>&quot;image&quot;</code> |  |

<a name="liste_diviseurs"></a>

## liste\_diviseurs(n)
Renvoie un tableau contenant les diviseurs d'un nombre entier, rangés dans l'ordre croissant

**Kind**: global function  
**Auteur**: Sébastien Lozano  

| Param | Type |
| --- | --- |
| n | <code>integer</code> | 

<a name="tikz_machine_maths"></a>

## tikz\_machine\_maths(nom, etape1, etape2, etape3, x_ligne1, x_ligne2, y_ligne1, y_ligne2)
Crée une machine mathématique Tikz pour la version LaTeX

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Type | Description |
| --- | --- | --- |
| nom | <code>string</code> | nom de la machine en mode maths! |
| etape1 | <code>string</code> | chaine en mode maths attention aux espaces et accents |
| etape2 | <code>string</code> | chaine en mode maths attention aux espaces et accents |
| etape3 | <code>string</code> | chaine en mode maths attention aux espaces et accents |
| x_ligne1 | <code>string</code> | chaine en mode maths attention aux espaces et accents |
| x_ligne2 | <code>string</code> | chaine en mode maths attention aux espaces et accents |
| y_ligne1 | <code>string</code> | chaine en mode maths attention aux espaces et accents |
| y_ligne2 | <code>string</code> | chaine en mode maths attention aux espaces et accents |

<a name="tikz_machine_diag"></a>

## tikz\_machine\_diag(nom, x_ant, etapes_expressions)
Crée un diagramme tikz pour une machine maths

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Type | Description |
| --- | --- | --- |
| nom | <code>string</code> | nom de la fonction |
| x_ant | <code>string</code> | nom du nombre de départ |
| etapes_expressions | <code>array</code> | tableau contenant les etapes et le expressions algébriques attention mode maths pour les chaines |

<a name="katex_Popup"></a>

## katex\_Popup(texte, titrePopup, textePopup)
Crée un popup html avec un icon info, éventuellement avec du contenu LaTeX

**Kind**: global function  
**Auteur**: Sébastien Lozano  

| Param | Type |
| --- | --- |
| texte | <code>string</code> | 
| titrePopup | <code>string</code> | 
| textePopup | <code>string</code> | 

<a name="sansAccent"></a>

## sansAccent(str)
Ecrit un string sans accents

**Kind**: global function  
**Author**: Sébastien Lozano 
source --> http://www.finalclap.com/faq/257-javascript-supprimer-remplacer-accent  

| Param | Type |
| --- | --- |
| str | <code>string</code> | 

<a name="katex_Popup2"></a>

## katex\_Popup2(numero, type, titrePopup, texte, textePopup)
Crée un popup html avec une icône info ou un bouton modal suivant le type donné :0=Latex inline compatible, 1=bouton modal texte long, 2=bouton modal image.
ATTENTION la variable texte doit exactement correspondre au nom de l'image sans l'extension  et etre au format png

**Kind**: global function  
**Auteur**: Jean-claude Lhote & Rémi Angot & Sebastien Lozano  

| Param | Type | Description |
| --- | --- | --- |
| numero | <code>number</code> |  |
| type | <code>number</code> |  |
| titrePopup | <code>string</code> | = Le titre du texte dévoilé par le bouton |
| texte | <code>string</code> | = Ce qu'il y a sur le bouton qui doit exactement etre le nom de l'image sans l'extension |
| textePopup | <code>string</code> | = Le texte dévoilé par le bouton ou l'url de l'image. |

<a name="num_alpha"></a>

## num\_alpha(k)
Crée une liste de questions alphabétique

**Kind**: global function  
**Auteur**: Sébastien Lozano  

| Param | Type | Description |
| --- | --- | --- |
| k | <code>number</code> | valeur numérique |

<a name="SVG_fleche_machine_maths"></a>

## SVG\_fleche\_machine\_maths(groupe, chemin, couleur)
Crée une flèche orange pour la fonction machine

**Kind**: global function  
**Auteur**: Sébastien Lozano  

| Param | Type | Description |
| --- | --- | --- |
| groupe | <code>object</code> | groupe svg |
| chemin | <code>string</code> | path pour la ligne |
| couleur | <code>string</code> | couleur |

<a name="SVG_chemin"></a>

## SVG\_chemin(groupe, chemin, couleur)
Trace un chemin pour un groupe donné avec une couleur donnée

**Kind**: global function  
**Auteur**: Sébastien Lozano  

| Param | Type | Description |
| --- | --- | --- |
| groupe | <code>object</code> | groupe |
| chemin | <code>string</code> | path |
| couleur | <code>string</code> | couleur |

<a name="SVG_machine_diag_3F1_act_mono"></a>

## SVG\_machine\_diag\_3F1\_act\_mono(id_du_div, w, h, nom, x_ant, etapes_expressions)
Crée un diagramme pour une fonction arithmétique à une étape produit

**Kind**: global function  
**Auteur**: Sébastien Lozano  

| Param | Type | Description |
| --- | --- | --- |
| id_du_div | <code>string</code> | id du div contenant le SVG |
| w | <code>number</code> | largeur du div du svg |
| h | <code>numer</code> | hauteur du div du svg |
| nom | <code>string</code> | nom de la fonction |
| x_ant | <code>string</code> | antécédent de départ |
| etapes_expressions | <code>array</code> | tableau contenant les opérations et les expressions algébriques des étapes |

<a name="my_svg_font"></a>

## my\_svg\_font(font, interligne, ancre, f_style, f_weight)
Fonction pour particulariser une police svg et ses paramètres

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Type |
| --- | --- |
| font | <code>string</code> | 
| interligne | <code>string</code> | 
| ancre | <code>string</code> | 
| f_style | <code>string</code> | 
| f_weight | <code>string</code> | 

<a name="SVG_machine_maths"></a>

## SVG\_machine\_maths(id_du_div, w, h, nom, etape1, etape2, etape3, x_ligne1, x_ligne2, y_ligne1, y_ligne2)
Fonction pour créer une machine mathématique SVG, une fonction!
gestion du rendu KaTeX temporaire avec insertion manuelle de balises foreignObject pour les textes
ATTENTION BUG SVG DONC LES ANIMATIONS SONT FILMEES A PARTIR DE CELLES GENEREES PAR LA FONCTION SVG_machine_maths() SOUS FIREFOX
DE FACON A AVOIR UN RENDU UNIFORME QUEL QUE SOIT LE NAVIGATEUR ON REND LES ANIMATIONS PAR DES VIDEOS
ON LAISSE LA PIROUETTE DE DETECTION DU USERAGENT EN COMMENTAIRE EN ATTENDANT DE TROUVER UNE SOLUTION DE RENDU LATEX DANS SVG UNIVERSELLE

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Type | Description |
| --- | --- | --- |
| id_du_div | <code>string</code> | id_du_div |
| w | <code>number</code> | width du svg |
| h | <code>number</code> | height du svg |
| nom | <code>string</code> | nom de la fonction |
| etape1 | <code>string</code> | etape 1 du procédé de calcul |
| etape2 | <code>string</code> | etape 2 du procédé de calcul |
| etape3 | <code>string</code> | etape 3 du procédé de calcul |
| x_ligne1 | <code>string</code> | antécédent ligne1 |
| x_ligne2 | <code>string</code> | antécédent ligne2 |
| y_ligne1 | <code>string</code> | image ligne1 |
| y_ligne2 | <code>string</code> | image ligne2 |

<a name="tex_cadre_par_orange"></a>

## tex\_cadre\_par\_orange(texte)
crée un cadre orange autour d'un paragraphe
utilisé notamment dans 3F12 pour entourer les programmes de calcul

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Type | Description |
| --- | --- | --- |
| texte | <code>string</code> | paragraphe entouré par le cadre orange rectangulaire |

<a name="SVG_machine_diag_3F12"></a>

## SVG\_machine\_diag\_3F12(id_du_div, w, h, nom, x_ant, etapes_expressions)
Crée un diagramme pour une fonction arithmétique à deux étapes produit puis somme

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Type | Description |
| --- | --- | --- |
| id_du_div | <code>string</code> | id du div contenant le SVG |
| w | <code>number</code> | largeur du div du svg |
| h | <code>numer</code> | hauteur du div du svg |
| nom | <code>string</code> | nom de la fonction |
| x_ant | <code>string</code> | antécédent de départ |
| etapes_expressions | <code>array</code> | tableau contenant les opérations et les expressions algébriques des étapes |

<a name="machine_maths_video"></a>

## machine\_maths\_video(url_video)
affiche une video centrée dans une div
ATTENTION BUG SVG DONC LES ANIMATIONS SONT FILMEES A PARTIR DE CELLES GENEREES PAR LA FONCTION SVG_machine_maths() SOUS FIREFOX
DE FACON A AVOIR UN RENDU UNIFORME QUEL QUE SOIT LE NAVIGATEUR ON REND LES ANIMATIONS PAR DES VIDEOS
ON LAISSE LA PIROUETTE DE DETECTION DU USERAGENT EN COMMENTAIRE EN ATTENDANT DE TROUVER UNE SOLUTION DE RENDU LATEX DANS SVG UNIVERSELLE

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Type |
| --- | --- |
| url_video | <code>string</code> | 

<a name="detect_safari_chrome_browser"></a>

## detect\_safari\_chrome\_browser()
détecte si le navigateur et safari ou chrome et renvoie un booléen

**Kind**: global function  
**Author**: Sébastien Lozano  
<a name="premierMultipleSuperieur"></a>

## premierMultipleSuperieur(k, n)
Retourne la liste des nombres premiers inférieurs à N N<300 N exclu

**Kind**: global function  
**Author**: Rémi Angot  

| Param | Type | Description |
| --- | --- | --- |
| k | <code>integer</code> | On cherchera un multiple de k |
| n | <code>integer</code> | Ce multiple sera supérieur ou égal à n |

<a name="liste_nb_premiers_strict_jusqua"></a>

## liste\_nb\_premiers\_strict\_jusqua(borneSup)
Retourne la liste des nombres premiers inférieurs à N N<300 N exclu

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Type |
| --- | --- |
| borneSup | <code>number</code> | 

<a name="crible_eratosthene_n"></a>

## crible\_eratosthene\_n(n)
Liste les nombres premiers jusque n avec la méthode du crible d'Eratosthene optimisée

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Type |
| --- | --- |
| n | <code>number</code> | 

<a name="premiers_entre_bornes"></a>

## premiers\_entre\_bornes(min, max)
Liste les premiers compris entre min et max au sens large,
min est inclu
max est inclu.

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Type |
| --- | --- |
| min | <code>number</code> | 
| max | <code>number</code> | 

<a name="texte_ou_pas"></a>

## texte\_ou\_pas(texte)
tire à pile ou face pour écrire ou non un texte

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Type |
| --- | --- |
| texte | <code>string</code> | 

<a name="tab_C_L"></a>

## tab\_C\_L(tab_entetes_colonnes, tab_entetes_lignes, tab_lignes)
Crée un tableau avec un nombre de lignes et de colonnes déterminées par la longueur des tableaux des entetes passés en paramètre
Les contenus sont en mode maths par défaut, il faut donc penser à remplir les tableaux en utilisant éventuellement la commande \\text{}

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Type | Description |
| --- | --- | --- |
| tab_entetes_colonnes | <code>array</code> | contient les entetes des colonnes |
| tab_entetes_lignes | <code>array</code> | contient les entetes des lignes |
| tab_lignes | <code>array</code> | contient les elements de chaque ligne |

<a name="warn_message"></a>

## warn\_message(texte, couleur, titre)
Renvoie un encart sur fond d'alert semantic ui en HTML ou dans un cadre bclogo en LaTeX avec le texte

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Type |
| --- | --- |
| texte | <code>string</code> | 
| couleur | <code>string</code> | 
| titre | <code>string</code> | 

<a name="info_message"></a>

## info\_message() ⇒
**Kind**: global function  
**Returns**: un encart sur fond d'alert semantic ui en HTML ou dans un cadre bclogo en LaTeX avec le texte + icone info  
**Author**: Sébastien Lozano  

| Param | Type |
| --- | --- |
|  | <code>object</code> | 

<a name="lampe_message"></a>

## lampe\_message() ⇒
**Kind**: global function  
**Returns**: un encart sur fond d'alert semantic ui en HTML ou dans un cadre bclogo en LaTeX avec le texte + icone lampe  
**Author**: Sébastien Lozano  

| Param | Type |
| --- | --- |
|  | <code>object</code> | 

<a name="SVG_engrenages"></a>

## SVG\_engrenages(id_du_div, w, h)
Renvoie deux engrenages en HTML pour le moment

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Type | Description |
| --- | --- | --- |
| id_du_div | <code>string</code> | id unique pour éviter les doublons, généré dans l'exo; à revoir? |
| w | <code>number</code> | largeur du conteneur |
| h | <code>number</code> | hauteur du conteneur |

<a name="decomp_fact_prem_array"></a>

## decomp\_fact\_prem\_array(n)
renvoie un tableau avec la decomposition en facteurs premiers sous forme développée

**Kind**: global function  
**Author**: Sébastien Lozano  

| Param | Type |
| --- | --- |
| n | <code>number</code> | 

<a name="intro_LaTeX"></a>

## intro\_LaTeX(Le)
Renvoie un texte avec le préambule d'un fichier LaTeX

**Kind**: global function  
**Author**: Rémi Angot  

| Param | Type | Description |
| --- | --- | --- |
| Le | <code>string</code> | titre de l'entête |

<a name="intro_LaTeX_coop"></a>

## intro\_LaTeX\_coop()
Renvoie un texte avec le préambule d'un fichier LaTeX avec le style CoopMaths

**Kind**: global function  
**Author**: Rémi Angot  
