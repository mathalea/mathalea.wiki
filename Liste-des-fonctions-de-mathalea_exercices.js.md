## Functions

<dl>
<dt><a href="#Exercice">Exercice()</a></dt>
<dd><p>Classe parente de tous les exercices</p>
</dd>
<dt><a href="#Conversions_de_durees">Conversions_de_durees()</a></dt>
<dd><p>Conversions de durées.</p>
<ul>
<li>1 : H vers min ou H ou min ou Hmin vers s </li>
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
<dd><p>Additions de durées de différents : </p>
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
Paramétrage possible : </p>
<ul>
<li>1 : calculs de durées </li>
<li>2 : calculer l&#39;heure de début</li>
<li>3 : calculer l&#39;heure de fin</li>
<li>4 : mélange des 3 types précédents</li>
</ul>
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
<dd><p>Mélange équitable d&#39;additions, de soustractions, de multiplications et de divisions </p>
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
<dt><a href="#Exercice_additions_relatifs_a_trou">Exercice_additions_relatifs_a_trou()</a></dt>
<dd></dd>
<dt><a href="#Exercice_soustractions_relatifs">Exercice_soustractions_relatifs()</a></dt>
<dd></dd>
<dt><a href="#Exercice_multiplications_relatifs">Exercice_multiplications_relatifs()</a></dt>
<dd></dd>
<dt><a href="#Exercice_fractions_simplifier">Exercice_fractions_simplifier()</a></dt>
<dd></dd>
<dt><a href="#Egalites_entre_fractions">Egalites_entre_fractions()</a></dt>
<dd></dd>
<dt><a href="#Criteres_de_divisibilite">Criteres_de_divisibilite()</a></dt>
<dd></dd>
<dt><a href="#Exercice_comparer_deux_fractions">Exercice_comparer_deux_fractions()</a></dt>
<dd></dd>
<dt><a href="#Exercice_comparer_quatre_fractions">Exercice_comparer_quatre_fractions()</a></dt>
<dd></dd>
<dt><a href="#Exercice_additionner_des_fractions_5e">Exercice_additionner_des_fractions_5e()</a></dt>
<dd></dd>
<dt><a href="#Exercice_additionner_ou_soustraire_des_fractions_5e">Exercice_additionner_ou_soustraire_des_fractions_5e()</a></dt>
<dd></dd>
<dt><a href="#Exercice_additionner_des_fractions">Exercice_additionner_des_fractions()</a></dt>
<dd></dd>
<dt><a href="#Exercice_additionner_ou_soustraire_des_fractions">Exercice_additionner_ou_soustraire_des_fractions()</a></dt>
<dd></dd>
<dt><a href="#Exercice_trouver_l_inverse">Exercice_trouver_l_inverse()</a></dt>
<dd></dd>
<dt><a href="#Exercice_multiplier_fractions">Exercice_multiplier_fractions()</a></dt>
<dd></dd>
<dt><a href="#Exercice_diviser_fractions">Exercice_diviser_fractions()</a></dt>
<dd></dd>
<dt><a href="#Exercice_additionner_fraction_produit">Exercice_additionner_fraction_produit()</a></dt>
<dd></dd>
<dt><a href="#Exercice_fractions_differentes_ecritures">Exercice_fractions_differentes_ecritures()</a></dt>
<dd></dd>
<dt><a href="#Exercice_fractions_decomposer">Exercice_fractions_decomposer()</a></dt>
<dd></dd>
<dt><a href="#Exercice_conversions_de_longueurs">Exercice_conversions_de_longueurs()</a></dt>
<dd></dd>
<dt><a href="#Exercice_conversions">Exercice_conversions()</a></dt>
<dd></dd>
<dt><a href="#Exercice_conversions_aires">Exercice_conversions_aires()</a></dt>
<dd></dd>
<dt><a href="#Exercice_conversions_volumes">Exercice_conversions_volumes()</a></dt>
<dd></dd>
<dt><a href="#Exercice_perimetres_et_aires">Exercice_perimetres_et_aires()</a></dt>
<dd></dd>
<dt><a href="#Exercice_simplification_somme_algebrique">Exercice_simplification_somme_algebrique()</a></dt>
<dd></dd>
<dt><a href="#Exercice_additions_et_soustraction_de_relatifs">Exercice_additions_et_soustraction_de_relatifs()</a></dt>
<dd></dd>
<dt><a href="#Exercice_additions_de_5_relatifs">Exercice_additions_de_5_relatifs()</a></dt>
<dd></dd>
<dt><a href="#Exercice_developper">Exercice_developper()</a></dt>
<dd></dd>
<dt><a href="#Double_distributivite">Double_distributivite()</a></dt>
<dd></dd>
<dt><a href="#Developper_Identites_remarquables2">Developper_Identites_remarquables2()</a></dt>
<dd></dd>
<dt><a href="#Developper_Identites_remarquables3">Developper_Identites_remarquables3()</a></dt>
<dd></dd>
<dt><a href="#Factoriser_Identites_remarquables3">Factoriser_Identites_remarquables3()</a></dt>
<dd></dd>
<dt><a href="#Factoriser_Identites_remarquables2">Factoriser_Identites_remarquables2()</a></dt>
<dd></dd>
<dt><a href="#Exercice_substituer">Exercice_substituer()</a></dt>
<dd></dd>
<dt><a href="#Exercice_equation1">Exercice_equation1()</a></dt>
<dd></dd>
<dt><a href="#Exercice_ecriture_decimale_a_partir_de_fraction_decimale">Exercice_ecriture_decimale_a_partir_de_fraction_decimale()</a></dt>
<dd></dd>
<dt><a href="#Exercice_multiplier_ou_diviser_un_nombre_entier_par_10_100_1000">Exercice_multiplier_ou_diviser_un_nombre_entier_par_10_100_1000()</a></dt>
<dd></dd>
<dt><a href="#Comparer_decimaux">Comparer_decimaux()</a></dt>
<dd></dd>
<dt><a href="#Pourcentage_d_un_nombre">Pourcentage_d_un_nombre()</a></dt>
<dd></dd>
<dt><a href="#Fraction_d_un_nombre">Fraction_d_un_nombre()</a></dt>
<dd></dd>
<dt><a href="#Calculer_des_frequences">Calculer_des_frequences()</a></dt>
<dd></dd>
<dt><a href="#Calculer_des_moyennes">Calculer_des_moyennes()</a></dt>
<dd></dd>
<dt><a href="#Calculer_des_etendues">Calculer_des_etendues()</a></dt>
<dd></dd>
<dt><a href="#Variation_en_pourcentages">Variation_en_pourcentages()</a></dt>
<dd></dd>
<dt><a href="#Probleme_course">Probleme_course()</a></dt>
<dd></dd>
<dt><a href="#Aire_de_triangles">Aire_de_triangles()</a></dt>
<dd></dd>
<dt><a href="#Perimetre_aire_disques">Perimetre_aire_disques()</a></dt>
<dd></dd>
<dt><a href="#Perimetre_aire_et_portions_de_disques">Perimetre_aire_et_portions_de_disques()</a></dt>
<dd></dd>
<dt><a href="#Perimetre_ou_aire_de_carres_rectangles_triangles">Perimetre_ou_aire_de_carres_rectangles_triangles()</a></dt>
<dd></dd>
<dt><a href="#Perimetre_ou_aire_de_figures_composees">Perimetre_ou_aire_de_figures_composees()</a></dt>
<dd></dd>
<dt><a href="#Exercice_differentes_ecritures_nombres_decimaux">Exercice_differentes_ecritures_nombres_decimaux()</a></dt>
<dd></dd>
<dt><a href="#Additions_soustractions_multiplications_posees">Additions_soustractions_multiplications_posees()</a></dt>
<dd></dd>
<dt><a href="#Additionner_soustraires_decimaux">Additionner_soustraires_decimaux()</a></dt>
<dd></dd>
<dt><a href="#Divisions_euclidiennes">Divisions_euclidiennes()</a></dt>
<dd></dd>
<dt><a href="#Division_decimale">Division_decimale()</a></dt>
<dd></dd>
<dt><a href="#Multiplier_decimaux">Multiplier_decimaux()</a></dt>
<dd></dd>
<dt><a href="#Ecrire_une_expression_litterale">Ecrire_une_expression_litterale()</a></dt>
<dd></dd>
<dt><a href="#Traduire_un_programme_de_calcul">Traduire_un_programme_de_calcul()</a></dt>
<dd></dd>
<dt><a href="#Calculer_la_valeur_d_une_expression_litterale">Calculer_la_valeur_d_une_expression_litterale()</a></dt>
<dd></dd>
<dt><a href="#Tester_une_egalite">Tester_une_egalite()</a></dt>
<dd></dd>
<dt><a href="#Reduire_une_expression_litterale">Reduire_une_expression_litterale()</a></dt>
<dd></dd>
<dt><a href="#Exercice_Thales">Exercice_Thales()</a></dt>
<dd></dd>
<dt><a href="#Exercice_Pythagore">Exercice_Pythagore()</a></dt>
<dd></dd>
<dt><a href="#Exercice_Trigo_longueurs">Exercice_Trigo_longueurs()</a></dt>
<dd></dd>
<dt><a href="#Exercice_Trigo_angles">Exercice_Trigo_angles()</a></dt>
<dd></dd>
<dt><a href="#Reciproque_Pythagore">Reciproque_Pythagore()</a></dt>
<dd></dd>
<dt><a href="#Problemes_Pythagore">Problemes_Pythagore()</a></dt>
<dd></dd>
<dt><a href="#Resoudre_une_equation_produit_nul">Resoudre_une_equation_produit_nul()</a></dt>
<dd></dd>
<dt><a href="#Code_LaTeX_personnalise">Code_LaTeX_personnalise()</a></dt>
<dd></dd>
<dt><a href="#HTML_personnalise">HTML_personnalise()</a></dt>
<dd></dd>
<dt><a href="#LaTeX_static">LaTeX_static()</a></dt>
<dd></dd>
</dl>

