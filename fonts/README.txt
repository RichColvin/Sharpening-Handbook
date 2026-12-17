Colvin Tools font kit - Version 1.1, 17 December 2026, R. Colvin

Copy this whole folder into a site as fonts/ and link fonts.css from each page's <head>
(see the comment at the top of fonts.css). Then use the families in CSS as usual, e.g.
  font: 17px/1.5 "Libre Caslon Text", "Big Caslon", Georgia, serif;

What is here
  House fonts (every site)
    LibreCaslonText.woff2           Libre Caslon Text 2.000, roman, weights 400-700 (variable)
    LibreCaslonText-Italic.woff2    Libre Caslon Text 2.000, italic, weights 400-700 (variable)
    LibreCaslonDisplay-Regular.woff2  Libre Caslon Display 1.100
  Sharpening Handbook
    Cinzel.woff2                    Cinzel 2.000, weights 400-900 (variable) - the name
    CormorantGaramond.woff2, CormorantGaramond-Italic.woff2
                                    Cormorant Garamond 4.001, weights 300-700 - the tagline
    BonaNova-Regular/-Bold/-Italic.woff2  Bona Nova 4.001 - tool-page titles
    Merienda.woff2                  Merienda 2.001, weights 300-900 (variable) - the page quotes
  Rosetta
    LibreBaskerville.ttf, LibreBaskerville-Italic.ttf
                                    Libre Baskerville 2.005, weights 400-700 - the name

Where they came from
  The Google Fonts repository, github.com/google/fonts (folder ofl/<family>), 17 December 2026.
  The .woff2 files were made from those .ttf files with fontTools: converted to WOFF2 and cut down
  to the Latin letters, accents, punctuation, symbols, fractions and arrows (U+0000-024F,
  U+0300-036F, U+1E00-1EFF, U+2000-22FF and a few more), keeping kerning, ligatures and other
  OpenType features. Libre Caslon Text has no Greek letters, which is why the Sharpening
  Handbook sets alpha and beta in Garamond.
  One change to a font's behavior: Libre Caslon Text Italic switches on its "st" and "sp"
  ligatures (drawn with an old-fashioned long s) by default, so they were moved out of its
  standard ligatures; a page can still ask for them with font-variant-ligatures:
  discretionary-ligatures. (Version 1.1, 17 December 2026.)
  Libre Baskerville is left exactly as Google Fonts ships it (.ttf, not cut down), because its
  license reserves the name "Libre Baskerville" for unmodified copies.

License
  All of these fonts are free under the SIL Open Font License 1.1: they may be used, copied and
  served on any site. Keep the OFL-<family>.txt files with the fonts.

Not in the kit
  Big Caslon (ships with macOS), Georgia and Courier New are system fonts; Garamond is a system
  font where it exists (the Sharpening Handbook's Greek letters fall back to Georgia elsewhere).
