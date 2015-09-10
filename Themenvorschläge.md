## Einführende Themen

* Erklärung von Typsignaturen & Currying
* Basic IO, Kommandozeile, Stringbearbeitung
* Monaden aus mehreren Blickwinkeln erklärt
* Vorstellung von verschiedenen grundlegenden Monaden anhand von
  Beispielen
* Einfaches Parsing mit Parsec ([@iblech][iblech])
* JSON mit Aeson ([@timjb][timjb])
* Testen mit QuickCheck ([@timjb][timjb])
* [MemoTrie](https://hackage.haskell.org/package/MemoTrie)

## Fortgeschrittene Themen

* Monadentransformatoren
* Arrows
* Applicative
* FRP anhand von $Bibliothek
* Kombinatoren an verschiedenen Beispielen
* Eigene Monaden/Monoide bauen und die Einhaltung der Gesetze überprüfen
* Logikprogrammierung
* Der Aufbau von GHC (Überblick)
* Paketverwaltung mit Nix
* GUIprogrammierung
* Grafikprogrammierung
* Was sind abhängige Typen und wofür sind sie gut? (Mit Beispielen in Idris und/oder Agda) ([@timjb][timjb])
* Wofür kann man existentielle Typen einsetzen? (erklärt anhand der Implementierung von optparse-applicative) ([@timjb][timjb])
* Stream-orientierte Programmierung mit "pipes" ([@timjb][timjb])
* Lenses: Getter und Setter in Haskell ([@timjb][timjb])
* Webprogrammierung auf dem Client mit GHCJS ([@timjb][timjb])
* Liquid Haskell ([@timjb][timjb])
* Netzwerkprogrammierung
* Threading/Concurrency
* Yoneda / Coyoneda ([@iblech][iblech])
* Zipper
* Abgefahrene Programmierung auf Typebene nach Oleg ([@iblech][iblech])
* hlint, pointfree, ...
* Komonaden. Zum Beispiel für Spreadsheets. https://www.youtube.com/watch?v=F7F-BzOB670 ([@iblech][iblech])

## Vorstellen bekannter Haskell-Projekte

* Webframeworks
  * Servant (evtl. [@lukasepple][lukasepple])
  * Yesod ([@timjb][timjb])
  * Snap
  * Happstack
  * Blaze-Html, Clay, Fay, ... ([Haskell for Web Developers](http://www.stephendiehl.com/posts/haskell_web.html)) ([@maximilianhuber][maximilianhuber])
* [git-annex](https://github.com/joeyh/git-annex)
* xmonad
* [HaLVM](https://github.com/GaloisInc/HaLVM)
* [record](http://nikita-volkov.github.io/record/) von Nikita Volkov

## Codereadings

* Man kann sehr viel aus dem Quelltext von [Vinyl](https://github.com/VinylRecords/Vinyl) lernen
* [@timjb][timjb] kann erklären, wie er in [diagrams-rubiks-cube](https://github.com/timjb/diagrams-rubiks-cube) Lens benutzt hat, um frickeligen und fehlerhaften Code zu vermeiden
* [Reroute](https://github.com/agrafix/reroute): GADTs, DataKinds, TypeFamilies und dynamische Typisierung in Haskell

## Theoretischere Themen

* FRP und Ansätze ([@lukasepple][lukasepple] auch konkret an frpnow)
* Kategorien & Hask ([@iblech][iblech])
* Formale Semantiken erklärt (Wie in “Tackling the Awkward Squad”)
* Theoreme beweisen mit Coq ([@timjb][timjb])
* Funktionale Datenstrukturen ([@timjb][timjb])
* Tutorial: Wie implementiere ich einen Typchecker / eine (abhängig) typisierte funktionale Programmiersprache? ([@timjb][timjb]) **Unbedingt, ja! --Ingo.**
* Theoreme für lau ([@timjb][timjb]) **Das ist ein sehr wichtiges Thema. Unbedingt! --Ingo.**
* [Polynomial functors constrained by regular expressions](https://byorgey.wordpress.com/2015/04/14/polynomial-functors-constrained-by-regular-expressions/) ([@iblech][iblech])
* Fast and Loose Reasoning is Morally Correct ([@iblech][iblech])
* [The Algebra of Algebraic Data Types](http://chris-taylor.github.io/blog/2013/02/10/the-algebra-of-algebraic-data-types/)

## Nicht FP oder Haskell

* Wie funktionieren Brettspiel-AIs? Ich fände es cool, gemeinsam eine Schach-AI zu sezieren. (Ich will irgendwann mal eine gute AI für [Halma](http://de.wikipedia.org/wiki/Halma) entwickeln. Gut definiere ich als "schlägt mich in >= 50% aller Spiele". [@MatthiasHu][MatthiasHu] hat schon eine erste naive AI für [meine Halma-Implementation in Haskell](https://github.com/timjb/halma) geschrieben. Vielleicht finden sich ja weitere Mitstreiter?) -- [@timjb][timjb]
* Automatic Differentiation

## Lisp
* Scheme
* Common Lisp (als Rückblick auf das verlassene Schiff) ([@lukasepple][lukasepple])
* Lisp-Geschichte und -Philosphien ([@lukasepple][lukasepple])

## Kurzvorträge (5-10min)

* eigene Haskell-Projekte
  * [@maximilianhuber][maximilianhuber]: [maximilian-huber.de](https://github.com/maximilianhuber/maximilian-huber.de)
  * [@maximilianhuber][maximilianhuber]: [mySortMaildir](https://github.com/maximilianhuber/mySortMaildir)
  * [@maximilianhuber][maximilianhuber] und [@hackenbergstefan][hackenbergstefan]: [GalFld](https://github.com/maximilianhuber/softwareProjekt)
  * [@timjb][timjb]: [quantities](https://github.com/timjb/quantities) (Idris)
  * ...
* Vim-Plugins für Haskell ([@maximilianhuber][maximilianhuber])
* haddock
  * hoogle
* Neue Features in GHC

## Allgemein

* Live programmieren?
* Gemeinsames diskutieren von Büchern wie in einer Reading-Group? (Zum Beispiel HoTT)
* Code Review (in kleinen Gruppen)?
* Quelltextlesung? in großem oder kleinem Rahmen

[timjb]: https://github.com/timjb
[iblech]: https://github.com/iblech
[lukasepple]: https://github.com/lukasepple
[MatthiasHu]: https://github.com/MatthiasHu
[maximilianhuber]: https://github.com/maximilianhuber
[hackenbergstefan]: https://github.com/hackenbergstefan