<a name="Exercice"></a>

## Exercice()
Classe parente de tous les exercices

**Kind**: global function  
**Auteur**: Rémi Angot  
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
<a name="Exercice_additions_relatifs_a_trou"></a>

## Exercice\_additions\_relatifs\_a\_trou()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_soustractions_relatifs"></a>

## Exercice\_soustractions\_relatifs()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_multiplications_relatifs"></a>

## Exercice\_multiplications\_relatifs()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_fractions_simplifier"></a>

## Exercice\_fractions\_simplifier()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Egalites_entre_fractions"></a>

## Egalites\_entre\_fractions()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Criteres_de_divisibilite"></a>

## Criteres\_de\_divisibilite()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_comparer_deux_fractions"></a>

## Exercice\_comparer\_deux\_fractions()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_comparer_quatre_fractions"></a>

## Exercice\_comparer\_quatre\_fractions()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_additionner_des_fractions_5e"></a>

## Exercice\_additionner\_des\_fractions\_5e()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_additionner_ou_soustraire_des_fractions_5e"></a>

## Exercice\_additionner\_ou\_soustraire\_des\_fractions\_5e()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_additionner_des_fractions"></a>

## Exercice\_additionner\_des\_fractions()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_additionner_ou_soustraire_des_fractions"></a>

