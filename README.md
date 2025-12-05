# SwiftMath

> *Where Mathematics Meets Elegance*

`SwiftMath` presents a masterfully crafted, pure Swift implementation of [iosMath](https://travis-ci.org/kostub/iosMath),
delivering exquisitely rendered mathematical equations to iOS and macOS applications. This distinguished library
transforms LaTeX formulae into stunning visual representations within a refined `UILabel`-equivalent class.
By adhering faithfully to LaTeX's venerable typesetting rules, every equation emerges with the same
precision and beauty that has made LaTeX the gold standard in mathematical typography.

We cordially invite you to explore [SwiftMathDemo](https://github.com/mgriebling/SwiftMathDemo.git) for
illustrative examples demonstrating the seamless integration of `SwiftMath` with SwiftUI.

`SwiftMath` serves as the native counterpart to [MathJax](https://www.mathjax.org) and
[KaTeX](https://github.com/Khan/KaTeX)—bringing their web-based prowess to iOS and macOS
without the encumbrance of a `UIWebView` or JavaScript dependencies. Most notably,
it delivers performance that far surpasses web-based alternatives.

`SwiftMath` represents an artful Swift translation of `iosMath` v0.9.5, thoughtfully enhanced with
bug fixes and refinements including the distinguished `\lbar` (lambda bar) character and comprehensive
Cyrillic alphabet support. The original `iosMath` test suites have been meticulously translated to Swift
and execute flawlessly. *(Note: Error test conditions are gracefully omitted to avoid superfluous `throw` declarations.)*
Your contributions of bug reports and fixes are most welcome and greatly appreciated.

`SwiftMath` arrives complete with all necessary components, elegantly packaged for effortless integration
via the Swift Package Manager.

## Gallery of Mathematical Excellence

Behold these magnificent specimens of formulae rendered by this distinguished library:

```LaTeX
x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}
```

![Quadratic Formula](img/quadratic-light.png#gh-light-mode-only)
![Quadratic Formula](img/quadratic-dark.png#gh-dark-mode-only)

```LaTeX
f(x) = \int\limits_{-\infty}^\infty\!\hat f(\xi)\,e^{2 \pi i \xi x}\,\mathrm{d}\xi
```

![Calculus](img/calculus-light.png#gh-light-mode-only)
![Calculus](img/calculus-dark.png#gh-dark-mode-only)

```LaTeX
\frac{1}{n}\sum_{i=1}^{n}x_i \geq \sqrt[n]{\prod_{i=1}^{n}x_i}
```

![AM-GM](img/amgm-light.png#gh-light-mode-only)
![AM-GM](img/amgm-dark.png#gh-dark-mode-only)

```LaTex
\frac{1}{\left(\sqrt{\phi \sqrt{5}}-\phi\\right) e^{\frac25 \pi}}
= 1+\frac{e^{-2\pi}} {1 +\frac{e^{-4\pi}} {1+\frac{e^{-6\pi}} {1+\frac{e^{-8\pi}} {1+\cdots} } } }
```

![Ramanujan Identity](img/ramanujan-light.png#gh-light-mode-only)
![Ramanujan Identity](img/ramanujan-dark.png#gh-dark-mode-only)

Further exemplars of mathematical artistry await in [EXAMPLES](EXAMPLES.md)

## Typography Collection

Peruse our curated selection of distinguished typefaces:

![](img/FontsPreview.png#gh-dark-mode-only)
![](img/FontsPreviewLight.png#gh-light-mode-only)

## Prerequisites

`SwiftMath` graces iOS 11+ and macOS 12+ platforms. It draws upon these foundational Apple frameworks:

* Foundation.framework
* CoreGraphics.framework
* QuartzCore.framework
* CoreText.framework

For iOS implementations:
* UIKit.framework

For macOS implementations:
* AppKit.framework

## Installation

### Swift Package Integration

`SwiftMath` awaits your discovery at [SwiftMath](https://github.com/mgriebling/SwiftMath.git).
To incorporate this library into your project, simply furnish Xcode's package manager with
the path: https://github.com/mgriebling/SwiftMath.git

## Implementation Guide

The library bestows upon you the `MTMathUILabel` class—a sophisticated `UIView` descendant
capable of rendering mathematical equations with finesse. To summon an equation into existence,
instantiate an `MTMathUILabel` thusly:

```swift

import SwiftMath

let label = MTMathUILabel()
label.latex = "x = \\frac{-b \\pm \\sqrt{b^2-4ac}}{2a}"

```
By gracing your `UIView` with `MTMathUILabel` as a sub-view, the quadratic formula
demonstrated above shall materialize in all its mathematical splendor.

The following composition crafts a SwiftUI component christened `MathView`, elegantly encapsulating the MTMathUILabel:

```swift
import SwiftUI
import SwiftMath

struct MathView: UIViewRepresentable {
    var equation: String
    var font: MathFont = .latinModernFont
    var textAlignment: MTTextAlignment = .center
    var fontSize: CGFloat = 30
    var labelMode: MTMathUILabelMode = .text
    var insets: MTEdgeInsets = MTEdgeInsets()

    func makeUIView(context: Context) -> MTMathUILabel {
        let view = MTMathUILabel()
        return view
    }
    func updateUIView(_ view: MTMathUILabel, context: Context) {
        view.latex = equation
        view.font = MTFontManager().font(withName: font.rawValue, size: fontSize)
        view.textAlignment = textAlignment
        view.labelMode = labelMode
        view.textColor = MTColor(Color.primary)
        view.contentInsets = insets
    }
}
```

For those crafting native macOS applications with SwiftUI, employ the following refined implementation:

```swift
import SwiftUI
import SwiftMath

struct MathView: NSViewRepresentable {
    var equation: String
    var font: MathFont = .latinModernFont
    var textAlignment: MTTextAlignment = .center
    var fontSize: CGFloat = 30
    var labelMode: MTMathUILabelMode = .text
    var insets: MTEdgeInsets = MTEdgeInsets()

    func makeNSView(context: Context) -> MTMathUILabel {
        let view = MTMathUILabel()
        return view
    }

    func updateNSView(_ view: MTMathUILabel, context: Context) {
        view.latex = equation
        view.font = MTFontManager().font(withName: font.rawValue, size: fontSize)
        view.textAlignment = textAlignment
        view.labelMode = labelMode
        view.textColor = MTColor(Color.primary)
        view.contentInsets = insets
    }
}
```

### Comprehensive Feature Suite

This library proudly supports an extensive repertoire of mathematical expressions:

* Elegant algebraic equations
* Fractions and their continued brethren
* Exponents and subscripts in harmonious arrangement
* Trigonometric formulae of every variety
* Square roots and their n-th root cousins
* The noble calculus symbols—limits, derivatives, and integrals
* Grand operators (*e.g.*, product, summation)
* Majestic delimiters (via `\\left` and `\\right`)
* The storied Greek alphabet
* Combinatorial expressions (`\\binom`, `\\choose`, *et cetera*)
* Geometric symbols (*e.g.*, angles, congruence, and more)
* Ratios, proportions, and percentages
* Mathematical spacing with precision
* Overlines and underlines for emphasis
* Mathematical accents of distinction
* Matrices in their full glory
* Equation alignment with precision
* Typographic variations including bold, roman, calligraphic, and beyond (`\\bf`, `\\text`, *etc.*)
* An extensive collection of commonly employed mathematical symbols
* Chromatic customization for both text and background

*Nota Bene:* SwiftMath exclusively supports LaTeX's mathematical mode. Language support
currently encompasses Western European languages and select Cyrillic characters.
Two pathways exist for extending linguistic horizons:

1) Procure a SwiftMath-compatible mathematical font containing the requisite glyphs for your desired language.
2) Bestow upon SwiftMath the capability to interpret standard Unicode fonts containing comprehensive glyph sets.

The former path presents a considerably more accessible endeavor. However, for the
intrepid developer seeking a worthy challenge, the latter beckons.

### Demonstration

The [SwiftMathDemo](https://github.com/mgriebling/SwiftMathDemo) offers a SwiftUI interpretation
of the Objective-C demonstration originally bundled with `iosMath`, showcasing `SwiftMath` as a Swift package dependency.

### Refined Configuration Options

`MTMathUILabel` presents an array of sophisticated configuration possibilities:

##### Mathematical Display Mode

Toggle the `MTMathUILabel` between Display Mode (analogous to `$$` or `\[` in LaTeX)
and Text Mode (corresponding to `$` or `\(` in LaTeX). Display Mode reigns as the default.
To gracefully transition to Text Mode:

```swift
label.labelMode = .text
```

##### Textual Alignment
Equations align to the left by default. Reposition them to center or right with elegant simplicity:

```swift
label.textAlignment = .center
```

##### Typeface Dimensions
The default font size stands at a distinguished 30pt. Adjust to your preference:

```swift
label.fontSize = 25
```
##### Typeface Selection
*Latin Modern Math* serves as the default typeface. Transform it thus:

```swift
label.font = MTFontManager.fontmanager.termesFont(withSize:20)
```

This collection boasts 12 bundled fonts, yet accommodates any OTF mathematical font.
An included Python script generates the requisite `.plist` files for integrating
additional `.otf` fonts with `SwiftMath`. Should you generate and validate new fonts,
we humbly request you contribute them to this project for the benefit of the community.

*Caveat:* The `KpMath-Light`, `KpMath-Sans`, and `Asana` fonts presently exhibit
imperfections when rendering exceptionally large radicals. This appears attributable
to incomplete offset definitions within the font files themselves. Contributions
addressing this matter would be received with profound gratitude.

##### Chromatic Expression
Equations render in classic black by default. Infuse them with any hue of your choosing:

```swift
label.textColor = .red
```

Furthermore, one may bestow distinct colors upon various portions of an equation.
Simply access the `displayList` field and modify the `textColor` of individual
underlying displays as desired.

##### Custom Command Definitions
Define bespoke commands beyond the predefined collection, reminiscent of LaTeX macros.
To establish your own command:

```swift
MTMathAtomFactory.addLatexSymbol("lcm", value: MTMathAtomFactory.operator(withName: "lcm", limits: false))
```

This conjures an `\lcm` command ready for deployment within your LaTeX expressions.

##### Content Margins
The `MTMathUILabel` provides `contentInsets` for precise control over equation
placement relative to its containing view:

```swift
label.contentInsets = UIEdgeInsets(top: 0, left: 10, bottom: 0, right: 20)
```

##### Graceful Error Handling

Should the LaTeX text provided to `MTMathUILabel` prove invalid or contain
as-yet-unsupported commands, an informative error message shall appear in lieu of the equation.

This error remains programmatically accessible via `label.error`. Should you prefer
silent handling, simply configure:

```swift
label.displayErrorInline = true
```

## Horizons Ahead

This implementation, while comprehensive, does not encompass the entirety of LaTeX's
mathematical mode. Select features await future refinement:

* Explicit big delimiters (`bigl`, `bigr`, *et alia*)
* Additional plain TeX commands

## License

`SwiftMath` is graciously offered under the MIT license. Consult the [LICENSE](./LICENSE)
file for complete details.

### Font Licensing

This distribution includes the following distinguished typefaces, each under their respective licenses:

* **Latin Modern Math:** [GUST Font License](GUST-FONT-LICENSE.txt)
* **TeX Gyre Termes:** [GUST Font License](GUST-FONT-LICENSE.txt)
* **[XITS Math](https://github.com/khaledhosny/xits-math):** [Open Font License](OFL.txt)
* **[KpMath Light/KpMath Sans](http://scripts.sil.org/OFL):** [SIL Open Font License](OFL.txt)
