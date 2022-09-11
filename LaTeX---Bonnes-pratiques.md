# Conseils pour améliorer et uniformiser le code LaTeX

## Les nombres et unités avec le paquage Siunitx

Voir [https://la-bibliotex.fr/2019/02/03/ecrire-les-nombres-et-les-unites-avec-latex/](https://la-bibliotex.fr/2019/02/03/ecrire-les-nombres-et-les-unites-avec-latex/) pour plus de détails.

Exemples de commandes en mode mathématiques

```latex
 \num{3.2} // 3,2
 \num{3,2} // 3,2
 \num{123456} // 123 456
 \ang{3,7} // 3,7°
 \SI{1}{\percent} // 1 %
```

Remarques : `\num`, `\ang` et `\SI` ne sont pas reconnus par KaTeX. Si on veut les utiliser il faut prévoir leurs remplaçants en sortie web.

## Les espaces

Afin de respecter une règle typographique de base, penser à insérer des espaces insécables avant les deux points, les points virgules, les points d'exclamation et d'interrogation.

```latex
Des exemples d'espaces insécables bien gérés~:
\begin{itemize}
  \item une liste de deux lignes~;
  \item dont voici la deuxième~!
\end{itemize}
Ne se sent-on pas mieux comme cela~?
```

## Mélange texte et mathématiques

Ce qui est mathématique, doit rester mathématique. Pour que les espaces soient corrects avec les opérateurs et les phrases du style "Aire=...", il faudrait écrire `$\text{Aire}=$`.