## Exercice\_additionner\_ou\_soustraire\_des\_fractions()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_trouver_l_inverse"></a>

## Exercice\_trouver\_l\_inverse()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Exercice_multiplier_fractions"></a>

## Exercice\_multiplier\_fractions()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Exercice_diviser_fractions"></a>

## Exercice\_diviser\_fractions()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Exercice_additionner_fraction_produit"></a>

## Exercice\_additionner\_fraction\_produit()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Exercice_fractions_differentes_ecritures"></a>

## Exercice\_fractions\_differentes\_ecritures()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_fractions_decomposer"></a>

## Exercice\_fractions\_decomposer()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_conversions_de_longueurs"></a>

## Exercice\_conversions\_de\_longueurs()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_conversions"></a>

## Exercice\_conversions()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_conversions_aires"></a>

## Exercice\_conversions\_aires()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_conversions_volumes"></a>

## Exercice\_conversions\_volumes()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_perimetres_et_aires"></a>

## Exercice\_perimetres\_et\_aires()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_simplification_somme_algebrique"></a>

## Exercice\_simplification\_somme\_algebrique()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_additions_et_soustraction_de_relatifs"></a>

## Exercice\_additions\_et\_soustraction\_de\_relatifs()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_additions_de_5_relatifs"></a>

## Exercice\_additions\_de\_5\_relatifs()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_developper"></a>

