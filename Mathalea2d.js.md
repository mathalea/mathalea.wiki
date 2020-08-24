## Functions

<dl>
<dt><a href="#Point">Point()</a></dt>
<dd><p>A = point(&#39;A&#39;) //son nom
A = point(x,y) //ses coordonnées
A = point(x,y,&#39;A&#39;) //ses coordonnées et son nom
A = point(x,y,&#39;A&#39;,below&#39;) //ses coordonnées,son nom et la position de son label</p>
</dd>
<dt><a href="#TracePoint">TracePoint()</a></dt>
<dd><p>tracePoint(A) // Place une croix à l&#39;emplacement du point A
tracePoint(A,B,C,D) // Place une croix pour les différents points
tracePoint(A,B,C,D,&#39;blue&#39;) // Place une croix pour les différents points</p>
</dd>
<dt><a href="#milieu">milieu()</a></dt>
<dd><p>M = milieu(A,B) //M est le milieu de [AB]
M = milieu(A,B,&#39;M&#39;) //M est le milieu [AB] et se nomme M
M = milieu(A,B,&#39;M&#39;,&#39;below&#39;) //M est le milieu [AB], se nomme M et le nom est en dessous du point</p>
</dd>
<dt><a href="#pointSurSegment">pointSurSegment()</a></dt>
<dd><p>M = pointSurSegment(A,B,l) //M est le point de [AB] à l cm de A
M = pointSurSegment(A,B,l,&#39;M&#39;) //M est le point de [AB] à l cm de A et se nomme M
M = pointSurSegment(A,B,l,&#39;M&#39;,&#39;below&#39;) //M est le point de [AB] à l cm de A, se nomme M et le nom est en dessous du point</p>
<p>M = pointSurSegment(A,B,&#39;h&#39;,&#39;M&#39;) // M est un point au hasard sur [AB] (on peut écrire n&#39;importe quel texte à la place de &#39;h&#39;)
M = pointSurSegment(A,B) // M est un point au hasard sur [AB]</p>
</dd>
<dt><a href="#pointSurCercle">pointSurCercle(c, angle, nom, positionLabel)</a></dt>
<dd></dd>
<dt><a href="#pointSurDroite">pointSurDroite()</a></dt>
<dd><p>P=pointSurDroite(d,x) retourne un point sur la droite d dont l&#39;abscisse est x. Si c&#39;est impossible (droite verticale) alors ce sera le point dont l&#39;ordonnée vaut x.</p>
</dd>
<dt><a href="#pointIntersectionDD">pointIntersectionDD()</a></dt>
<dd><p>M = pointIntersectionDD(d1,d2,&#39;M&#39;,&#39;below&#39;) //M est le point d&#39;intersection des droites (d1) et (d2)</p>
</dd>
<dt><a href="#LabelPoint">LabelPoint()</a></dt>
<dd><p>labelPoint(A,B) pour nommer les points A et B
Le nombre d&#39;arguments n&#39;est pas limité</p>
</dd>
<dt><a href="#barycentre">barycentre(p)</a></dt>
<dd><p>P = barycentre(p,&#39;P&#39;,&#39;below&#39;) Crée le point P barycentre du polygone p, son nom &#39;P&#39; sera placé sous le point si il est tracé et labelisé.</p>
</dd>
<dt><a href="#Droite">Droite()</a></dt>
<dd><p>d = droite(A,B) // La droite passant par A et B
d = droite(A,B,&#39;(d)&#39;) // La droite passant par A et B se nommant (d)
d = droite(a,b,c,&#39;(d)&#39;) // La droite définie par les coefficients de ax +by + c=0 (équation de la droite (a,b)!=(0,0))
d = droite(A,B,&#39;(d)&#39;,&#39;blue&#39;) //La droite passant par A et B se nommant (d) et de couleur bleue</p>
</dd>
<dt><a href="#droiteParPointEtVecteur">droiteParPointEtVecteur()</a></dt>
<dd><p>d = droiteParPointEtVecteur(A,v,&#39;d1&#39;,red&#39;) //Droite passant par A, de vecteur directeur v et de couleur rouge</p>
</dd>
<dt><a href="#droiteParPointEtParallele">droiteParPointEtParallele()</a></dt>
<dd><p>d = droiteParPointEtParallele(A,d,&#39;d1&#39;,red&#39;) // Trace en rouge la parallèle à la droite (d) passant par A</p>
</dd>
<dt><a href="#droiteParPointEtPerpendiculaire">droiteParPointEtPerpendiculaire()</a></dt>
<dd><p>d = droiteParPointEtPerpendiculaire(A,d,&#39;d1&#39;,red&#39;) // Trace en rouge la perpendiculaire à la droite (d) passant par A</p>
</dd>
<dt><a href="#droiteHorizontaleParPoint">droiteHorizontaleParPoint()</a></dt>
<dd><p>d = droiteHorizontaleParPoint(A,&#39;d1&#39;,red&#39;) // Trace en rouge la droite horizontale passant par A</p>
</dd>
<dt><a href="#droiteVerticaleParPoint">droiteVerticaleParPoint()</a></dt>
<dd><p>d = droiteVerticaleParPoint(A,&#39;d1&#39;,red&#39;) // Trace en rouge la droite verticale passant par A</p>
</dd>
<dt><a href="#droiteParPointEtPente">droiteParPointEtPente()</a></dt>
<dd><p>d = droiteParPointEtPente(A,p,&#39;d1&#39;,red&#39;) //Droite passant par A, de pente p et de couleur rouge</p>
</dd>
<dt><a href="#mediatrice">mediatrice()</a></dt>
<dd><p>d = mediatrice(A,B) // Médiatrice de [AB]
d = mediatrice(A,B,&#39;d&#39;, &#39;blue&#39;) // Médiatrice de [AB] nommée (d) en bleu</p>
</dd>
<dt><a href="#CodageMediatrice">CodageMediatrice()</a></dt>
<dd><p>m = codageMediatrice(A,B,&#39;blue&#39;,&#39;×&#39;) // Ajoute le codage du milieu et de l&#39;angle droit pour la médiatrice de [AB] en bleu</p>
</dd>
<dt><a href="#CodageMilieu">CodageMilieu()</a></dt>
<dd><p>c=codageMilieu(A,B,&#39;red&#39;,&#39;||&#39;,false) marque les deux moitiés du segment [AB] avec || en rouge, le milieu n&#39;est pas tracé car dernier argument à false.
m=codageMilieu(C,D) marque l&#39;emplacement du milieu de [CD] et marque avec X les deux moitiés.</p>
</dd>
<dt><a href="#ConstructionMediatrice">ConstructionMediatrice()</a></dt>
<dd><p>m = constructionMediatrice(A,B,false,&#39;blue&#39;,&#39;×&#39;) // Trace et code la médiatrice en laissant apparent les traits de construction au compas</p>
</dd>
<dt><a href="#bissectrice">bissectrice()</a></dt>
<dd><p>d = bissectrice(A,O,B) // Bissectrice de l&#39;angle AOB
d = bissectrice(A,O,B,&#39;blue&#39;) // Bissectrice de l&#39;angle AOB en bleu</p>
</dd>
<dt><a href="#CodageBissectrice">CodageBissectrice()</a></dt>
<dd><p>m = codagebissectrice(A,O,B) ajoute des arcs marqués de part et d&#39;autres de la bissectrice mais ne trace pas celle-ci.</p>
</dd>
<dt><a href="#ConstructionBissectrice">ConstructionBissectrice()</a></dt>
<dd><p>m = constructionMediatrice(A,B,false,&#39;blue&#39;,&#39;×&#39;) // Trace et code la médiatrice en laissant apparent les traits de construction au compas</p>
</dd>
<dt><a href="#Polyline">Polyline()</a></dt>
<dd><p>polyline(A,B,C,D,E) //Trace la ligne brisée ABCDE</p>
</dd>
<dt><a href="#Vecteur">Vecteur()</a></dt>
<dd><p>v = vecteur(&#39;V&#39;) // son nom
v = vecteur(x,y) // ses composantes
v = vecteur(A,B) // son origine et son extrémité (deux Points)
v = vecteur(x,y,&#39;v&#39;) // son nom et ses composantes.</p>
</dd>
<dt><a href="#Segment">Segment()</a></dt>
<dd><p>s = segment(A,B) //Segment d&#39;extrémités A et B
s = segment(A,B,&#39;blue&#39;) //Segment d&#39;extrémités A et B et de couleur bleue
s = segment(x1,y1,x2,y2) //Segment défini par les coordonnées des deux extrémités
s = segment(x1,y1,x2,y2,&#39;blue&#39;) //Segment défini par les coordonnées des deux extrémités et de couleur bleue</p>
</dd>
<dt><a href="#segmentAvecExtremites">segmentAvecExtremites()</a></dt>
<dd><p>s = segmentAvecExtremites(A,B) //Segment d&#39;extrémités A et B
s = segmentAvecExtremites(A,B,&#39;blue&#39;) //Segment d&#39;extrémités A et B et de couleur bleue
s = segmentAvecExtremites(x1,y1,x2,y2) //Segment définit par les coordonnées des deux extrémités
s = segmentAvecExtremites(x1,y1,x2,y2,&#39;blue&#39;) //Segment définit par les coordonnées des deux extrémités et de couleur bleue</p>
</dd>
<dt><a href="#demiDroite">demiDroite()</a></dt>
<dd><p>s = demiDroite(A,B) //Demi-droite d&#39;origine A passant par B
s = demiDroite(A,B,&#39;blue&#39;) //Demi-droite d&#39;origine A passant par B et de couleur bleue</p>
</dd>
<dt><a href="#demiDroiteAvecExtremite">demiDroiteAvecExtremite()</a></dt>
<dd><p>s = DemiDroiteAvecExtremite(A,B) //Demi-droite d&#39;origine A passant par B avec l&#39;origine marquée
s = DemiDroiteAvecExtremite(A,B,&#39;blue&#39;) //Demi-droite d&#39;origine A passant par B et de couleur bleue avec l&#39;origine marquée</p>
</dd>
<dt><a href="#Polygone">Polygone()</a></dt>
<dd><p>polygone(A,B,C,D,E) //Trace ABCDE
polygone([A,B,C,D],&quot;blue&quot;) // Trace ABCD en bleu</p>
</dd>
<dt><a href="#polygoneRegulier">polygoneRegulier()</a></dt>
<dd><p>polygoneRegulier(A,B,n) //Trace le polygone régulier direct à n côtés qui a pour côté [AB]</p>
</dd>
<dt><a href="#polygoneRegulierIndirect">polygoneRegulierIndirect()</a></dt>
<dd><p>polygoneRegulierIndirect(A,B,n) //Trace le polygone régulier indirect à n côtés qui a pour côté [AB]</p>
</dd>
<dt><a href="#carre">carre()</a></dt>
<dd><p>carre(A,B) //Trace le carré direct qui a pour côté [AB] et code les 4 angles droits et 4 côtés de même longueur
carre(A,B,&#39;blue&#39;) //Trace en bleu le carré direct qui a pour côté [AB] et code les 4 angles droits et 4 côtés de même longueur</p>
</dd>
<dt><a href="#carreIndirect">carreIndirect()</a></dt>
<dd><p>carreIndirect(A,B) //Trace le carré indirect qui a pour côté [AB]</p>
</dd>
<dt><a href="#polygoneRegulierParCentreEtRayon">polygoneRegulierParCentreEtRayon()</a></dt>
<dd><p>polygoneRegulierParCentreEtRayon(O,r,n) //Trace le polygone régulier à n côtés et de rayon r</p>
</dd>
<dt><a href="#triangle2points2longueurs">triangle2points2longueurs()</a></dt>
<dd><p>t = triangle2points2longueurs(A,B,4,7) // Trace le triangle ABC tel que AC = 4 cm et BC = 7 cm (par défaut C a l&#39;ordonnée la plus grande possible)
C = t.listePoints[2] // Récupère le 3e sommet dans la variable C
t = triangle2points2longueurs(A,B,4,7,2) // Trace le triangle ABC tel que AC = 4 cm et BC = 7 cm (C aura l&#39;ordonnée la plus petite possible)</p>
</dd>
<dt><a href="#triangle2points2angles">triangle2points2angles()</a></dt>
<dd><p>t = triangle2points2angles(A,B,40,60) // Trace le triangle ABC tel que CAB = +40° et CBA = -60°
C = t.listePoints[2] // Récupère le 3e sommet dans la variable C
t = triangle2points2angles(A,B,40,60,2) // Trace le triangle ABC tel que CAB = -40° et CBA = 60°</p>
</dd>
<dt><a href="#triangle2points1angle1longueur">triangle2points1angle1longueur(A, B, a, l, n)</a></dt>
<dd></dd>
<dt><a href="#triangle2points1angle1longueurOppose">triangle2points1angle1longueurOppose(A, B, a, l, n)</a></dt>
<dd></dd>
<dt><a href="#NommePolygone">NommePolygone()</a></dt>
<dd><p>nommePolygone (p,&#39;ABCDE&#39;,0.5) nomme les sommets du polygone p. Les labels sont placés à une distance paramètrable en cm des sommets (0.5 par défaut)</p>
</dd>
<dt><a href="#deplaceLabel">deplaceLabel()</a></dt>
<dd><p>deplaceLabel(p1,&#39;AB&#39;,&#39;below&#39;) // Si il y a un point nommé &#39;A&#39; ou &#39;B&#39; dans le polygone son nom sera mis en dessous du point</p>
</dd>
<dt><a href="#aireTriangle">aireTriangle()</a></dt>
<dd><p>aireTriangle(p) retourne l&#39;aire du triangle si p est un triangle, false sinon.</p>
</dd>
<dt><a href="#Cercle">Cercle()</a></dt>
<dd><p>c = cercle(O,r) //Cercle de centre O et de rayon r</p>
</dd>
<dt><a href="#pointIntersectionLC">pointIntersectionLC(d, C, nom, n)</a></dt>
<dd><p>I = pointItersectionLC(d,c,&#39;I&#39;,1) // I est le premier point d&#39;intersection si il existe de la droite (d) et du cercle (c)</p>
</dd>
<dt><a href="#pointIntersectionCC">pointIntersectionCC()</a></dt>
<dd><p>M = pointIntersectionCC(c1,c2,&#39;M&#39;) // M est le point d&#39;intersection le plus haut des cercles c1 et c2
M = pointIntersectionCC(c1,c2,&#39;M&#39;,2) // M est le point d&#39;intersection le plus bas des cercles c1 et c2
La fonction ne renvoie rien si les cercles n&#39;ont pas de points d&#39;intersection</p>
</dd>
<dt><a href="#CercleCentrePoint">CercleCentrePoint()</a></dt>
<dd><p>c = cercleCentrePoint(O,A) //Cercle de centre O passant par A
 c = cercleCentrePoint(O,A,&#39;blue&#39;) //Cercle de centre O passant par A en bleu</p>
</dd>
<dt><a href="#Arc">Arc(M, Omega, angle, rayon, fill, color)</a></dt>
<dd></dd>
<dt><a href="#ArcPointPointAngle">ArcPointPointAngle(M, N, angle, rayon, fill, color)</a></dt>
<dd></dd>
<dt><a href="#traceCompas">traceCompas()</a></dt>
<dd><p>m = traceCompas(O, A, 20) trace un arc de cercle de centre O qui commence 10° avant A et finit 10° après.</p>
</dd>
<dt><a href="#translation">translation()</a></dt>
<dd><p>M = tion(O,v) //M est l&#39;image de O dans la translation de vecteur v
M = translation(O,v,&#39;M&#39;) //M est l&#39;image de O dans la translation de vecteur v et se nomme M
M = translation(O,v,&#39;M&#39;,&#39;below&#39;) //M est l&#39;image de O dans la translation de vecteur v, se nomme M et le nom est en dessous du point</p>
</dd>
<dt><a href="#translation2Points">translation2Points()</a></dt>
<dd><p>M = translation2Points(O,A,B) //M est l&#39;image de O dans la translation qui transforme A en B
M = translation2Points(O,A,B,&#39;M&#39;) //M est l&#39;image de O dans la translation qui transforme A en B et se nomme M
M = translation2Points(O,A,B,&#39;M&#39;,&#39;below&#39;) //M est l&#39;image de O dans la translation qui transforme A en B, se nomme M et le nom est en dessous du point</p>
</dd>
<dt><a href="#rotation">rotation()</a></dt>
<dd><p>M = rotation(A,O,angle) //M est l&#39;image de A dans la rotation de centre O et d&#39;angle angle
M = rotation(A,O,angle,&#39;M&#39;) //M est l&#39;image de A dans la rotation de centre O et d&#39;angle angle et se nomme M
M = rotation(A,O,angle,&#39;M&#39;,&#39;below&#39;) //M est l&#39;image de A dans la rotation de centre O et d&#39;angle angle, se nomme M et le nom est en dessous</p>
</dd>
<dt><a href="#homothetie">homothetie()</a></dt>
<dd><p>M = homothetie(A,O,k) //M est l&#39;image de A dans l&#39;homothétie de centre O et de rapport k
M = homothetie(A,O,k,&#39;M&#39;) //M est l&#39;image de A dans l&#39;homothétie de centre O et de rapport k et se nomme M
M = homothetie(A,O,k,&#39;M&#39;) //M est l&#39;image de A dans l&#39;homothétie de centre O et de rapport k, se nomme M et le nom est en dessous du point</p>
</dd>
<dt><a href="#symetrieAxiale">symetrieAxiale()</a></dt>
<dd><p>M = pointParSymetrieAxiale(A,d)// M est l&#39;image de A dans la symétrie axiale d&#39;axe d.
d est un objet de type Droite (son équation ax+by+c=0 renseignée)
A est un objet de type Point (ses coordonnées x et y renseignées)</p>
</dd>
<dt><a href="#projectionOrtho">projectionOrtho()</a></dt>
<dd><p>N = projectionOrtho(M,d,&#39;N&#39;,&#39;below left&#39;)</p>
</dd>
<dt><a href="#affiniteOrtho">affiniteOrtho()</a></dt>
<dd><p>N = affiniteOrtho(M,d,rapport,&#39;N&#39;,&#39;rgiht&#39;)</p>
</dd>
<dt><a href="#similitude">similitude(A, O, a, k, nom, positionLabel)</a></dt>
<dd></dd>
<dt><a href="#TranslationAnimee">TranslationAnimee()</a></dt>
<dd><p>translationAnimee(s,v) //Animation de la translation de vecteur v pour s
translationAnimee([a,b,c],v) //Animation de la translation de vecteur v pour les objets a, b et v</p>
</dd>
<dt><a href="#RotationAnimee">RotationAnimee()</a></dt>
<dd><p>rotationAnimee(s,O,a) //Animation de la rotation de centre O et d&#39;angle a pour s
rotationAnimee([a,b,c],O,a) //Animation de la rotation de centre O et d&#39;angle a pour les objets a, b et c</p>
</dd>
<dt><a href="#HomothetieAnimee">HomothetieAnimee()</a></dt>
<dd><p>homothetieAnimee(s,O,k) //Animation de la homothetie de centre O et de rapport k pour s
homothetieAnimee([a,b,c],O,k) //Animation de la homothetie de centre O et de rapport k pour les objets a, b et v</p>
</dd>
<dt><a href="#SymetrieAnimee">SymetrieAnimee()</a></dt>
<dd><p>symetrieAnimee(s,d) //Animation de la symetrie d&#39;axe (d) pour s
symetrieAnimee([a,b,c],d) //Animation de la symetrie d&#39;axe (d) pour les objets a, b et v</p>
</dd>
<dt><a href="#medianeTriangle">medianeTriangle(A, B, C, color)</a></dt>
<dd><p>Médiane issue de A relative à [BC]</p>
</dd>
<dt><a href="#centreGraviteTriangle">centreGraviteTriangle(A, B, C, color)</a></dt>
<dd><p>Centre de gravité du triangle ABC</p>
</dd>
<dt><a href="#hauteurTriangle">hauteurTriangle(A, B, C, color)</a></dt>
<dd><p>Hauteur issue de A relative à [BC]</p>
</dd>
<dt><a href="#orthoCentre">orthoCentre(A, B, C, color)</a></dt>
<dd><p>Orthocentre du triangle ABC</p>
</dd>
<dt><a href="#centreCercleCirconscrit">centreCercleCirconscrit(A, B, C, color)</a></dt>
<dd><p>Centre du cercle circonscrit au triangle ABC</p>
</dd>
<dt><a href="#codageAngleDroit">codageAngleDroit()</a></dt>
<dd><p>codageAngleDroit(A,O,B) //Fait un codage d&#39;angle droit de 3 mm pour l&#39;angle direct AOB
codageAngleDroit(A,O,B,.5) //Fait un codage d&#39;angle droit de 5 mm pour l&#39;angle direct AOB</p>
</dd>
<dt><a href="#AfficheLongueurSegment">AfficheLongueurSegment()</a></dt>
<dd><p>afficheLongueurSegment(A,B) // Note la longueur de [AB] au dessus si A est le point le plus à gauche sinon au dessous</p>
</dd>
<dt><a href="#TexteSurSegment">TexteSurSegment()</a></dt>
<dd><p>texteSurSegment(A,B) // Écrit un texte au milieu de [AB] au dessus si A est le point le plus à gauche sinon au dessous</p>
</dd>
<dt><a href="#afficheMesureAngle">afficheMesureAngle()</a></dt>
<dd><p>afficheMesureAngle(A,B,C) // Affiche la mesure de l&#39;angle ABC arrondie au degré près</p>
</dd>
<dt><a href="#AfficheCoteSegment">AfficheCoteSegment()</a></dt>
<dd><p>macote=afficheCoteSegment(s,&#39;x&#39;,-1,&#39;red&#39;,2) affiche une côte sur une flèche rouge d&#39;epaisseur 2 placée 1cm sous le segment s avec le texte &#39;x&#39; écrit en noir (par defaut) 0,5cm au-dessus (par defaut)</p>
</dd>
<dt><a href="#CodeSegment">CodeSegment()</a></dt>
<dd><p>codeSegment(A,B,&#39;×&#39;,&#39;blue&#39;) // Code le segment [AB] avec une croix bleue
Attention le premier argument ne peut pas être un segment</p>
</dd>
<dt><a href="#CodeSegments">CodeSegments()</a></dt>
<dd><p>codeSegments(&#39;×&#39;,&#39;blue&#39;,A,B, B,C, C,D) // Code les segments [AB], [BC] et [CD] avec une croix bleue
codeSegments(&#39;×&#39;,&#39;blue&#39;,[A,B,C,D]) // Code les segments [AB], [BC], [CD] et [DA] (attention, chemin fermé,pratique pour des polygones pas pour des lignes brisées)
codeSegments(&#39;×&#39;,&#39;blue&#39;,s1,s2,s3) // Code les segments s1, s2 et s3 avec une croix bleue
codeSegments(&#39;×&#39;,&#39;blue&#39;,p.listePoints) // Code tous les segments du polygone avec une croix bleue</p>
</dd>
<dt><a href="#CodeAngle">CodeAngle()</a></dt>
<dd><p>m=codeAngle(A,O,45,&#39;X&#39;,&#39;black&#39;,2,1,&#39;red&#39;,0.4) 
code un angle du point A dont le sommet est O et la mesure 45° (sens direct) avec une marque en X.
 la ligne est noire a une épaisseur de 2 une opacité de 100% et le remplissage à 40% d&#39;opacité est rouge.</p>
</dd>
<dt><a href="#Axes">Axes()</a></dt>
<dd><p>axes(xmin,ymin,xmax,ymax,thick,xstep,ystep,epaisseur) // Trace les axes des abscisses et des ordonnées</p>
</dd>
<dt><a href="#labelX">labelX()</a></dt>
<dd><p>labelX(xmin,xmax,step,color,pos,coeff) // Place des graduations</p>
</dd>
<dt><a href="#LabelY">LabelY()</a></dt>
<dd><p>labelY(ymin,ymax,step,color,pos,coeff) // Place des graduations</p>
</dd>
<dt><a href="#labelY">labelY()</a></dt>
<dd><p>labelY(ymin,ymax,step,color,pos,coeff) // Place des graduations</p>
</dd>
<dt><a href="#Grille">Grille()</a></dt>
<dd><p>grille(xmin,ymin,xmax,ymax,color,opacite,pas) // Trace les axes des abscisses et des ordinnées</p>
</dd>
<dt><a href="#grille">grille()</a></dt>
<dd><p>grille(xmin,ymin,xmax,ymax,color,opacite,pas) // Trace les axes des abscisses et des ordinnées</p>
</dd>
<dt><a href="#seyes">seyes(xmin, ymin, xmax, ymax)</a></dt>
<dd><p>Fais un quadrillage avec des grands carreaux.</p>
<p>Pour une sortie LaTeX, il faut penser à ajouter scale = .8</p>
</dd>
<dt><a href="#courbe">courbe()</a></dt>
<dd><p>courbe(f,xmin,xmax,color,epaisseur,repere,step) // Trace la courbe de f</p>
</dd>
<dt><a href="#cosineInterpolate">cosineInterpolate()</a></dt>
<dd></dd>
<dt><a href="#courbeInterpolee">courbeInterpolee(tableau, couleur, epaisseur, repere, xmin, xmax)</a></dt>
<dd></dd>
<dt><a href="#TexteParPoint">TexteParPoint()</a></dt>
<dd><p>texteParPoint(&#39;mon texte&#39;,A) // Écrit &#39;mon texte&#39; avec A au centre du texte
texteParPoint(&#39;mon texte&#39;,A,&#39;gauche&#39;) // Écrit &#39;mon texte&#39; à gauche de A (qui sera la fin du texte)
texteParPoint(&#39;mon texte&#39;,A,&#39;droite&#39;) // Écrit &#39;mon texte&#39; à droite de A (qui sera le début du texte)
texteParPoint(&#39;mon texte&#39;,A,45) // Écrit &#39;mon texte&#39; à centré sur A avec une rotation de 45°</p>
</dd>
<dt><a href="#texteParPosition">texteParPosition()</a></dt>
<dd><p>texteParPoint(&#39;mon texte&#39;,x,y) // Écrit &#39;mon texte&#39; avec le point de coordonnées (x,y) au centre du texte
texteParPoint(&#39;mon texte&#39;,x,y,&#39;gauche&#39;) // Écrit &#39;mon texte&#39; à gauche de le point de coordonnées (x,y) (qui sera la fin du texte)
texteParPoint(&#39;mon texte&#39;,x,y,&#39;droite&#39;) // Écrit &#39;mon texte&#39; à droite de le point de coordonnées (x,y) (qui sera le début du texte)
texteParPoint(&#39;mon texte&#39;,x,y,45) // Écrit &#39;mon texte&#39;  centré sur le point de coordonnées (x,y) avec une rotation de 45°</p>
</dd>
<dt><a href="#LatexParPoint">LatexParPoint()</a></dt>
<dd><p>texteParPoint(&#39;mon texte&#39;,A) // Écrit &#39;mon texte&#39; avec A au centre du texte
texteParPoint(&#39;mon texte&#39;,A,&#39;gauche&#39;) // Écrit &#39;mon texte&#39; à gauche de A (qui sera la fin du texte)
texteParPoint(&#39;mon texte&#39;,A,&#39;droite&#39;) // Écrit &#39;mon texte&#39; à droite de A (qui sera le début du texte)
texteParPoint(&#39;mon texte&#39;,A,45) // Écrit &#39;mon texte&#39; à centré sur A avec une rotation de 45°</p>
</dd>
<dt><a href="#longueur">longueur()</a></dt>
<dd><p>longueur(A,B) renvoie la distance de A à B</p>
</dd>
<dt><a href="#norme">norme()</a></dt>
<dd><p>norme(V) renvoie la norme du vecteur</p>
</dd>
<dt><a href="#angle">angle()</a></dt>
<dd><p>angle(A,O,B) renvoie l&#39;angle AOB en degré</p>
</dd>
<dt><a href="#angleOriente">angleOriente()</a></dt>
<dd><p>Retourne la valeur signée de l&#39;angle AOB en degré.</p>
</dd>
<dt><a href="#angleradian">angleradian()</a></dt>
<dd><p>angleradian(A,O,B) renvoie l&#39;angle AOB en radian</p>
</dd>
<dt><a href="#couleurAleatoire">couleurAleatoire()</a></dt>
<dd><p>couleurAleatoire() renvoie le code d&#39;une couleur au hasard</p>
</dd>
<dt><a href="#codeSvg">codeSvg()</a></dt>
<dd><p>codeSvg(segment(A,B),polygone(D,E,F),labelPoints(A,B))</p>
</dd>
<dt><a href="#codeTikz">codeTikz()</a></dt>
<dd><p>codeTikz(segment(A,B),polygone(D,E,F),labelPoints(A,B))</p>
</dd>
<dt><a href="#mathalea2d">mathalea2d()</a></dt>
<dd><p>mathalea2d(xmin,xmax,ymin,ymax,objets)</p>
</dd>
</dl>

<a name="Point"></a>

## Point()
A = point('A') //son nom
A = point(x,y) //ses coordonnées
A = point(x,y,'A') //ses coordonnées et son nom
A = point(x,y,'A',below') //ses coordonnées,son nom et la position de son label

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="TracePoint"></a>

## TracePoint()
tracePoint(A) // Place une croix à l'emplacement du point A
tracePoint(A,B,C,D) // Place une croix pour les différents points
tracePoint(A,B,C,D,'blue') // Place une croix pour les différents points

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="milieu"></a>

## milieu()
M = milieu(A,B) //M est le milieu de [AB]
M = milieu(A,B,'M') //M est le milieu [AB] et se nomme M
M = milieu(A,B,'M','below') //M est le milieu [AB], se nomme M et le nom est en dessous du point

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="pointSurSegment"></a>

## pointSurSegment()
M = pointSurSegment(A,B,l) //M est le point de [AB] à l cm de A
M = pointSurSegment(A,B,l,'M') //M est le point de [AB] à l cm de A et se nomme M
M = pointSurSegment(A,B,l,'M','below') //M est le point de [AB] à l cm de A, se nomme M et le nom est en dessous du point

M = pointSurSegment(A,B,'h','M') // M est un point au hasard sur [AB] (on peut écrire n'importe quel texte à la place de 'h')
M = pointSurSegment(A,B) // M est un point au hasard sur [AB]

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="pointSurCercle"></a>

## pointSurCercle(c, angle, nom, positionLabel)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| c | [<code>Cercle</code>](#Cercle) |  |  |
| angle | <code>number</code> |  |  |
| nom | <code>string</code> |  |  |
| positionLabel | <code>string</code> | <code>&quot;above&quot;</code> | M = pointSurCercle(c,'','M') // M est un point choisi au hasard sur le cercle c et se nomme M. N = pointSurCercle(c,90) // N est le point du cercle c situé à 90° par rapport à l'horizontale, donc au dessus du centre de c P = pointSurCercle(c,-90) // P est le point du cercle c situé à l'opposé du point N précédent. |

<a name="pointSurDroite"></a>

## pointSurDroite()
P=pointSurDroite(d,x) retourne un point sur la droite d dont l'abscisse est x. Si c'est impossible (droite verticale) alors ce sera le point dont l'ordonnée vaut x.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="pointIntersectionDD"></a>

## pointIntersectionDD()
M = pointIntersectionDD(d1,d2,'M','below') //M est le point d'intersection des droites (d1) et (d2)

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="LabelPoint"></a>

## LabelPoint()
labelPoint(A,B) pour nommer les points A et B
Le nombre d'arguments n'est pas limité

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="barycentre"></a>

## barycentre(p)
P = barycentre(p,'P','below') Crée le point P barycentre du polygone p, son nom 'P' sera placé sous le point si il est tracé et labelisé.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type |
| --- | --- |
| p | [<code>Polygone</code>](#Polygone) | 

<a name="Droite"></a>

## Droite()
d = droite(A,B) // La droite passant par A et B
d = droite(A,B,'(d)') // La droite passant par A et B se nommant (d)
d = droite(a,b,c,'(d)') // La droite définie par les coefficients de ax +by + c=0 (équation de la droite (a,b)!=(0,0))
d = droite(A,B,'(d)','blue') //La droite passant par A et B se nommant (d) et de couleur bleue

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="droiteParPointEtVecteur"></a>

## droiteParPointEtVecteur()
d = droiteParPointEtVecteur(A,v,'d1',red') //Droite passant par A, de vecteur directeur v et de couleur rouge

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="droiteParPointEtParallele"></a>

## droiteParPointEtParallele()
d = droiteParPointEtParallele(A,d,'d1',red') // Trace en rouge la parallèle à la droite (d) passant par A

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="droiteParPointEtPerpendiculaire"></a>

## droiteParPointEtPerpendiculaire()
d = droiteParPointEtPerpendiculaire(A,d,'d1',red') // Trace en rouge la perpendiculaire à la droite (d) passant par A

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="droiteHorizontaleParPoint"></a>

## droiteHorizontaleParPoint()
d = droiteHorizontaleParPoint(A,'d1',red') // Trace en rouge la droite horizontale passant par A

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="droiteVerticaleParPoint"></a>

## droiteVerticaleParPoint()
d = droiteVerticaleParPoint(A,'d1',red') // Trace en rouge la droite verticale passant par A

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="droiteParPointEtPente"></a>

## droiteParPointEtPente()
d = droiteParPointEtPente(A,p,'d1',red') //Droite passant par A, de pente p et de couleur rouge

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="mediatrice"></a>

## mediatrice()
d = mediatrice(A,B) // Médiatrice de [AB]
d = mediatrice(A,B,'d', 'blue') // Médiatrice de [AB] nommée (d) en bleu

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="CodageMediatrice"></a>

## CodageMediatrice()
m = codageMediatrice(A,B,'blue','×') // Ajoute le codage du milieu et de l'angle droit pour la médiatrice de [AB] en bleu

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="CodageMilieu"></a>

## CodageMilieu()
c=codageMilieu(A,B,'red','||',false) marque les deux moitiés du segment [AB] avec || en rouge, le milieu n'est pas tracé car dernier argument à false.
m=codageMilieu(C,D) marque l'emplacement du milieu de [CD] et marque avec X les deux moitiés.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="ConstructionMediatrice"></a>

## ConstructionMediatrice()
m = constructionMediatrice(A,B,false,'blue','×') // Trace et code la médiatrice en laissant apparent les traits de construction au compas

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="bissectrice"></a>

## bissectrice()
d = bissectrice(A,O,B) // Bissectrice de l'angle AOB
d = bissectrice(A,O,B,'blue') // Bissectrice de l'angle AOB en bleu

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="CodageBissectrice"></a>

## CodageBissectrice()
m = codagebissectrice(A,O,B) ajoute des arcs marqués de part et d'autres de la bissectrice mais ne trace pas celle-ci.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="ConstructionBissectrice"></a>

## ConstructionBissectrice()
m = constructionMediatrice(A,B,false,'blue','×') // Trace et code la médiatrice en laissant apparent les traits de construction au compas

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Polyline"></a>

## Polyline()
polyline(A,B,C,D,E) //Trace la ligne brisée ABCDE

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Vecteur"></a>

## Vecteur()
v = vecteur('V') // son nom
v = vecteur(x,y) // ses composantes
v = vecteur(A,B) // son origine et son extrémité (deux Points)
v = vecteur(x,y,'v') // son nom et ses composantes.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote et Rémi Angot  
<a name="Segment"></a>

## Segment()
s = segment(A,B) //Segment d'extrémités A et B
s = segment(A,B,'blue') //Segment d'extrémités A et B et de couleur bleue
s = segment(x1,y1,x2,y2) //Segment défini par les coordonnées des deux extrémités
s = segment(x1,y1,x2,y2,'blue') //Segment défini par les coordonnées des deux extrémités et de couleur bleue

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="segmentAvecExtremites"></a>

## segmentAvecExtremites()
s = segmentAvecExtremites(A,B) //Segment d'extrémités A et B
s = segmentAvecExtremites(A,B,'blue') //Segment d'extrémités A et B et de couleur bleue
s = segmentAvecExtremites(x1,y1,x2,y2) //Segment définit par les coordonnées des deux extrémités
s = segmentAvecExtremites(x1,y1,x2,y2,'blue') //Segment définit par les coordonnées des deux extrémités et de couleur bleue

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="demiDroite"></a>

## demiDroite()
s = demiDroite(A,B) //Demi-droite d'origine A passant par B
s = demiDroite(A,B,'blue') //Demi-droite d'origine A passant par B et de couleur bleue

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="demiDroiteAvecExtremite"></a>

## demiDroiteAvecExtremite()
s = DemiDroiteAvecExtremite(A,B) //Demi-droite d'origine A passant par B avec l'origine marquée
s = DemiDroiteAvecExtremite(A,B,'blue') //Demi-droite d'origine A passant par B et de couleur bleue avec l'origine marquée

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Polygone"></a>

## Polygone()
polygone(A,B,C,D,E) //Trace ABCDE
polygone([A,B,C,D],"blue") // Trace ABCD en bleu

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="polygoneRegulier"></a>

## polygoneRegulier()
polygoneRegulier(A,B,n) //Trace le polygone régulier direct à n côtés qui a pour côté [AB]

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="polygoneRegulierIndirect"></a>

## polygoneRegulierIndirect()
polygoneRegulierIndirect(A,B,n) //Trace le polygone régulier indirect à n côtés qui a pour côté [AB]

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="carre"></a>

## carre()
carre(A,B) //Trace le carré direct qui a pour côté [AB] et code les 4 angles droits et 4 côtés de même longueur
carre(A,B,'blue') //Trace en bleu le carré direct qui a pour côté [AB] et code les 4 angles droits et 4 côtés de même longueur

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="carreIndirect"></a>

## carreIndirect()
carreIndirect(A,B) //Trace le carré indirect qui a pour côté [AB]

**Kind**: global function  
<a name="polygoneRegulierParCentreEtRayon"></a>

## polygoneRegulierParCentreEtRayon()
polygoneRegulierParCentreEtRayon(O,r,n) //Trace le polygone régulier à n côtés et de rayon r

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="triangle2points2longueurs"></a>

## triangle2points2longueurs()
t = triangle2points2longueurs(A,B,4,7) // Trace le triangle ABC tel que AC = 4 cm et BC = 7 cm (par défaut C a l'ordonnée la plus grande possible)
C = t.listePoints[2] // Récupère le 3e sommet dans la variable C
t = triangle2points2longueurs(A,B,4,7,2) // Trace le triangle ABC tel que AC = 4 cm et BC = 7 cm (C aura l'ordonnée la plus petite possible)

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="triangle2points2angles"></a>

## triangle2points2angles()
t = triangle2points2angles(A,B,40,60) // Trace le triangle ABC tel que CAB = +40° et CBA = -60°
C = t.listePoints[2] // Récupère le 3e sommet dans la variable C
t = triangle2points2angles(A,B,40,60,2) // Trace le triangle ABC tel que CAB = -40° et CBA = 60°

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="triangle2points1angle1longueur"></a>

## triangle2points1angle1longueur(A, B, a, l, n)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| A | [<code>Point</code>](#Point) |  | Le sommet pour l'angle donné = première extrémité du segment de base du triangle |
| B | [<code>Point</code>](#Point) |  | L'autre extrémité du segment de base |
| a | <code>number</code> |  | l'angle au sommet A (angle compris entre 0 et 180 sinon il y est contraint) |
| l | <code>number</code> |  | la longueur du deuxième côté de l'angle |
| n | <code>number</code> | <code>1</code> | n=1 l'angle a est pris dans le sens direct, n différent de 1, l'angle a est pris dans le sens indirect. t = triangle2points1angle1longueur(A,B,40,6) // Trace le triangle ABC tel que CAB = 40° et AC=6 |

<a name="triangle2points1angle1longueurOppose"></a>

## triangle2points1angle1longueurOppose(A, B, a, l, n)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| A | [<code>Point</code>](#Point) |  | Le sommet pour l'angle donné = première extrémité du segment de base du triangle |
| B | [<code>Point</code>](#Point) |  | L'autre extrémité du segment de base |
| a | <code>number</code> |  | l'angle au sommet A (angle compris entre 0 et 180 sinon il y est contraint) |
| l | <code>number</code> |  | la longueur du côté opposé à l'angle |
| n | <code>number</code> | <code>1</code> | n=1 l'angle a est pris dans le sens direct et le point est le plus près de A n=2 l'angle est pris dans le sens indirect et le point est le plus près de A n=3 l'angle a est pris dans le sens direct et le point est le plus loin de A n=4 l'angle est pris dans le sens indirect et le point est le plus loin de A t = triangle2points1angle1longueurOppose(A,B,40,6) // Trace le triangle ABC tel que CAB = 40° et BC=6 Le point C est celui des deux points possible le plus près de A |

<a name="NommePolygone"></a>

## NommePolygone()
nommePolygone (p,'ABCDE',0.5) nomme les sommets du polygone p. Les labels sont placés à une distance paramètrable en cm des sommets (0.5 par défaut)

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="deplaceLabel"></a>

## deplaceLabel()
deplaceLabel(p1,'AB','below') // Si il y a un point nommé 'A' ou 'B' dans le polygone son nom sera mis en dessous du point

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="aireTriangle"></a>

## aireTriangle()
aireTriangle(p) retourne l'aire du triangle si p est un triangle, false sinon.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Cercle"></a>

## Cercle()
c = cercle(O,r) //Cercle de centre O et de rayon r

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="pointIntersectionLC"></a>

## pointIntersectionLC(d, C, nom, n)
I = pointItersectionLC(d,c,'I',1) // I est le premier point d'intersection si il existe de la droite (d) et du cercle (c)

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| d | [<code>Droite</code>](#Droite) |  | la droite qui intecepte (ou pas le cercle) |
| C | [<code>Cercle</code>](#Cercle) |  | le cercle |
| nom | <code>string</code> |  | le nom du point d'intersection |
| n | <code>entier</code> | <code>1</code> | 1 pour le premier point, 2 sinon. Si il n'y a qu'un seul point d'intesection, l'un ou l'autre renvoie ce point. |

<a name="pointIntersectionCC"></a>

## pointIntersectionCC()
M = pointIntersectionCC(c1,c2,'M') // M est le point d'intersection le plus haut des cercles c1 et c2
M = pointIntersectionCC(c1,c2,'M',2) // M est le point d'intersection le plus bas des cercles c1 et c2
La fonction ne renvoie rien si les cercles n'ont pas de points d'intersection

**Kind**: global function  
**Auteur**: Rémi Angot  
**Source**: https://stackoverflow.com/questions/12219802/a-javascript-function-that-returns-the-x-y-points-of-intersection-between-two-ci  
<a name="CercleCentrePoint"></a>

## CercleCentrePoint()
c = cercleCentrePoint(O,A) //Cercle de centre O passant par A
 c = cercleCentrePoint(O,A,'blue') //Cercle de centre O passant par A en bleu

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Arc"></a>

## Arc(M, Omega, angle, rayon, fill, color)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| M | <code>object</code> |  | point de départ de l'arc |
| Omega | <code>object</code> |  | centre de l'arc |
| angle | <code>number</code> |  | compris entre -360 et 360 valeur négative = sens indirect |
| rayon | <code>boolean</code> | <code>false</code> | booléen si true, les rayons délimitant l'arc sont ajoutés |
| fill | <code>boolean</code> | <code>none</code> |  |
| color | <code>string</code> | <code>&quot;black&quot;</code> |  |

<a name="ArcPointPointAngle"></a>

## ArcPointPointAngle(M, N, angle, rayon, fill, color)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| M | [<code>Point</code>](#Point) |  | //première extrémité de l'arc |
| N | [<code>Point</code>](#Point) |  | //deuxième extrémité de l'arc |
| angle | <code>number</code> |  | //angle au centre de l'arc compris entre -360 et +360 ! |
| rayon | <code>boolean</code> | <code>false</code> | //si true, l'arc est fermé par deux rayons aux extrémités |
| fill | <code>string</code> | <code>&quot;none&quot;</code> | //couleur de remplissage (par défaut 'none'= sans remplissage) |
| color | <code>string</code> | <code>&quot;black&quot;</code> | //couleur de l'arc |

<a name="traceCompas"></a>

## traceCompas()
m = traceCompas(O, A, 20) trace un arc de cercle de centre O qui commence 10° avant A et finit 10° après.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="translation"></a>

## translation()
M = tion(O,v) //M est l'image de O dans la translation de vecteur v
M = translation(O,v,'M') //M est l'image de O dans la translation de vecteur v et se nomme M
M = translation(O,v,'M','below') //M est l'image de O dans la translation de vecteur v, se nomme M et le nom est en dessous du point

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="translation2Points"></a>

## translation2Points()
M = translation2Points(O,A,B) //M est l'image de O dans la translation qui transforme A en B
M = translation2Points(O,A,B,'M') //M est l'image de O dans la translation qui transforme A en B et se nomme M
M = translation2Points(O,A,B,'M','below') //M est l'image de O dans la translation qui transforme A en B, se nomme M et le nom est en dessous du point

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="rotation"></a>

## rotation()
M = rotation(A,O,angle) //M est l'image de A dans la rotation de centre O et d'angle angle
M = rotation(A,O,angle,'M') //M est l'image de A dans la rotation de centre O et d'angle angle et se nomme M
M = rotation(A,O,angle,'M','below') //M est l'image de A dans la rotation de centre O et d'angle angle, se nomme M et le nom est en dessous

**Kind**: global function  
**Auteur**: Rémi Angot et Jean-Claude Lhote  
<a name="homothetie"></a>

## homothetie()
M = homothetie(A,O,k) //M est l'image de A dans l'homothétie de centre O et de rapport k
M = homothetie(A,O,k,'M') //M est l'image de A dans l'homothétie de centre O et de rapport k et se nomme M
M = homothetie(A,O,k,'M') //M est l'image de A dans l'homothétie de centre O et de rapport k, se nomme M et le nom est en dessous du point

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="symetrieAxiale"></a>

## symetrieAxiale()
M = pointParSymetrieAxiale(A,d)// M est l'image de A dans la symétrie axiale d'axe d.
d est un objet de type Droite (son équation ax+by+c=0 renseignée)
A est un objet de type Point (ses coordonnées x et y renseignées)

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="projectionOrtho"></a>

## projectionOrtho()
N = projectionOrtho(M,d,'N','below left')

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="affiniteOrtho"></a>

## affiniteOrtho()
N = affiniteOrtho(M,d,rapport,'N','rgiht')

**Kind**: global function  
**Auteur**: = Jean-Claude Lhote  
<a name="similitude"></a>

## similitude(A, O, a, k, nom, positionLabel)
**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| A | [<code>Point</code>](#Point) |  | // Le point dont on veut l'image |
| O | [<code>Point</code>](#Point) |  | // Le centre de la similitude |
| a | <code>number</code> |  | // L'angle de la rotation |
| k | <code>number</code> |  | // le rapport de l'homothétie |
| nom | <code>string</code> | <code>&quot; &quot;</code> |  |
| positionLabel | <code>string</code> | <code>&quot;above&quot;</code> | M = similitude(B,O,30,0.7,'M') // Le point M est l'image de B dans la similitude de centre O d'angle 30° et de rapport 0.7 |

<a name="TranslationAnimee"></a>

## TranslationAnimee()
translationAnimee(s,v) //Animation de la translation de vecteur v pour s
translationAnimee([a,b,c],v) //Animation de la translation de vecteur v pour les objets a, b et v

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="RotationAnimee"></a>

## RotationAnimee()
rotationAnimee(s,O,a) //Animation de la rotation de centre O et d'angle a pour s
rotationAnimee([a,b,c],O,a) //Animation de la rotation de centre O et d'angle a pour les objets a, b et c

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="HomothetieAnimee"></a>

## HomothetieAnimee()
homothetieAnimee(s,O,k) //Animation de la homothetie de centre O et de rapport k pour s
homothetieAnimee([a,b,c],O,k) //Animation de la homothetie de centre O et de rapport k pour les objets a, b et v

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="SymetrieAnimee"></a>

## SymetrieAnimee()
symetrieAnimee(s,d) //Animation de la symetrie d'axe (d) pour s
symetrieAnimee([a,b,c],d) //Animation de la symetrie d'axe (d) pour les objets a, b et v

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="medianeTriangle"></a>

## medianeTriangle(A, B, C, color)
Médiane issue de A relative à [BC]

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Default |
| --- | --- | --- |
| A | [<code>Point</code>](#Point) |  | 
| B | [<code>Point</code>](#Point) |  | 
| C | [<code>Point</code>](#Point) |  | 
| color | <code>string</code> | <code>&quot;black&quot;</code> | 

<a name="centreGraviteTriangle"></a>

## centreGraviteTriangle(A, B, C, color)
Centre de gravité du triangle ABC

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type |
| --- | --- |
| A | [<code>Point</code>](#Point) | 
| B | [<code>Point</code>](#Point) | 
| C | [<code>Point</code>](#Point) | 
| color | <code>string</code> | 

<a name="hauteurTriangle"></a>

## hauteurTriangle(A, B, C, color)
Hauteur issue de A relative à [BC]

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type | Default |
| --- | --- | --- |
| A | [<code>Point</code>](#Point) |  | 
| B | [<code>Point</code>](#Point) |  | 
| C | [<code>Point</code>](#Point) |  | 
| color | <code>string</code> | <code>&quot;black&quot;</code> | 

<a name="orthoCentre"></a>

## orthoCentre(A, B, C, color)
Orthocentre du triangle ABC

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type |
| --- | --- |
| A | [<code>Point</code>](#Point) | 
| B | [<code>Point</code>](#Point) | 
| C | [<code>Point</code>](#Point) | 
| color | <code>string</code> | 

<a name="centreCercleCirconscrit"></a>

## centreCercleCirconscrit(A, B, C, color)
Centre du cercle circonscrit au triangle ABC

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  

| Param | Type |
| --- | --- |
| A | [<code>Point</code>](#Point) | 
| B | [<code>Point</code>](#Point) | 
| C | [<code>Point</code>](#Point) | 
| color | <code>string</code> | 

<a name="codageAngleDroit"></a>

## codageAngleDroit()
codageAngleDroit(A,O,B) //Fait un codage d'angle droit de 3 mm pour l'angle direct AOB
codageAngleDroit(A,O,B,.5) //Fait un codage d'angle droit de 5 mm pour l'angle direct AOB

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="AfficheLongueurSegment"></a>

## AfficheLongueurSegment()
afficheLongueurSegment(A,B) // Note la longueur de [AB] au dessus si A est le point le plus à gauche sinon au dessous

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="TexteSurSegment"></a>

## TexteSurSegment()
texteSurSegment(A,B) // Écrit un texte au milieu de [AB] au dessus si A est le point le plus à gauche sinon au dessous

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="afficheMesureAngle"></a>

## afficheMesureAngle()
afficheMesureAngle(A,B,C) // Affiche la mesure de l'angle ABC arrondie au degré près

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="AfficheCoteSegment"></a>

## AfficheCoteSegment()
macote=afficheCoteSegment(s,'x',-1,'red',2) affiche une côte sur une flèche rouge d'epaisseur 2 placée 1cm sous le segment s avec le texte 'x' écrit en noir (par defaut) 0,5cm au-dessus (par defaut)

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="CodeSegment"></a>

## CodeSegment()
codeSegment(A,B,'×','blue') // Code le segment [AB] avec une croix bleue
Attention le premier argument ne peut pas être un segment

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="CodeSegments"></a>

## CodeSegments()
codeSegments('×','blue',A,B, B,C, C,D) // Code les segments [AB], [BC] et [CD] avec une croix bleue
codeSegments('×','blue',[A,B,C,D]) // Code les segments [AB], [BC], [CD] et [DA] (attention, chemin fermé,pratique pour des polygones pas pour des lignes brisées)
codeSegments('×','blue',s1,s2,s3) // Code les segments s1, s2 et s3 avec une croix bleue
codeSegments('×','blue',p.listePoints) // Code tous les segments du polygone avec une croix bleue

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="CodeAngle"></a>

## CodeAngle()
m=codeAngle(A,O,45,'X','black',2,1,'red',0.4) 
code un angle du point A dont le sommet est O et la mesure 45° (sens direct) avec une marque en X.
 la ligne est noire a une épaisseur de 2 une opacité de 100% et le remplissage à 40% d'opacité est rouge.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="Axes"></a>

## Axes()
axes(xmin,ymin,xmax,ymax,thick,xstep,ystep,epaisseur) // Trace les axes des abscisses et des ordonnées

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="labelX"></a>

## labelX()
labelX(xmin,xmax,step,color,pos,coeff) // Place des graduations

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="LabelY"></a>

## LabelY()
labelY(ymin,ymax,step,color,pos,coeff) // Place des graduations

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="labelY"></a>

## labelY()
labelY(ymin,ymax,step,color,pos,coeff) // Place des graduations

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="Grille"></a>

## Grille()
grille(xmin,ymin,xmax,ymax,color,opacite,pas) // Trace les axes des abscisses et des ordinnées

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="grille"></a>

## grille()
grille(xmin,ymin,xmax,ymax,color,opacite,pas) // Trace les axes des abscisses et des ordinnées

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="seyes"></a>

## seyes(xmin, ymin, xmax, ymax)
Fais un quadrillage avec des grands carreaux.

Pour une sortie LaTeX, il faut penser à ajouter scale = .8

**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Type |
| --- | --- |
| xmin | <code>integer</code> | 
| ymin | <code>integer</code> | 
| xmax | <code>integer</code> | 
| ymax | <code>integer</code> | 

<a name="courbe"></a>

## courbe()
courbe(f,xmin,xmax,color,epaisseur,repere,step) // Trace la courbe de f

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="cosineInterpolate"></a>

## cosineInterpolate()
**Kind**: global function  
**Source**: : https://gist.github.com/ericelliott/80905b159e1f3b28634ce0a690682957  
<a name="courbeInterpolee"></a>

## courbeInterpolee(tableau, couleur, epaisseur, repere, xmin, xmax)
**Kind**: global function  
**Auteur**: Rémi Angot  

| Param | Type | Description |
| --- | --- | --- |
| tableau | <code>array</code> | de coordonnées [x,y] |
| couleur | <code>string</code> |  |
| epaisseur | <code>number</code> |  |
| repere | <code>objet</code> | (ou tableau [xscale,yscale]) |
| xmin | <code>number</code> |  |
| xmax | <code>number</code> |  |

<a name="TexteParPoint"></a>

## TexteParPoint()
texteParPoint('mon texte',A) // Écrit 'mon texte' avec A au centre du texte
texteParPoint('mon texte',A,'gauche') // Écrit 'mon texte' à gauche de A (qui sera la fin du texte)
texteParPoint('mon texte',A,'droite') // Écrit 'mon texte' à droite de A (qui sera le début du texte)
texteParPoint('mon texte',A,45) // Écrit 'mon texte' à centré sur A avec une rotation de 45°

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="texteParPosition"></a>

## texteParPosition()
texteParPoint('mon texte',x,y) // Écrit 'mon texte' avec le point de coordonnées (x,y) au centre du texte
texteParPoint('mon texte',x,y,'gauche') // Écrit 'mon texte' à gauche de le point de coordonnées (x,y) (qui sera la fin du texte)
texteParPoint('mon texte',x,y,'droite') // Écrit 'mon texte' à droite de le point de coordonnées (x,y) (qui sera le début du texte)
texteParPoint('mon texte',x,y,45) // Écrit 'mon texte'  centré sur le point de coordonnées (x,y) avec une rotation de 45°

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="LatexParPoint"></a>

## LatexParPoint()
texteParPoint('mon texte',A) // Écrit 'mon texte' avec A au centre du texte
texteParPoint('mon texte',A,'gauche') // Écrit 'mon texte' à gauche de A (qui sera la fin du texte)
texteParPoint('mon texte',A,'droite') // Écrit 'mon texte' à droite de A (qui sera le début du texte)
texteParPoint('mon texte',A,45) // Écrit 'mon texte' à centré sur A avec une rotation de 45°

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="longueur"></a>

## longueur()
longueur(A,B) renvoie la distance de A à B

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="norme"></a>

## norme()
norme(V) renvoie la norme du vecteur

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="angle"></a>

## angle()
angle(A,O,B) renvoie l'angle AOB en degré

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="angleOriente"></a>

## angleOriente()
Retourne la valeur signée de l'angle AOB en degré.

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="angleradian"></a>

## angleradian()
angleradian(A,O,B) renvoie l'angle AOB en radian

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="couleurAleatoire"></a>

## couleurAleatoire()
couleurAleatoire() renvoie le code d'une couleur au hasard

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="codeSvg"></a>

## codeSvg()
codeSvg(segment(A,B),polygone(D,E,F),labelPoints(A,B))

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="codeTikz"></a>

## codeTikz()
codeTikz(segment(A,B),polygone(D,E,F),labelPoints(A,B))

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="mathalea2d"></a>

## mathalea2d()
mathalea2d(xmin,xmax,ymin,ymax,objets)

**Kind**: global function  
**Auteur**: Rémi Angot  
