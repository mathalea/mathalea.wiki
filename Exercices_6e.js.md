## Functions

<dl>
<dt><a href="#Exercice">Exercice()</a></dt>
<dd><p>Classe parente de tous les exercices</p>
</dd>
<dt><a href="#feuille_d_axes_gradues">feuille_d_axes_gradues()</a></dt>
<dd><p>Pour imprimer des repères vierges pour les élèves.</p>
</dd>
<dt><a href="#Lire_abscisse_entiere">Lire_abscisse_entiere()</a></dt>
<dd><p>Lire l&#39;abscisse entière d&#39;un point</p>
</dd>
<dt><a href="#Placer_un_point_abscisse_entiere">Placer_un_point_abscisse_entiere()</a></dt>
<dd><p>Placer un point d&#39;abscisse entière</p>
</dd>
<dt><a href="#Questions_de_cours">Questions_de_cours()</a></dt>
<dd><p>Questions statiques issues d&#39;un fichier Markdown</p>
<p>Les thèmes sont des titres de niveaux 2</p>
<p>suivies d&#39;une liste qui alterne question et réponse</p>
</dd>
<dt><a href="#Lire_abscisse_decimale">Lire_abscisse_decimale()</a></dt>
<dd><p>Lire l&#39;abscisse décimale d&#39;un point</p>
</dd>
<dt><a href="#Lire_abscisse_fractionnaire">Lire_abscisse_fractionnaire()</a></dt>
<dd><p>Lire l&#39;abscisse fractionnaire d&#39;un point</p>
</dd>
<dt><a href="#Placer_points_sur_axe">Placer_points_sur_axe()</a></dt>
<dd><p>Placer un point d&#39;abscisse décimale</p>
</dd>
<dt><a href="#Conversions_de_durees">Conversions_de_durees()</a></dt>
<dd><p>Conversions de durées.</p>
<ul>
<li>1 : H vers min ou H ou min ou Hmin vers s</li>
<li>2 : h vers j-h</li>
<li>3 : s vers HMS</li>
<li>4 : h vers semaines j h</li>
<li>5 : toutes les conversions</li>
</ul>
</dd>
<dt><a href="#Heures_decimales">Heures_decimales()</a></dt>
<dd><p>Convertir une heure décimale dans le format HMS</p>
<p>La partie décimale est 25, 75 ou un seul chiffre</p>
</dd>
<dt><a href="#Somme_de_durees">Somme_de_durees()</a></dt>
<dd><p>Additions de durées de différents :</p>
<ul>
<li>MS+MS=1hMS sans retenue sur les s</li>
<li>MS+MS=1hMS avec retenue</li>
<li>HM+HM avec retenue</li>
<li>HMS+HMS avec retenue sur les min</li>
<li>HMS+HMS avec retenues min et s</li>
</ul>
</dd>
<dt><a href="#Calculs_de_durees_ou_d_horaires">Calculs_de_durees_ou_d_horaires()</a></dt>
<dd><p>Problèmes où il faut calculer la durée d&#39;un évèbement ou un horaire.
Paramétrage possible :</p>
<ul>
<li>1 : calculs de durées</li>
<li>2 : calculer l&#39;heure de début</li>
<li>3 : calculer l&#39;heure de fin</li>
<li>4 : mélange des 3 types précédents</li>
</ul>
</dd>
<dt><a href="#Tables_additions_soustractions">Tables_additions_soustractions()</a></dt>
<dd><p>Additions et/ou soustractions classique et/ou à trou.</p>
<p>Par défaut c&#39;est un mélange d&#39;additions, soustractions avec et sans trou avec des nombres jusqu&#39;à 20.</p>
</dd>
<dt><a href="#Tables_de_multiplications">Tables_de_multiplications()</a></dt>
<dd><p>Tables de multiplications classiques, à trou ou un mélange des deux.</p>
<p>Par défaut ce sont les tables de 2 à 9 mais on peut choisir les tables que l&#39;on veut</p>
</dd>
<dt><a href="#Tables_de_divisions">Tables_de_divisions()</a></dt>
<dd><p>Tables de divisions classiques, à trou ou un mélange des deux.</p>
<p>Par défaut ce sont les tables de 2 à 9 mais on peut choisir les tables que l&#39;on veut</p>
</dd>
<dt><a href="#Tables_de_multiplications_et_divisions">Tables_de_multiplications_et_divisions()</a></dt>
<dd><p>Tables de multiplications et de divisions classiques, à trou ou un mélange des deux.</p>
<p>Par défaut ce sont les tables de 2 à 9 mais on peut choisir les tables que l&#39;on veut</p>
</dd>
<dt><a href="#Quatre_operations">Quatre_operations()</a></dt>
<dd><p>Mélange équitable d&#39;additions, de soustractions, de multiplications et de divisions</p>
<ul>
<li>Niveau 1 Addition 2 chiffres + 1 chiffre, soustraction 2 chiffres - 1 chiffre, tables de 2 à 5</li>
<li>Niveau 2 Addition 2 chiffres + 2 chiffres ne dépassant pas 100, soustraction dont le résultat est entre 11 et 19, tables de 6 à 9</li>
<li>Niveau 3 Addition 2 chiffre + 2 chiffres dépassant 100, soustraction dont le résultat est entre 21 et 39, table de 7, 8, 11 ou 12,</li>
</ul>
</dd>
<dt><a href="#Ajouter9">Ajouter9()</a></dt>
<dd><p>Un nombre à 2 chiffres (non multiple de 10) + 9</p>
</dd>
<dt><a href="#Soustraire9">Soustraire9()</a></dt>
<dd><p>Un nombre à 2 chiffres ne terminant pas par 9 - 9</p>
</dd>
<dt><a href="#Ajouter11">Ajouter11()</a></dt>
<dd><p>Un nombre à 2 chiffres non multiple de 10 + 11</p>
</dd>
<dt><a href="#Soustraire11">Soustraire11()</a></dt>
<dd><p>Un nombre à 2 chiffres -11</p>
</dd>
<dt><a href="#Somme_de_deux_nombres_maries">Somme_de_deux_nombres_maries()</a></dt>
<dd><p>Somme de deux nombres dont les chiffres des unités sont des compléments à 10</p>
</dd>
<dt><a href="#Somme_de_deux_nombres_maries_et_un_entier">Somme_de_deux_nombres_maries_et_un_entier()</a></dt>
<dd><p>Somme de 3 nombres dont 2 ont des chiffres des unités compléments à 10</p>
</dd>
<dt><a href="#Le_compte_est_bonV3">Le_compte_est_bonV3()</a></dt>
<dd><p>Générateur de tirages pour un compte est bon avec en correction la solution mathador (4 opérations différentes).</p>
</dd>
<dt><a href="#Le_compte_est_bonV4">Le_compte_est_bonV4()</a></dt>
<dd></dd>
<dt><a href="#Trouver_solution_mathador">Trouver_solution_mathador(min, max)</a> ⇒ <code>array</code></dt>
<dd></dd>
<dt><a href="#Exercice_numeration_entier">Exercice_numeration_entier()</a></dt>
<dd><p>Le nombre de dizaines, centaines et milliers étant donné, il faut écrire le nombre.</p>
<p>2 fois sur 5 il y a chevauchement entre les classes</p>
</dd>
<dt><a href="#Decomposition_nombre_decimal">Decomposition_nombre_decimal()</a></dt>
<dd><p>Des questions sur le nombre ou le chiffre de centaines, de dizaines, de dixièmes, de centièmes...</p>
</dd>
<dt><a href="#Complement_a_100">Complement_a_100()</a></dt>
<dd><p>100-...=</p>
</dd>
<dt><a href="#Complement_a_une_dizaine">Complement_a_une_dizaine()</a></dt>
<dd><p>Une soustraction dont le premier terme est un multiple de 10</p>
</dd>
<dt><a href="#Diviser_par_10_100_1000">Diviser_par_10_100_1000()</a></dt>
<dd><p>Division d&#39;un entier par 10, 100, 1000</p>
</dd>
<dt><a href="#Diviser_decimal_par_10_100_1000">Diviser_decimal_par_10_100_1000()</a></dt>
<dd><p>Un entier à un 1 ou 2 chiffres, un nombre décimal avec une partie décimale à un ou 2 chiffres à diviser par 10, 100 ou 1000</p>
</dd>
<dt><a href="#Moitie">Moitie()</a></dt>
<dd><p>Calculer la moitié d&#39;un nombre pair, d&#39;un impair inférieur à 20, d&#39;un multiple de 200, d&#39;un nombre de la forme a00 avec a impair, d&#39;un nombre de la forme
 a,b avec a et b pairs ou 1xx avec xx un nombre pair</p>
