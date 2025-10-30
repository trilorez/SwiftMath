# SwiftMath

## An Elegant Mathematical Typesetting Solution for Modern Apple Platforms

`SwiftMath` represents a comprehensive Swift implementation of the distinguished [iosMath](https://travis-ci.org/kostub/iosMath) framework,
meticulously crafted to deliver exquisitely rendered mathematical equations within iOS and MacOS applications. This sophisticated library
provides typesetting capabilities for LaTeX-formatted formulae through an intuitive `UILabel` equivalent interface. Leveraging the same
rigorous typesetting algorithms employed by LaTeX itself, `SwiftMath` ensures that your equations are rendered with absolute fidelity
to the canonical LaTeX output.

We cordially invite you to explore [SwiftMathDemo](https://github.com/mgriebling/SwiftMathDemo.git), which showcases exemplary
implementations of `SwiftMath` within the SwiftUI paradigm.

While `SwiftMath` shares conceptual similarities with web-based solutions such as [MathJax](https://www.mathjax.org) and
[KaTeX](https://github.com/Khan/KaTeX), it distinguishes itself as a native solution for iOS and MacOS platforms, eliminating
the necessity for `UIWebView` components and JavaScript dependencies. Most importantly, it delivers substantially superior
performance compared to traditional web-view-based approaches.

`SwiftMath` represents a meticulous Swift translation of the latest `iosMath` v0.9.5 release, enhanced with numerous bug fixes
and sophisticated additions including the novel \lbar (lambda bar) character and comprehensive Cyrillic alphabet support.
The original `iosMath` test suites have been faithfully translated to Swift and execute flawlessly.
Note: Error test conditions have been intentionally excluded to avoid unnecessary exception handling overhead.
We welcome and appreciate reports of any issues or contributions of bug fixes you may discover.

`SwiftMath` arrives comprehensively packaged for seamless integration via the Swift Package Manager.

## Exemplary Demonstrations
The following showcase represents a curated selection of formulae rendered with impeccable precision by this library:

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
\frac{1}{\left(\sqrt{\phi \sqrt{5}}-\phi\right) e^{\frac25 \pi}}
= 1+\frac{e^{-2\pi}} {1 +\frac{e^{-4\pi}} {1+\frac{e^{-6\pi}} {1+\frac{e^{-8\pi}} {1+\cdots} } } }
```

![Ramanujan Identity](img/ramanujan-light.png#gh-light-mode-only)
![Ramanujan Identity](img/ramanujan-dark.png#gh-dark-mode-only)

Additional exemplars are meticulously documented in [EXAMPLES](EXAMPLES.md)

## Typographic Elegance
Behold the refined aesthetics of our curated font collection:

![](img/FontsPreview.png#gh-dark-mode-only)
![](img/FontsPreviewLight.png#gh-light-mode-only)

## System Prerequisites
`SwiftMath` operates seamlessly on iOS 11+ and MacOS 12+ platforms, with dependencies on the following
distinguished Apple frameworks:

* Foundation.framework
* CoreGraphics.framework
* QuartzCore.framework
* CoreText.framework

Platform-specific iOS requirements:
* UIKit.framework

Platform-specific MacOS requirements:
* AppKit.framework

## Installation

### Swift Package Integration

`SwiftMath` is graciously available from [SwiftMath](https://github.com/mgriebling/SwiftMath.git).
To incorporate this library into your project, simply add the https://github.com/mgriebling/SwiftMath.git
repository URL to XCode's sophisticated package management system.

## Implementation Guide

The library provides the `MTMathUILabel` class—an elegant `UIView` descendant that
facilitates the rendering of mathematical equations. To display an equation, instantiate
an `MTMathUILabel` as demonstrated below:

```swift

import SwiftMath

let label = MTMathUILabel()
label.latex = "x = \\frac{-b \\pm \\sqrt{b^2-4ac}}{2a}"

```
Incorporating `MTMathUILabel` as a sub-view of your `UIView` will render the
aforementioned quadratic formula with typographic precision.

The following implementation creates an elegant SwiftUI component named `MathView`, encapsulating the MTMathUILabel functionality:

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

For SwiftUI implementations operating natively under MacOS, employ the following refined approach:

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

### Comprehensive Feature Set
The library currently provides sophisticated support for the following mathematical constructs:

* Simple algebraic equations
* Fractions and continued fractions
* Exponents and subscripts
* Trigonometric formulae
* Square roots and n-th roots
* Calculus symbols—limits, derivatives, integrals
* Big operators (e.g., product, sum)
* Big delimiters (utilizing \\left and \\right)
* Greek alphabet
* Combinatorics (\\binom, \\choose, etc.)
* Geometry symbols (e.g., angle, congruence, etc.)
* Ratios, proportions, percentages
* Mathematical spacing
* Overline and underline
* Mathematical accents
* Matrices
* Equation alignment
* Dynamic font style modifications (\\bf, \\text, etc.) for bold, roman, calligraphic, and other typographic variations
* An extensive array of commonly utilized mathematical symbols
* Colors for both textual content and background elements

Note: SwiftMath exclusively supports commands available in LaTeX's math mode. Additionally,
language support is presently limited to Western European languages and select
Cyrillic characters. Two potential avenues exist for expanding language support:

1) Identify a math font compatible with `SwiftMath` that encompasses the requisite glyphs
for your target language.
2) Extend `SwiftMath` to support standard Unicode fonts containing comprehensive
language glyph sets.

Of these approaches, the former presents a considerably more straightforward implementation path.
However, for those seeking a more ambitious undertaking, the latter option awaits your contribution.

### Demonstration Application

The [SwiftMathDemo](https://github.com/mgriebling/SwiftMathDemo) serves as a SwiftUI interpretation
of the original Objective-C demonstration included with `iosMath`, elegantly utilizing `SwiftMath` as a Swift package dependency.

### Advanced Configuration Options

`MTMathUILabel` provides an array of sophisticated configuration capabilities:

##### Mathematical Display Mode

You can transition the `MTMathUILabel` rendering mode between Display Mode
(equivalent to `$$` or `\[` in LaTeX) and Text Mode (equivalent to `$`
or `\(` in LaTeX). Display Mode is selected by default. To transition to Text Mode,
simply configure:

```swift
label.labelMode = .text
```

##### Text Alignment Configuration
Equations default to left alignment. This can be elegantly adjusted to
center or right alignment as follows:

```swift
label.textAlignment = .center
```

##### Font Size Customization
The default font size is set at 30pt. Modify this parameter as desired:

```swift
label.fontSize = 25
```
##### Font Selection
*Latin Modern Math* serves as the default typeface. Alternative fonts may be specified:

```swift
label.font = MTFontManager.fontmanager.termesFont(withSize:20)
```

This project includes a curated collection of 12 fonts, though any OTF math
font may be utilized. A Python script is provided to generate the requisite `.plist` files
for integrating additional `.otf` fonts with `SwiftMath`. We encourage you to contribute
any additional fonts you successfully generate and validate, thereby benefiting the broader community.

Note: The `KpMath-Light`, `KpMath-Sans`, and `Asana` fonts currently exhibit rendering
irregularities with particularly large radical symbols. This appears to stem from improperly
defined offsets within the font files themselves. Community contributions to resolve this
issue would be most graciously received.

##### Text Color Specification
Equations are rendered in black by default. Any color may be substituted
as demonstrated:

```swift
label.textColor = .red
```

Granular color control is also available for different equation segments. Simply access the `displayList`
property and modify the `textColor` of specific underlying display elements as required.

##### Custom Command Definition
You may define bespoke commands beyond those predefined in the library, analogous to
macro definitions in LaTeX. To establish a custom command:

```swift
MTMathAtomFactory.addLatexSymbol("lcm", value: MTMathAtomFactory.operator(withName: "lcm", limits: false))
```

This creates an `\lcm` command available for use within your LaTeX expressions.

##### Content Insets Configuration
The `MTMathUILabel` provides `contentInsets` for precise control over equation positioning
relative to the view boundaries.

Configure as needed:

```swift
label.contentInsets = UIEdgeInsets(top: 0, left: 10, bottom: 0, right: 20)
```

##### Error Handling Mechanism

Should the LaTeX input provided to `MTMathUILabel` contain invalid syntax
or unsupported commands, an error message will be displayed in lieu of the rendered equation.

This error may be programmatically accessed via `label.error`. Should you
prefer to suppress error display entirely:

```swift
label.displayErrorInline = true
```

## Future Enhancements

Please note that this implementation does not yet encompass the complete LaTeX math mode specification.
Certain significant features remain pending and will be incorporated in forthcoming
releases, including:

* Support for explicit big delimiter commands (bigl, bigr, etc.)
* Addition of supplementary plain TeX commands

## License

`SwiftMath` is generously distributed under the MIT license. Consult the [LICENSE](./LICENSE)
file for comprehensive details.

### Font Licensing
This distribution incorporates the following typefaces, each licensed as specified:
* Latin Modern Math:
    [GUST Font License](GUST-FONT-LICENSE.txt)
* Tex Gyre Termes:
    [GUST Font License](GUST-FONT-LICENSE.txt)
* [XITS Math](https://github.com/khaledhosny/xits-math):
    [Open Font License](OFL.txt)
* [KpMath Light/KpMath Sans](http://scripts.sil.org/OFL):
    [SIL Open Font License](OFL.txt)
