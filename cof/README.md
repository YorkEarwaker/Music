# Circle of fifths cof

Music theory, 

See also
* LaTex <todo: consider, sort out coding practice latex sub project and link here>

## Notes

Objectives
* Trying to make sense of the circle of fifths.

## Status
TODO
* <todo: consider, diagrams of the en harmonic equivalents and key signatures to determine double sharps or flats when the enharmonic with fewer accidentals would be preferred; B/C flat,g sharp/a flat, F sharp/G flat, d sharp/e flat, D flat/C sharp, b flat/a sharp, >
* <todo: consider, analysis in first instance of pallel keys which start on the same tone, but don't share the same key signature, how do these relate the the cof >
* <todo: consider, LaTex for diagrams; music, mathematics, >
* <todo: consider, fill out grid so that each grid square has two enharmonic equivalent notes? double sharps? double flats? each grid square has two notes, which would be difficult to score but inteesting nontheless, for completeness, relation to geometry? other mathematical concepts? >
* <todo: consider, scales, in geometric form, >
* <todo: consider, chords in geometric form, >
* <todo: consider, score in regard to tensor, time as coordinate system in 3d space, each voice as a path through 3d shape, cummulative paths through a 'block', and as cloased manifold, >

DONE
* <done: consider, intent to commit>
* <done: consider, dal segno on line of fifths either end,  >

## Output - 
Various diagrams tbd.

### Line of fifths
Circle of fifths as a horizontal line.
* This rendering along the horrizontal allows for `a flat` and `a sharp` keys to be made explicit, five o'clock and seven o'clock positions respectively
* The keys of `a flat` and `a sharp` are usually not shown on the circle of fifths diagrams due to real estate issues for inner ring minor keys
* The circle of fifths can be seen as two semi circles which are slightly extended at the lower part, that is two half circles with an additional thirty degrees added to the bottom that overlap at the bottom of each facing half and a bit
* The clutter of the overlap at the bottom is the overlap of the 5th 6th and 7th o'clock postions the sharp key signatures 5, 6, 7 clockwise (left to right below) and flat key signatures 7, 6, 5 anti clockwise (right to left below)

|                   |       |    |    |    |    |       |       |       |    |    |    |    |
| :---------------- | :-    | :- | :- | :- | :- | :-    | :-    | :-    |:-  | :- | :- | :- |
| Outer ring major  | C     | G  | D  | A  | E  | B/C♭  | F♯/G♭ | C♯/D♭ | A♭ | E♭ | B♭ | F  |
| Inner ring minor  | a     | e  | b  | f♯ | c♯ | g♯/a♭ | d♯/e♭ | a♯/b♭ | f  | c  | g  | d  |
| shap/flat number  | 0♯/0♭ | 1♯ | 2♯ | 3♯ | 4♯ | 5♯/7♭ | 6♯/6♭ | 7♯/5♭ | 4♭ | 3♭ | 2♭ | 1♭ |
| natural number    | 7♮    | 6♮ | 5♮ | 4♮ | 3♮ | 2♮/0♮ | 1♮/1♮ | 0♮/2♮ | 3♮ | 4♮ | 5♮ | 6♮ |
| Clock position    | 12    | 1  | 2  | 3  | 4  | 5     | 6     | 7     | 8  | 9  | 10 | 11 |

```
| C     | G  | D  | A  | E  | B/C♭  | F♯/G♭ | C♯/D♭ | A♭ | E♭ | B♭ | F  |
------------------------------------------------------------------------- <-- The line, of the line of fifths
| a     | e  | b  | f♯ | c♯ | g♯/a♭ | d♯/e♭ | a♯/b♭ | f  | c  | g  | d  |
```

The line of fifths as cylinder
* Consider a hollow cylinder cut in half along its vertical height access and laid out flat
* The Segno mark at each end of the line of fifths is the cut line and is the same Segno instance
* So as a geometric  plain the line of fifths is continous along it horizontal axis
* That is moving from the far left side C major a minor to the far right side F major d minor and visa versa
* That is moving off the far edge at either end arrives at the opposite far end 
```
The cut line
|                                                                       |
v                                                                       V
§                                                                       §
| C     | G  | D  | A  | E  | B/C♭  | F♯/G♭ | C♯/D♭ | A♭ | E♭ | B♭ | F  |
| a     | e  | b  | f♯ | c♯ | g♯/a♭ | d♯/e♭ | a♯/b♭ | f  | c  | g  | d  |
| 0♯/0♭ | 1♯ | 2♯ | 3♯ | 4♯ | 5♯/7♭ | 6♯/6♭ | 7♯/5♭ | 4♭ | 3♭ | 2♭ | 1♭ |
| 7♮    | 6♮ | 5♮ | 4♮ | 3♮ | 2♮/0♮ | 1♮/1♮ | 0♮/2♮ | 3♮ | 4♮ | 5♮ | 6♮ |
| 12    | 1  | 2  | 3  | 4  | 5     | 6     | 7     | 8  | 9  | 10 | 11 |
```