</dd>
<dt><a href="#Tiers">Tiers()</a></dt>
<dd><p>Calculer le tiers d&#39;un multiple de 3, d&#39;un multiple de 300, d&#39;un multiple de 30 ou d&#39;un nombre a,b avec a et b multiples de 3</p>
</dd>
<dt><a href="#Quart">Quart()</a></dt>
<dd><p>Calculer le quart d&#39;un multiple de 4, d&#39;un impair, d&#39;un multiple de 400, d&#39;un multiple de 40, d&#39;un nombre a,b avec a et b multiples de 4</p>
</dd>
<dt><a href="#Double_moitie_tiers_triple">Double_moitie_tiers_triple()</a></dt>
<dd><p>Calculer le double ou le triple d&#39;un nombre, calculer la moitié d&#39;un nombre pair ou le tiers d&#39;un multiple de 3</p>
</dd>
<dt><a href="#Exercice_tables_de_multiplications_et_multiples_de_10">Exercice_tables_de_multiplications_et_multiples_de_10()</a></dt>
<dd><p>Les 2 facteurs peuvent terminer par aucun, 1, 2 ou 3 zéros</p>
</dd>
<dt><a href="#Exercice_tables_de_multiplications_et_decimaux">Exercice_tables_de_multiplications_et_decimaux()</a></dt>
<dd><p>Multiplier deux nombres décimaux</p>
</dd>
<dt><a href="#Exercice_tables_d_additions">Exercice_tables_d_additions()</a></dt>
<dd><p>Additionner deux entiers</p>
</dd>
<dt><a href="#Exercice_fractions_simplifier">Exercice_fractions_simplifier()</a></dt>
<dd><p>Simplifier une fraction, le facteur commun est inférieur à une valeur donnée en paramètre qui est 11 par défaut</p>
</dd>
<dt><a href="#Egalites_entre_fractions">Egalites_entre_fractions()</a></dt>
<dd><p>Écrire une fraction avec un nouveau dénominateur qui est un multiple de son dénominateur (ce multiple est inférieur à une valeur maximale de 11 par défaut)</p>
</dd>
<dt><a href="#Criteres_de_divisibilite">Criteres_de_divisibilite()</a></dt>
<dd><p>Un nombre est-il divisible par :</p>
<ul>
<li>2, 5, 10 ?</li>
<li>3, 9 ?</li>
<li>2, 3, 5, 9, 10 ?</li>
<li>2, 3, 5, 9, 10  et un autre nombre qui peut être 7, 13, 17, ou 19 ?</li>
</ul>
</dd>
<dt><a href="#Tableau_criteres_de_divisibilite">Tableau_criteres_de_divisibilite()</a></dt>
<dd><p>Un nombre est-il divisible par 2, 3, 5, 9 ?</p>
</dd>
<dt><a href="#Proportionnalite_pas_proportionnalite">Proportionnalite_pas_proportionnalite()</a></dt>
<dd><p>Exercice sur la notion de proportionnalité (ou pas)</p>
</dd>
<dt><a href="#Proportionnalite_par_linearite">Proportionnalite_par_linearite()</a></dt>
<dd><p>On donne une relation de proportionnalité du type n objets coûtent x€ et on demande le prix de y objets
et le nombre d&#39;objets qu&#39;on peut acheter avec z€.</p>
</dd>
<dt><a href="#Exercice_fractions_differentes_ecritures">Exercice_fractions_differentes_ecritures()</a></dt>
<dd><p>Décomposer une fraction (partie entière + fraction inférieure à 1) puis donner l&#39;écriture décimale.</p>
</dd>
<dt><a href="#Exercice_fractions_decomposer">Exercice_fractions_decomposer()</a></dt>
<dd></dd>
<dt><a href="#Exercice_conversions_de_longueurs">Exercice_conversions_de_longueurs()</a></dt>
<dd><p>Conversions de longueur en utilisant le préfixe pour déterminer la multiplication ou division à faire.</p>
<ul>
<li>1 : De dam, hm, km vers m</li>
<li>2 : De dm, cm, mm vers m</li>
<li>3 : Conversions en mètres</li>
<li>4 : Toutes les conversions de longueurs</li>
<li>Paramètre supplémentaire : utiliser des nombres décimaux (par défaut tous les nombres sont entiers)</li>
</ul>
</dd>
<dt><a href="#Exercice_conversions">Exercice_conversions()</a></dt>
<dd><p>Conversions  mètres, litres, grammes, octets (et euros pour la version LaTeX) en utilisant le préfixe pour déterminer la multiplication ou division à faire.</p>
<ul>
<li>1 : De da, h, k vers l&#39;unité de référence</li>
<li>2 : De d, c, m vers l&#39;unité de référence</li>
<li>3 : Multiplications ou divisions vers l&#39;unité de référence</li>
<li>4 : Conversions d&#39;octets</li>
<li>5 : Un mélange de toutes les conversions</li>
<li>Paramètre supplémentaire : utiliser des nombres décimaux (par défaut tous les nombres sont entiers)</li>
</ul>
</dd>
<dt><a href="#Exercice_conversions_aires">Exercice_conversions_aires()</a></dt>
<dd><p>Conversions d&#39;aires en utilisant le préfixe pour déterminer la multiplication ou division à faire.</p>
<p>Dans la correction, on montre que l&#39;on multiplie ou divisie à 2 reprises par le coefficient donné par le préfixe</p>
<ul>
<li>1 : De dam², hm², km² vers m²</li>
<li>2 : De dm², cm², mm² vers m²</li>
<li>3 : Conversions en mètres-carrés</li>
<li>4 : Conversions avec des multiplications ou des divisions</li>
<li>5 : Conversions avec des ares, des centiares et des hectares</li>
<li>6 : Un mélange de toutes les conversions</li>
<li>Paramètre supplémentaire : utiliser des nombres décimaux (par défaut tous les nombres sont entiers)</li>
</ul>
</dd>
<dt><a href="#Exercice_conversions_volumes">Exercice_conversions_volumes()</a></dt>
<dd><p>Conversions de volumes.</p>
<p>Dans la correction, on ne voit qu&#39;une multiplication ou qu&#39;un division pour obtenir le résultat</p>
<ul>
<li>1 : Conversions en mètres-cubes avec des multiplications</li>
<li>2 : Conversions en mètres-cubes avec des divisions</li>
<li>3 : Conversions en mètres-cubes avec des multiplications ou divisions</li>
<li>4 : Conversions avec des multiplications ou divisions</li>
<li>Paramètre supplémentaire : utiliser des nombres décimaux (par défaut tous les nombres sont entiers)</li>
</ul>
</dd>
<dt><a href="#Unites_de_volumes_et_de_capacite">Unites_de_volumes_et_de_capacite()</a></dt>
<dd><p>Conversions d&#39;unités de volumes vers les unités de capacité ou inversement.</p>
<p>Dans la correction, on passe systématiquement par l&#39;équivalence dm3 = L</p>
<ul>
<li>1 : De dam3, m3, dm3, cm3 ou mm3 vers L ou inversement</li>
<li>2 :</li>
<li>3 :</li>
<li>4 :</li>
<li>5 :</li>
<li>6 : Un mélange de toutes les conversions</li>
<li>Paramètre supplémentaire : utiliser des nombres décimaux (par défaut tous les nombres sont entiers)</li>
</ul>
</dd>
<dt><a href="#Exercice_perimetres_et_aires">Exercice_perimetres_et_aires()</a></dt>
<dd><p>Déterminer le périmètre et l&#39;aire d&#39;un carré, d&#39;un rectangle, d&#39;un triangle rectangle, d&#39;un cercle</p>
<ul>
<li>1 : Carré, rectangle et triangle rectangle</li>
<li>2: Uniquement des cercles</li>
<li>3 : Les 4 sont demandés</li>
</ul>
</dd>
<dt><a href="#Exercice_ecriture_decimale_a_partir_de_fraction_decimale">Exercice_ecriture_decimale_a_partir_de_fraction_decimale()</a></dt>
<dd><p>On donne une fraction qui a pour dénominateur 10, 100 ou 1 000, il faut donner l&#39;écriture décimale.</p>
<p>Le numérateur est de la forme X, XX, X0X, X00X ou XXX</p>
</dd>
<dt><a href="#Exercice_multiplier_ou_diviser_un_nombre_entier_par_10_100_1000">Exercice_multiplier_ou_diviser_un_nombre_entier_par_10_100_1000()</a></dt>
<dd><p>Multiplier ou diviser un nombre entier par 10, 100 ou 1 000</p>
<p>Le nombre entier est de la forme X, XX, X0X, X00X ou XXX</p>
</dd>
<dt><a href="#Comparer_decimaux">Comparer_decimaux()</a></dt>
<dd><p>Comparer deux nombres décimaux</p>
<p>Les types de comparaisons sont :</p>
<ul>
<li>ab ? ba</li>
<li>aa,bb ? aa,cc</li>
<li>a,b  a,cc avec b&gt;c</li>
<li>0,ab 0,ba</li>
<li>0,a0b 0,b0a</li>
<li>a,b a,b0</li>
<li>0,0ab 0,0a0b</li>
<li>a,bb  a,ccc avec b&gt;c</li>
<li>a+1,bb  a,cccc avec cccc&gt;bb</li>
</ul>
<p>aa, bb, cc correspondent à des nombres à 2 chiffres (ces 2 chiffres pouvant être distincts)</p>
</dd>
<dt><a href="#Pourcentage_d_un_nombre">Pourcentage_d_un_nombre()</a></dt>
<dd><p>Calculer 10, 20, 30, 40 ou 50% d&#39;un nombre</p>
</dd>
<dt><a href="#Fraction_d_un_nombre">Fraction_d_un_nombre()</a></dt>
<dd><p>Calculer la fracton d&#39;un nombre divisible par le dénominateur ... ou pas.</p>
<p>Par défaut la division du nombre par le dénominateur est inférieure à 11</p>
</dd>
<dt><a href="#Probleme_course">Probleme_course()</a></dt>
<dd><p>On achète 2 aliments dont on connait la masse (un en grammes et l&#39;autre en kilogrammes) et le prix au kilogramme. Il faut calculer le prix total.</p>
</dd>
<dt><a href="#Aire_de_triangles">Aire_de_triangles()</a></dt>
<dd><p>Calculer l&#39;aire de 3 triangles dont une hauteur est tracée.</p>
<p>Une figure dynamique est disponible sur laquelle on peut déplacer le pied de la hauteur.</p>
<p>Il n&#39;existe pas de version LaTeX de cet exercice.</p>
</dd>
<dt><a href="#Perimetre_aire_disques">Perimetre_aire_disques()</a></dt>
<dd><p>4 cercles sont tracés, 2 dont on connait le rayon et 2 dont on connait le diamètre.</p>
<ul>
<li>1 : Calculer le périmètre de cercles</li>
<li>2 : Calculer l&#39;aire de disques</li>
<li>3 : Calculer le périmètre et l&#39;aire de disques</li>
</ul>
<p>Pas de version LaTeX</p>
</dd>
<dt><a href="#Perimetre_aire_et_portions_de_disques">Perimetre_aire_et_portions_de_disques()</a></dt>
<dd><p>3 figures sont données, 1 quart de disque, un demi-disque et un 3-quarts de disque</p>
<ul>
<li>1 : Calculer les périmètres</li>
<li>2 : Calculer les aires</li>
<li>3 : Calculer les périmètres et aires
Pas de version LaTeX</li>
</ul>
</dd>
<dt><a href="#Perimetre_ou_aire_de_carres_rectangles_triangles">Perimetre_ou_aire_de_carres_rectangles_triangles()</a></dt>
<dd><p>Un carré, un rectangle et un triangle rectangle sont tracés.</p>
<p>Il faut calculer les aires et périmètres.</p>
<p>Pas de version LaTeX</p>
</dd>
<dt><a href="#Perimetre_ou_aire_de_figures_composees">Perimetre_ou_aire_de_figures_composees()</a></dt>
<dd><p>Deux figures composés de rectangles et de triangles sont tracés.</p>
<p>Il faut calculer le périmètre et l&#39;aire par addition ou soustraction d&#39;aires</p>
<p>Pas de version LaTeX</p>
<p>Un seul type de figure pour l&#39;instant.</p>
</dd>
<dt><a href="#Connaitre_formules_de_perimetre_et_aires">Connaitre_formules_de_perimetre_et_aires()</a></dt>
<dd><p>Citer des formules de périmètre, des formules d&#39;aire ou la définition de π</p>
</dd>
<dt><a href="#Exercice_differentes_ecritures_nombres_decimaux">Exercice_differentes_ecritures_nombres_decimaux()</a></dt>
<dd><p>Compléter des égalités sur les nombres décimaux</p>
<ul>
<li>n/100 = .../10 + .../100</li>
<li>n/100 = .../100 + .../10</li>
<li>.../100 = u+ d/10 + c/100</li>
<li>u = .../10</li>
<li>u = .../100</li>
<li>n/10 = ... + .../10 + .../100</li>
</ul>
</dd>
<dt><a href="#Additions_soustractions_multiplications_posees">Additions_soustractions_multiplications_posees()</a></dt>
<dd><p>Additions, soustractions et multiplications posées de nombres entiers</p>
<ul>
<li>abcd +efg</li>
<li>abc0-efg</li>
<li>1abc-def</li>
<li>abc*d0e tables de 2 à 5</li>
<li>abc*de tables de 5 à 9</li>
</ul>
</dd>
<dt><a href="#Additionner_soustraires_decimaux">Additionner_soustraires_decimaux()</a></dt>
<dd><p>Additions et soustractions de nombres décimaux</p>
<ul>
<li>xxx-xx,x</li>
<li>xxx-xx,xx</li>
<li>xxx,x-xxx</li>
<li>x0x-xx9,x</li>
<li>xxx+xx,x</li>
<li>xxx+xx,xx</li>
<li>xxx,x+xxx</li>
<li>x0x+xx9,x</li>
</ul>
</dd>
<dt><a href="#Divisions_euclidiennes">Divisions_euclidiennes()</a></dt>
<dd><p>Poser et effectuer les divisions euclidiennes suivantes puis donner l&#39;égalité fondamentale correspondante.</p>
<p>Niveau de difficulté 1 :</p>
<ul>
<li>division par 2, 3 , 4 ou 5</li>
<li>division par 6 à 9</li>
<li>un 0 dans le quotient</li>
</ul>
<p>Niveau de difficulté 2 :</p>
<ul>
<li>division par 11, 12, 15, 25</li>
<li>division par 13,14,21,22,23 ou 24 et un 0 dans le quotient</li>
<li>division par un multiple de 10 et un 0 dans le quotient</li>
</ul>
</dd>
<dt><a href="#Division_decimale">Division_decimale()</a></dt>
<dd><p>Effectuer les divisions décimales suivantes et donner la valeur exacte de leur quotient.</p>
<p>Niveau de difficulté 1 :</p>
<ul>
<li>entier divisé par 4 quotient : xx,25 ou xx,75</li>
<li>entier divisé par 8 quotient : x,125 ou x,375 ou x,625 ou x,875</li>
<li>entier divisé par 6 quotient : xxx,5</li>
<li>quotient xx,xx division par 2, 3 , 4 ou 5</li>
<li>quotient x,xxx division par 6 à 9</li>
<li>un 0 dans le quotient</li>
</ul>
<p>Niveau de difficulté 2 : division par 3, 7 ou 9</p>
</dd>
<dt><a href="#Multiplier_decimaux">Multiplier_decimaux()</a></dt>
<dd><p>Multiplication de deux nombres décimaux</p>
<ul>
<li>xxx * xx,x chiffres inférieurs à 5</li>
<li>xx,x * x,x</li>
<li>x,xx * x0x</li>
<li>0,xx * x,x</li>
</ul>
</dd>
<dt><a href="#Multiplier_decimaux_par_10_100_1000">Multiplier_decimaux_par_10_100_1000()</a></dt>
<dd><p>Multiplication d&#39;un nombre décimal dans différentes écritures par 10, 100, 1000</p>
<ul>
<li>Type 1 : écriture décimale</li>
<li>Type 2 : écriture fractionnaire</li>
<li>Type 3 : écritures fractionnaires et décimales</li>
</ul>
<ul>
<li>Sup2 : avec ou sans calculs à trous</li>
</ul>
</dd>
<dt><a href="#Priorites">Priorites()</a></dt>
<dd><p>Plusieurs type de calcul avec des entiers.</p>
<p>Sans parenthèses :</p>
<ul>
<li>a+b*c</li>
<li>a+b÷c</li>
<li>a÷b*c</li>
<li>a-b*c</li>
<li>a*b÷c</li>
<li>a*b+c</li>
<li>a-b+c</li>
<li>a+b+c*d</li>
<li>a<em>b+c</em>d</li>
<li>a<em>b</em>c-d</li>
<li>a*b-c÷d</li>
<li>a*b+c÷d</li>
</ul>
<p>Avec parenthèses :</p>
<ul>
<li>a*(b-c)</li>
<li>(a-b)*c</li>
<li>(a-b)÷c</li>
<li>a÷(b+c)</li>
<li>(a-b)÷c</li>
<li>a<em>(b-c)</em>d</li>
<li>a<em>b</em>(c-d)</li>
<li>a<em>(b-c</em>d)</li>
<li>(a+b*c)÷d</li>
<li>a<em>(b-c</em>d)</li>
<li>a*b÷(c+d)</li>
<li>a*(b÷c+d)</li>
</ul>
</dd>
<dt><a href="#Code_LaTeX_personnalise">Code_LaTeX_personnalise()</a></dt>
<dd></dd>
<dt><a href="#HTML_personnalise">HTML_personnalise()</a></dt>
<dd></dd>
<dt><a href="#Pavages_et_reflexion">Pavages_et_reflexion()</a></dt>
<dd><p>Pavages et symétrie axiale.</p>
</dd>
<dt><a href="#Calcul_de_volumes">Calcul_de_volumes()</a></dt>
<dd><p>Calcul de volumes (cube et pavé droit).</p>
</dd>
<dt><a href="#Transformations">Transformations()</a></dt>
<dd><p>Transformations : trouvers un point numéroté par une des transformations du plan.</p>
</dd>
<dt><a href="#Pavages_et_demi_tour">Pavages_et_demi_tour()</a></dt>
<dd><p>Exercice en html seulement. Symétrie centrale dans un pavage.</p>
</dd>
<dt><a href="#Pavages_et_symetries">Pavages_et_symetries()</a></dt>
<dd><p>Exercice en html seulement. Symétrie axiale dans un pavage.</p>
</dd>
<dt><a href="#Pavages_et_translation">Pavages_et_translation()</a></dt>
<dd><p>Exercice en html seulement. Translations dans un pavage.</p>
</dd>
<dt><a href="#Pavages_et_rotation">Pavages_et_rotation()</a></dt>
<dd><p>Exercice en html seulement. Rotationss dans un pavage.</p>
</dd>
<dt><a href="#Reperage_point_du_quart_de_plan">Reperage_point_du_quart_de_plan()</a></dt>
<dd><p>Lire les coordonnées d&#39;un point du quart de plan positif avec une précision allant de l&#39;unité à 0,25.</p>
</dd>
<dt><a href="#Vocabulaire_des_triangles">Vocabulaire_des_triangles()</a></dt>
<dd><p>Vocabulaire des triangles
6G20-2 ; 5G20-1</p>
</dd>
<dt><a href="#Notation_segment_droite_demi_droite">Notation_segment_droite_demi_droite()</a></dt>
<dd><p>Utiliser les notations des segments, droites et demi-droites</p>
</dd>
<dt><a href="#Description_segment_droite_demi_droite">Description_segment_droite_demi_droite()</a></dt>
<dd><p>Utiliser les notations des segments, droites et demi-droites</p>
</dd>
<dt><a href="#Vocabulaire_des_triangles_6e">Vocabulaire_des_triangles_6e()</a></dt>
<dd><p>Vocabulaire des triangles
6G20-2</p>
</dd>
<dt><a href="#Vocabulaire_des_triangles_5e">Vocabulaire_des_triangles_5e()</a></dt>
<dd><p>Vocabulaire des triangles
5G20-1</p>
</dd>
<dt><a href="#Proportionnalite_par_linearite_bis">Proportionnalite_par_linearite_bis()</a></dt>
<dd><p>Produire une forme littérale en introduisant une lettre pour désigner une valeur inconnue</p>
<ul>
<li>6P11-1</li>
</ul>
</dd>
<dt><a href="#Tracer_triangle_2_angles">Tracer_triangle_2_angles()</a></dt>
<dd><p>Un nombre à 2 chiffres (non multiple de 10) + 9</p>
</dd>
<dt><a href="#LaTeX_static">LaTeX_static()</a></dt>
<dd></dd>
</dl>

<a name="Exercice"></a>

## Exercice()
Classe parente de tous les exercices

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="feuille_d_axes_gradues"></a>

## feuille\_d\_axes\_gradues()
Pour imprimer des repères vierges pour les élèves.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Lire_abscisse_entiere"></a>

## Lire\_abscisse\_entiere()
Lire l'abscisse entière d'un point

**Kind**: global function  
**Auteur**: Jean-Claude Lhote et Rémi Angot  
<a name="Placer_un_point_abscisse_entiere"></a>

## Placer\_un\_point\_abscisse\_entiere()
Placer un point d'abscisse entière

**Kind**: global function  
**Auteur**: Jean-Claude Lhote et Rémi Angot  
<a name="Questions_de_cours"></a>

## Questions\_de\_cours()
Questions statiques issues d'un fichier Markdown

Les thèmes sont des titres de niveaux 2

suivies d'une liste qui alterne question et réponse

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Lire_abscisse_decimale"></a>

## Lire\_abscisse\_decimale()
Lire l'abscisse décimale d'un point

**Kind**: global function  
**Auteur**: Jean-Claude Lhote et Rémi Angot  
<a name="Lire_abscisse_fractionnaire"></a>

## Lire\_abscisse\_fractionnaire()
Lire l'abscisse fractionnaire d'un point

**Kind**: global function  
**Auteur**: Jean-Claude Lhote et Rémi Angot  
<a name="Placer_points_sur_axe"></a>

## Placer\_points\_sur\_axe()
Placer un point d'abscisse décimale

**Kind**: global function  
**Auteur**: Jean-Claude Lhote et Rémi Angot  
<a name="Conversions_de_durees"></a>

## Conversions\_de\_durees()
Conversions de durées.
* 1 : H vers min ou H ou min ou Hmin vers s
* 2 : h vers j-h
* 3 : s vers HMS
* 4 : h vers semaines j h
* 5 : toutes les conversions

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Heures_decimales"></a>

## Heures\_decimales()
Convertir une heure décimale dans le format HMS

La partie décimale est 25, 75 ou un seul chiffre

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Somme_de_durees"></a>

## Somme\_de\_durees()
Additions de durées de différents :
* MS+MS=1hMS sans retenue sur les s
* MS+MS=1hMS avec retenue
* HM+HM avec retenue
* HMS+HMS avec retenue sur les min
* HMS+HMS avec retenues min et s

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Calculs_de_durees_ou_d_horaires"></a>

## Calculs\_de\_durees\_ou\_d\_horaires()
Problèmes où il faut calculer la durée d'un évèbement ou un horaire.
Paramétrage possible :
* 1 : calculs de durées
* 2 : calculer l'heure de début
* 3 : calculer l'heure de fin
* 4 : mélange des 3 types précédents

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Tables_additions_soustractions"></a>

## Tables\_additions\_soustractions()
Additions et/ou soustractions classique et/ou à trou.

Par défaut c'est un mélange d'additions, soustractions avec et sans trou avec des nombres jusqu'à 20.

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Tables_de_multiplications"></a>

## Tables\_de\_multiplications()
Tables de multiplications classiques, à trou ou un mélange des deux.

Par défaut ce sont les tables de 2 à 9 mais on peut choisir les tables que l'on veut

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Tables_de_divisions"></a>

## Tables\_de\_divisions()
Tables de divisions classiques, à trou ou un mélange des deux.

Par défaut ce sont les tables de 2 à 9 mais on peut choisir les tables que l'on veut

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Tables_de_multiplications_et_divisions"></a>

## Tables\_de\_multiplications\_et\_divisions()
Tables de multiplications et de divisions classiques, à trou ou un mélange des deux.

Par défaut ce sont les tables de 2 à 9 mais on peut choisir les tables que l'on veut

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Quatre_operations"></a>

## Quatre\_operations()
Mélange équitable d'additions, de soustractions, de multiplications et de divisions

* Niveau 1 Addition 2 chiffres + 1 chiffre, soustraction 2 chiffres - 1 chiffre, tables de 2 à 5
* Niveau 2 Addition 2 chiffres + 2 chiffres ne dépassant pas 100, soustraction dont le résultat est entre 11 et 19, tables de 6 à 9
* Niveau 3 Addition 2 chiffre + 2 chiffres dépassant 100, soustraction dont le résultat est entre 21 et 39, table de 7, 8, 11 ou 12,

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Ajouter9"></a>

## Ajouter9()
Un nombre à 2 chiffres (non multiple de 10) + 9

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Soustraire9"></a>

## Soustraire9()
Un nombre à 2 chiffres ne terminant pas par 9 - 9

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Ajouter11"></a>

## Ajouter11()
Un nombre à 2 chiffres non multiple de 10 + 11

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Soustraire11"></a>

## Soustraire11()
Un nombre à 2 chiffres -11

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Somme_de_deux_nombres_maries"></a>

## Somme\_de\_deux\_nombres\_maries()
Somme de deux nombres dont les chiffres des unités sont des compléments à 10

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Somme_de_deux_nombres_maries_et_un_entier"></a>

## Somme\_de\_deux\_nombres\_maries\_et\_un\_entier()
Somme de 3 nombres dont 2 ont des chiffres des unités compléments à 10

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Le_compte_est_bonV3"></a>

## Le\_compte\_est\_bonV3()
Générateur de tirages pour un compte est bon avec en correction la solution mathador (4 opérations différentes).

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Le_compte_est_bonV4"></a>

## Le\_compte\_est\_bonV4()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote

Dans cette version, il est possible de choisir 1,2,3,4 ou 5 nombres du tirage et de contraindre la cible entre deux valeurs  
<a name="Trouver_solution_mathador"></a>

## Trouver\_solution\_mathador(min, max) ⇒ <code>array</code>
**Kind**: global function  
**Returns**: <code>array</code> - [tirage=[a,b,c,d,e],solution (compris entre min et max),operations_successives=[string1,string2,string3,string4,string5],expression]
les string1 à 5 ainsi que l'expresion sont ) mettre en mode maths.  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Description |
| --- | --- | --- |
| min | <code>number</code> | Valeur minimum pour la solution |
| max | <code>number</code> | Valeur maximum pour la solution Cette fonction produit aléatoirement un tirage de 5 nombres, une solution, un tableau contenant les calculs successifs, une chaine contenant l'expression mathador correspondante |

<a name="Exercice_numeration_entier"></a>

## Exercice\_numeration\_entier()
Le nombre de dizaines, centaines et milliers étant donné, il faut écrire le nombre.

2 fois sur 5 il y a chevauchement entre les classes

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Decomposition_nombre_decimal"></a>

## Decomposition\_nombre\_decimal()
Des questions sur le nombre ou le chiffre de centaines, de dizaines, de dixièmes, de centièmes...

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Complement_a_100"></a>

## Complement\_a\_100()
100-...=

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Complement_a_une_dizaine"></a>

## Complement\_a\_une\_dizaine()
Une soustraction dont le premier terme est un multiple de 10

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Diviser_par_10_100_1000"></a>

## Diviser\_par\_10\_100\_1000()
Division d'un entier par 10, 100, 1000

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Diviser_decimal_par_10_100_1000"></a>

## Diviser\_decimal\_par\_10\_100\_1000()
Un entier à un 1 ou 2 chiffres, un nombre décimal avec une partie décimale à un ou 2 chiffres à diviser par 10, 100 ou 1000

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Moitie"></a>

## Moitie()
Calculer la moitié d'un nombre pair, d'un impair inférieur à 20, d'un multiple de 200, d'un nombre de la forme a00 avec a impair, d'un nombre de la forme
 a,b avec a et b pairs ou 1xx avec xx un nombre pair

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Tiers"></a>

## Tiers()
Calculer le tiers d'un multiple de 3, d'un multiple de 300, d'un multiple de 30 ou d'un nombre a,b avec a et b multiples de 3

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Quart"></a>

## Quart()
Calculer le quart d'un multiple de 4, d'un impair, d'un multiple de 400, d'un multiple de 40, d'un nombre a,b avec a et b multiples de 4

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Double_moitie_tiers_triple"></a>

## Double\_moitie\_tiers\_triple()
Calculer le double ou le triple d'un nombre, calculer la moitié d'un nombre pair ou le tiers d'un multiple de 3

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_tables_de_multiplications_et_multiples_de_10"></a>

## Exercice\_tables\_de\_multiplications\_et\_multiples\_de\_10()
Les 2 facteurs peuvent terminer par aucun, 1, 2 ou 3 zéros

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_tables_de_multiplications_et_decimaux"></a>

## Exercice\_tables\_de\_multiplications\_et\_decimaux()
Multiplier deux nombres décimaux

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_tables_d_additions"></a>

## Exercice\_tables\_d\_additions()
Additionner deux entiers

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_fractions_simplifier"></a>

## Exercice\_fractions\_simplifier()
Simplifier une fraction, le facteur commun est inférieur à une valeur donnée en paramètre qui est 11 par défaut

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Egalites_entre_fractions"></a>

## Egalites\_entre\_fractions()
Écrire une fraction avec un nouveau dénominateur qui est un multiple de son dénominateur (ce multiple est inférieur à une valeur maximale de 11 par défaut)

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Criteres_de_divisibilite"></a>

## Criteres\_de\_divisibilite()
Un nombre est-il divisible par :

* 2, 5, 10 ?
* 3, 9 ?
* 2, 3, 5, 9, 10 ?
* 2, 3, 5, 9, 10  et un autre nombre qui peut être 7, 13, 17, ou 19 ?

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Tableau_criteres_de_divisibilite"></a>

## Tableau\_criteres\_de\_divisibilite()
Un nombre est-il divisible par 2, 3, 5, 9 ?

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Proportionnalite_pas_proportionnalite"></a>

## Proportionnalite\_pas\_proportionnalite()
Exercice sur la notion de proportionnalité (ou pas)

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Proportionnalite_par_linearite"></a>

## Proportionnalite\_par\_linearite()
On donne une relation de proportionnalité du type n objets coûtent x€ et on demande le prix de y objets
et le nombre d'objets qu'on peut acheter avec z€.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Exercice_fractions_differentes_ecritures"></a>

## Exercice\_fractions\_differentes\_ecritures()
Décomposer une fraction (partie entière + fraction inférieure à 1) puis donner l'écriture décimale.

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_fractions_decomposer"></a>

## Exercice\_fractions\_decomposer()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_conversions_de_longueurs"></a>

## Exercice\_conversions\_de\_longueurs()
Conversions de longueur en utilisant le préfixe pour déterminer la multiplication ou division à faire.

* 1 : De dam, hm, km vers m
* 2 : De dm, cm, mm vers m
* 3 : Conversions en mètres
* 4 : Toutes les conversions de longueurs
* Paramètre supplémentaire : utiliser des nombres décimaux (par défaut tous les nombres sont entiers)

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_conversions"></a>

## Exercice\_conversions()
Conversions  mètres, litres, grammes, octets (et euros pour la version LaTeX) en utilisant le préfixe pour déterminer la multiplication ou division à faire.

* 1 : De da, h, k vers l'unité de référence
* 2 : De d, c, m vers l'unité de référence
* 3 : Multiplications ou divisions vers l'unité de référence
* 4 : Conversions d'octets
* 5 : Un mélange de toutes les conversions
* Paramètre supplémentaire : utiliser des nombres décimaux (par défaut tous les nombres sont entiers)

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_conversions_aires"></a>

## Exercice\_conversions\_aires()
Conversions d'aires en utilisant le préfixe pour déterminer la multiplication ou division à faire.

Dans la correction, on montre que l'on multiplie ou divisie à 2 reprises par le coefficient donné par le préfixe

* 1 : De dam², hm², km² vers m²
* 2 : De dm², cm², mm² vers m²
* 3 : Conversions en mètres-carrés
* 4 : Conversions avec des multiplications ou des divisions
* 5 : Conversions avec des ares, des centiares et des hectares
* 6 : Un mélange de toutes les conversions
* Paramètre supplémentaire : utiliser des nombres décimaux (par défaut tous les nombres sont entiers)

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_conversions_volumes"></a>

## Exercice\_conversions\_volumes()
Conversions de volumes.

Dans la correction, on ne voit qu'une multiplication ou qu'un division pour obtenir le résultat

* 1 : Conversions en mètres-cubes avec des multiplications
* 2 : Conversions en mètres-cubes avec des divisions
* 3 : Conversions en mètres-cubes avec des multiplications ou divisions
* 4 : Conversions avec des multiplications ou divisions
* Paramètre supplémentaire : utiliser des nombres décimaux (par défaut tous les nombres sont entiers)

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Unites_de_volumes_et_de_capacite"></a>

## Unites\_de\_volumes\_et\_de\_capacite()
Conversions d'unités de volumes vers les unités de capacité ou inversement.

Dans la correction, on passe systématiquement par l'équivalence dm3 = L

* 1 : De dam3, m3, dm3, cm3 ou mm3 vers L ou inversement
* 2 :
* 3 :
* 4 :
* 5 :
* 6 : Un mélange de toutes les conversions
* Paramètre supplémentaire : utiliser des nombres décimaux (par défaut tous les nombres sont entiers)

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_perimetres_et_aires"></a>

## Exercice\_perimetres\_et\_aires()
Déterminer le périmètre et l'aire d'un carré, d'un rectangle, d'un triangle rectangle, d'un cercle

* 1 : Carré, rectangle et triangle rectangle
* 2: Uniquement des cercles
* 3 : Les 4 sont demandés

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_ecriture_decimale_a_partir_de_fraction_decimale"></a>

## Exercice\_ecriture\_decimale\_a\_partir\_de\_fraction\_decimale()
On donne une fraction qui a pour dénominateur 10, 100 ou 1 000, il faut donner l'écriture décimale.

Le numérateur est de la forme X, XX, X0X, X00X ou XXX

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_multiplier_ou_diviser_un_nombre_entier_par_10_100_1000"></a>

## Exercice\_multiplier\_ou\_diviser\_un\_nombre\_entier\_par\_10\_100\_1000()
Multiplier ou diviser un nombre entier par 10, 100 ou 1 000

Le nombre entier est de la forme X, XX, X0X, X00X ou XXX

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Comparer_decimaux"></a>

## Comparer\_decimaux()
Comparer deux nombres décimaux

Les types de comparaisons sont :
* ab ? ba
* aa,bb ? aa,cc
* a,b  a,cc avec b>c
* 0,ab 0,ba
* 0,a0b 0,b0a
* a,b a,b0
* 0,0ab 0,0a0b
* a,bb  a,ccc avec b>c
* a+1,bb  a,cccc avec cccc>bb

aa, bb, cc correspondent à des nombres à 2 chiffres (ces 2 chiffres pouvant être distincts)

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Pourcentage_d_un_nombre"></a>

## Pourcentage\_d\_un\_nombre()
Calculer 10, 20, 30, 40 ou 50% d'un nombre

**Kind**: global function  
**Auteur**: Rémi Angot + Jean-claude Lhote  
<a name="Fraction_d_un_nombre"></a>

## Fraction\_d\_un\_nombre()
Calculer la fracton d'un nombre divisible par le dénominateur ... ou pas.

Par défaut la division du nombre par le dénominateur est inférieure à 11

**Kind**: global function  
**Auteur**: Rémi Angot + Jean-Claude Lhote  
<a name="Probleme_course"></a>

## Probleme\_course()
On achète 2 aliments dont on connait la masse (un en grammes et l'autre en kilogrammes) et le prix au kilogramme. Il faut calculer le prix total.

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Aire_de_triangles"></a>

## Aire\_de\_triangles()
Calculer l'aire de 3 triangles dont une hauteur est tracée.

Une figure dynamique est disponible sur laquelle on peut déplacer le pied de la hauteur.

Il n'existe pas de version LaTeX de cet exercice.

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Perimetre_aire_disques"></a>

## Perimetre\_aire\_disques()
4 cercles sont tracés, 2 dont on connait le rayon et 2 dont on connait le diamètre.
* 1 : Calculer le périmètre de cercles
* 2 : Calculer l'aire de disques
* 3 : Calculer le périmètre et l'aire de disques

Pas de version LaTeX

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Perimetre_aire_et_portions_de_disques"></a>

## Perimetre\_aire\_et\_portions\_de\_disques()
3 figures sont données, 1 quart de disque, un demi-disque et un 3-quarts de disque
* 1 : Calculer les périmètres
* 2 : Calculer les aires
* 3 : Calculer les périmètres et aires
Pas de version LaTeX

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Perimetre_ou_aire_de_carres_rectangles_triangles"></a>

## Perimetre\_ou\_aire\_de\_carres\_rectangles\_triangles()
Un carré, un rectangle et un triangle rectangle sont tracés.

Il faut calculer les aires et périmètres.

Pas de version LaTeX

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Perimetre_ou_aire_de_figures_composees"></a>

## Perimetre\_ou\_aire\_de\_figures\_composees()
Deux figures composés de rectangles et de triangles sont tracés.

Il faut calculer le périmètre et l'aire par addition ou soustraction d'aires

Pas de version LaTeX

Un seul type de figure pour l'instant.

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Connaitre_formules_de_perimetre_et_aires"></a>

## Connaitre\_formules\_de\_perimetre\_et\_aires()
Citer des formules de périmètre, des formules d'aire ou la définition de π

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_differentes_ecritures_nombres_decimaux"></a>

## Exercice\_differentes\_ecritures\_nombres\_decimaux()
Compléter des égalités sur les nombres décimaux
* n/100 = .../10 + .../100
* n/100 = .../100 + .../10
* .../100 = u+ d/10 + c/100
* u = .../10
* u = .../100
* n/10 = ... + .../10 + .../100

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Additions_soustractions_multiplications_posees"></a>

## Additions\_soustractions\_multiplications\_posees()
Additions, soustractions et multiplications posées de nombres entiers

* abcd +efg
* abc0-efg
* 1abc-def
* abc*d0e tables de 2 à 5
* abc*de tables de 5 à 9

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Additionner_soustraires_decimaux"></a>

## Additionner\_soustraires\_decimaux()
Additions et soustractions de nombres décimaux
* xxx-xx,x
* xxx-xx,xx
* xxx,x-xxx
* x0x-xx9,x
* xxx+xx,x
* xxx+xx,xx
* xxx,x+xxx
* x0x+xx9,x

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Divisions_euclidiennes"></a>

## Divisions\_euclidiennes()
Poser et effectuer les divisions euclidiennes suivantes puis donner l'égalité fondamentale correspondante.

Niveau de difficulté 1 :
* division par 2, 3 , 4 ou 5
* division par 6 à 9
* un 0 dans le quotient

Niveau de difficulté 2 :
* division par 11, 12, 15, 25
* division par 13,14,21,22,23 ou 24 et un 0 dans le quotient
* division par un multiple de 10 et un 0 dans le quotient

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Division_decimale"></a>

## Division\_decimale()
Effectuer les divisions décimales suivantes et donner la valeur exacte de leur quotient.

Niveau de difficulté 1 :
* entier divisé par 4 quotient : xx,25 ou xx,75
* entier divisé par 8 quotient : x,125 ou x,375 ou x,625 ou x,875
* entier divisé par 6 quotient : xxx,5
* quotient xx,xx division par 2, 3 , 4 ou 5
* quotient x,xxx division par 6 à 9
* un 0 dans le quotient

Niveau de difficulté 2 : division par 3, 7 ou 9

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Multiplier_decimaux"></a>

## Multiplier\_decimaux()
Multiplication de deux nombres décimaux

* xxx * xx,x chiffres inférieurs à 5
* xx,x * x,x
* x,xx * x0x
* 0,xx * x,x

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Multiplier_decimaux_par_10_100_1000"></a>

## Multiplier\_decimaux\_par\_10\_100\_1000()
Multiplication d'un nombre décimal dans différentes écritures par 10, 100, 1000

 * Type 1 : écriture décimale
 * Type 2 : écriture fractionnaire
 * Type 3 : écritures fractionnaires et décimales


 * Sup2 : avec ou sans calculs à trous

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Priorites"></a>

## Priorites()
Plusieurs type de calcul avec des entiers.

Sans parenthèses :
* a+b*c
* a+b÷c
* a÷b*c
* a-b*c
* a*b÷c
* a*b+c
* a-b+c
* a+b+c*d
* a*b+c*d
* a*b*c-d
* a*b-c÷d
* a*b+c÷d

Avec parenthèses :
* a*(b-c)
* (a-b)*c
* (a-b)÷c
* a÷(b+c)
* (a-b)÷c
* a*(b-c)*d
* a*b*(c-d)
* a*(b-c*d)
* (a+b*c)÷d
* a*(b-c*d)
* a*b÷(c+d)
* a*(b÷c+d)

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Code_LaTeX_personnalise"></a>

## Code\_LaTeX\_personnalise()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="HTML_personnalise"></a>

## HTML\_personnalise()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Pavages_et_reflexion"></a>

## Pavages\_et\_reflexion()
Pavages et symétrie axiale.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote
Pas de version LaTeX  
<a name="Calcul_de_volumes"></a>

## Calcul\_de\_volumes()
Calcul de volumes (cube et pavé droit).

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Transformations"></a>

## Transformations()
Transformations : trouvers un point numéroté par une des transformations du plan.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote
Pas de version LaTeX  
<a name="Pavages_et_demi_tour"></a>

## Pavages\_et\_demi\_tour()
Exercice en html seulement. Symétrie centrale dans un pavage.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Pavages_et_symetries"></a>

## Pavages\_et\_symetries()
Exercice en html seulement. Symétrie axiale dans un pavage.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Pavages_et_translation"></a>

## Pavages\_et\_translation()
Exercice en html seulement. Translations dans un pavage.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Pavages_et_rotation"></a>

## Pavages\_et\_rotation()
Exercice en html seulement. Rotationss dans un pavage.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Reperage_point_du_quart_de_plan"></a>

## Reperage\_point\_du\_quart\_de\_plan()
Lire les coordonnées d'un point du quart de plan positif avec une précision allant de l'unité à 0,25.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Vocabulaire_des_triangles"></a>

## Vocabulaire\_des\_triangles()
Vocabulaire des triangles
6G20-2 ; 5G20-1

**Kind**: global function  
**Author**: Sébastien Lozano  
<a name="Notation_segment_droite_demi_droite"></a>

## Notation\_segment\_droite\_demi\_droite()
Utiliser les notations des segments, droites et demi-droites

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Description_segment_droite_demi_droite"></a>

## Description\_segment\_droite\_demi\_droite()
Utiliser les notations des segments, droites et demi-droites

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Vocabulaire_des_triangles_6e"></a>

## Vocabulaire\_des\_triangles\_6e()
Vocabulaire des triangles
6G20-2

**Kind**: global function  
**Author**: Sébastien Lozano  
<a name="Vocabulaire_des_triangles_5e"></a>

## Vocabulaire\_des\_triangles\_5e()
Vocabulaire des triangles
5G20-1

**Kind**: global function  
**Author**: Sébastien Lozano  
<a name="Proportionnalite_par_linearite_bis"></a>

## Proportionnalite\_par\_linearite\_bis()
Produire une forme littérale en introduisant une lettre pour désigner une valeur inconnue
* 6P11-1

**Kind**: global function  
**Author**: Sébastien Lozano  
<a name="Tracer_triangle_2_angles"></a>

## Tracer\_triangle\_2\_angles()
Un nombre à 2 chiffres (non multiple de 10) + 9

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="LaTeX_static"></a>

## LaTeX\_static()
**Kind**: global function  
**Auteur**: Rémi Angot  