## Exercice\_developper()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Double_distributivite"></a>

## Double\_distributivite()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Developper_Identites_remarquables2"></a>

## Developper\_Identites\_remarquables2()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Developper_Identites_remarquables3"></a>

## Developper\_Identites\_remarquables3()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Factoriser_Identites_remarquables3"></a>

## Factoriser\_Identites\_remarquables3()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Factoriser_Identites_remarquables2"></a>

## Factoriser\_Identites\_remarquables2()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Exercice_substituer"></a>

## Exercice\_substituer()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_equation1"></a>

## Exercice\_equation1()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_ecriture_decimale_a_partir_de_fraction_decimale"></a>

## Exercice\_ecriture\_decimale\_a\_partir\_de\_fraction\_decimale()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_multiplier_ou_diviser_un_nombre_entier_par_10_100_1000"></a>

## Exercice\_multiplier\_ou\_diviser\_un\_nombre\_entier\_par\_10\_100\_1000()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Comparer_decimaux"></a>

## Comparer\_decimaux()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Pourcentage_d_un_nombre"></a>

## Pourcentage\_d\_un\_nombre()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Fraction_d_un_nombre"></a>

## Fraction\_d\_un\_nombre()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Calculer_des_frequences"></a>

## Calculer\_des\_frequences()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Calculer_des_moyennes"></a>

## Calculer\_des\_moyennes()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Calculer_des_etendues"></a>

## Calculer\_des\_etendues()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Variation_en_pourcentages"></a>

## Variation\_en\_pourcentages()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Probleme_course"></a>

## Probleme\_course()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Aire_de_triangles"></a>

## Aire\_de\_triangles()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Perimetre_aire_disques"></a>

## Perimetre\_aire\_disques()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Perimetre_aire_et_portions_de_disques"></a>

## Perimetre\_aire\_et\_portions\_de\_disques()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Perimetre_ou_aire_de_carres_rectangles_triangles"></a>

## Perimetre\_ou\_aire\_de\_carres\_rectangles\_triangles()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Perimetre_ou_aire_de_figures_composees"></a>

## Perimetre\_ou\_aire\_de\_figures\_composees()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_differentes_ecritures_nombres_decimaux"></a>

## Exercice\_differentes\_ecritures\_nombres\_decimaux()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Additions_soustractions_multiplications_posees"></a>

## Additions\_soustractions\_multiplications\_posees()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Additionner_soustraires_decimaux"></a>

## Additionner\_soustraires\_decimaux()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Divisions_euclidiennes"></a>

## Divisions\_euclidiennes()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Division_decimale"></a>

## Division\_decimale()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Multiplier_decimaux"></a>

## Multiplier\_decimaux()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Ecrire_une_expression_litterale"></a>

## Ecrire\_une\_expression\_litterale()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Traduire_un_programme_de_calcul"></a>

## Traduire\_un\_programme\_de\_calcul()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Calculer_la_valeur_d_une_expression_litterale"></a>

## Calculer\_la\_valeur\_d\_une\_expression\_litterale()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Tester_une_egalite"></a>

## Tester\_une\_egalite()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Reduire_une_expression_litterale"></a>

## Reduire\_une\_expression\_litterale()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Exercice_Thales"></a>

## Exercice\_Thales()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Exercice_Pythagore"></a>

## Exercice\_Pythagore()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Exercice_Trigo_longueurs"></a>

## Exercice\_Trigo\_longueurs()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Exercice_Trigo_angles"></a>

## Exercice\_Trigo\_angles()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote
Calcul d'angle dans le triangle rectangle
Le niveau 1 se limite à l'utilisation de Arccos
Le niveau 2 utilise la fonction trigo la plus pertinente pour un calcul direct  
<a name="Reciproque_Pythagore"></a>

## Reciproque\_Pythagore()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Problemes_Pythagore"></a>

## Problemes\_Pythagore()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Resoudre_une_equation_produit_nul"></a>

## Resoudre\_une\_equation\_produit\_nul()
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Code_LaTeX_personnalise"></a>

## Code\_LaTeX\_personnalise()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="HTML_personnalise"></a>

## HTML\_personnalise()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="LaTeX_static"></a>

## LaTeX\_static()
**Kind**: global function  
**Auteur**: Rémi Angot  