|        |    |    |    |    |       |       |       |    |    |    |        |
| :-     | :- | :- | :- | :- | :-    | :-    | :-    |:-  | :- | :- | :-     |
| C      | G  | D  | A  | E  | B/C♭  | F♯/G♭ | C♯/D♭ | A♭ | E♭ | B♭ | F      |
| a      | e  | b  | f♯ | c♯ | g♯/a♭ | d♯/e♭ | a♯/b♭ | f  | c  | g  | d      |
| §      |    |    |    |    |       |       |       |    |    |    | D.S. > |
| < D.S. |    |    |    |    |       |       |       |    |    |    | §      |

The line of fifths as torus
* Vertical edges joined, cylinder viewed as container tank
* Horizontal edges joined, cylinder viewed as straw
* When both horizontal edges and vertical edges are joined the line of fifths becomes the torus of fifths 
* With the major keys on the outer torus doughnut curve
* With the minor keys on the inner torus doughnut curve
```
Cylinder viewed as container tank
                                                                             Vertical edges joined
|                                                                            |
V                                                                            V  
| C      | G  | D  | A  | E  | B/C♭  | F♯/G♭ | C♯/D♭ | A♭ | E♭ | B♭ | F      |
| a      | e  | b  | f♯ | c♯ | g♯/a♭ | d♯/e♭ | a♯/b♭ | f  | c  | g  | d      |

Cylinder viewed as straw
                                                                             Horizontal edges joined 
                                                                              <-- 
| C      | G  | D  | A  | E  | B/C♭  | F♯/G♭ | C♯/D♭ | A♭ | E♭ | B♭ | F      |
| a      | e  | b  | f♯ | c♯ | g♯/a♭ | d♯/e♭ | a♯/b♭ | f  | c  | g  | d      |
                                                                              <--
```

Intervals
* Read left to right perfect fifths read right to left perfect fourths
* So the circle of fifths clockwise is also the circle of fourths anti clockwise

Shared pitch - single note
* Enharmonic equivalents share the same pitch
* The same single pitch wavelenth
* P/Q rows = shared pitch, enharmonic equivalent
* `B/C♭` = `B major` is the enharmonic equivalent of `C flat major`

Relative keys - set of notes accidentals
* Relative keys share the same key signature
* The same set of seven notes offset by three semitones a minor third, the scale of `a minor` starts three semitones below `C major`
* Outer ring major (ormjr) over inner ring minor (irmin) columns, ormjr/irmin = relative keys
* `C major` is the relative key to `a minor` and visa versa
* `B major` is the relative key to `g sharp minor` and visa versa 

## Geometry and mathematics
Discussion of circles and lines, two dimentional geometry
* <todo: consider, use LaTeX diagramming, >
* <todo: consider, three dimentional geometry, riemmannian geometry, tensors, for cof but also for additional related concepts, consider geodesics of musical lines for a particular voice, >

Halves of circle of fifths, accounting for clutter a bottom of cof, overlap of $60^\circ$ at lower part of cof
* $180^\circ$ + $30^\circ$ = seven arcs of $30^\circ$ = $210^\circ$

Geometric shapes - transformations between them, grids, arcs, diagrams, pictures, 
* torus, 3d
* cylinder, 3d 
* plain, 2d
* circle, 2d 
* line, 1d
* point, 0d, consider multiple coordinates x y z in 3d space, 4d space time, 

Dimentionality - how is this relevant? consider information sets, moving beyond cof to scoring and complex data sets reprsenting specific physics of sound
* scalar 0d, vector 1d, matrix 2d, tensor 3d+
* e.g. 12 tone music matrix, how does this relate to cof?dimentionalisty of a point

Point function? - how is this relevant? the transformations? 
* point function, scalar point fuction, vector point function, gradient of a scalar point function, divergence of a vector point functoin, curl of a vector point function

Chords - in relation to cof, in relation to cof geometry, a manifold?, in relation to dimentionality?
* dyad, 2 notes, rootless? 
* triad, 3 notes
* tetrad, 4 notes, seventh chords
* pentrad, 5 notes
* hexad, 6 notes
* heptad, 7 notes
* octad, 8 notes
* ... others to consider?

## References

Terms
* Circle of fifths, 
* Accidental, 
* Intervals [WP](https://en.wikipedia.org/wiki/Interval_(music)), smallest interval is a semitone
* Flat [WP](https://en.wikipedia.org/wiki/Flat_(music)), ♭
* Natural [WP](https://en.wikipedia.org/wiki/Natural_(music)), ♮
* Sharp [WP](https://en.wikipedia.org/wiki/Sharp_(music)), ♯
* Musical symbols unicode [WP](https://en.wikipedia.org/wiki/Musical_Symbols_(Unicode_block))
* List of musical symbols [WP](https://en.wikipedia.org/wiki/List_of_musical_symbols)
* Relative key [WP](https://en.wikipedia.org/wiki/Relative_key), minor third offset

Geometry
* Cylinder, [WP](https://en.wikipedia.org/wiki/Cylinder)
* Plain, 
