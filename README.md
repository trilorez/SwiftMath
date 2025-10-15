# SwiftMath

**SwiftMath** delivers an elegant, comprehensive Swift implementation of [iosMath](https://travis-ci.org/kostub/iosMath),
enabling the pristine rendering of mathematical equations within iOS and macOS applications. This sophisticated framework
typesets LaTeX formulae within a native `UILabel`-equivalent interface, meticulously adhering to LaTeX's canonical
typesetting algorithms to ensure pixel-perfect mathematical notation.

For exemplary demonstrations of **SwiftMath** integration with SwiftUI, we invite you to explore
[SwiftMathDemo](https://github.com/mgriebling/SwiftMathDemo.git).

**SwiftMath** represents the native application paradigm of what [MathJax](https://www.mathjax.org) and
[KaTeX](https://github.com/Khan/KaTeX) accomplish for web environments—delivering professional mathematical
typesetting without the overhead of `UIWebView` or JavaScript dependencies. The performance advantages are
substantial, offering dramatically superior rendering speeds compared to web-based alternatives.

This framework represents a meticulous Swift reimagining of `iosMath` v0.9.5, enhanced with refined bug fixes
and distinguished extensions including the lambda bar (`\lbar`) character and comprehensive Cyrillic alphabet support.
The comprehensive test suites from the original `iosMath` implementation have been faithfully translated and execute
flawlessly. We graciously welcome contributions regarding any discoveries of issues or improvements.

**SwiftMath** arrives as a turnkey solution, elegantly packaged for seamless integration via the Swift Package Manager.

## Exemplary Demonstrations
The following showcase exquisitely typeset mathematical expressions rendered through this library:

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

Additional sophisticated examples are curated in [EXAMPLES](EXAMPLES.md)

## Typography
Previews of the distinguished font collection:

![](img/FontsPreview.png#gh-dark-mode-only) 
![](img/FontsPreviewLight.png#gh-light-mode-only) 
 
## System Requirements
**SwiftMath** is architected for iOS 11+ and macOS 12+, leveraging the following essential Apple frameworks:

* Foundation.framework
* CoreGraphics.framework
* QuartzCore.framework
* CoreText.framework

Platform-specific dependencies:
* **iOS**: UIKit.framework
* **macOS**: AppKit.framework

## Installation

### Swift Package Manager

**SwiftMath** is elegantly distributed via [Swift Package Manager](https://github.com/mgriebling/SwiftMath.git).
To integrate it into your project, simply incorporate the repository URL `https://github.com/mgriebling/SwiftMath.git`
through Xcode's Package Dependencies interface.

## Usage

The framework provides the `MTMathUILabel` class—a sophisticated `UIView` subclass
engineered for rendering mathematical equations. To display an equation, instantiate
an `MTMathUILabel` as demonstrated:

```swift

import SwiftMath

let label = MTMathUILabel()
label.latex = "x = \\frac{-b \\pm \\sqrt{b^2-4ac}}{2a}"

```
Incorporating `MTMathUILabel` as a subview within your `UIView` hierarchy will elegantly
render the quadratic formula as illustrated above.

The following implementation demonstrates a SwiftUI `MathView` component that encapsulates `MTMathUILabel`:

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

For native macOS SwiftUI integration, employ the following `NSViewRepresentable` implementation:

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
The framework provides extensive support for the following mathematical notation categories:

* Algebraic equations of arbitrary complexity
* Fractions and continued fractions
* Exponents and subscripts
* Trigonometric formulae
* Radical expressions (square roots and n-th roots)
* Calculus notation—limits, derivatives, integrals
* Large operators (e.g., product, summation)
* Extensible delimiters (via `\left` and `\right`)
* Greek alphabet
* Combinatorial notation (`\binom`, `\choose`, etc.)
* Geometric symbols (angles, congruence, etc.)
* Ratios, proportions, percentages
* Mathematical spacing
* Overlines and underlines
* Mathematical accents
* Matrices
* Equation alignment
* Typographic style variations (bold, roman, calligraphic via `\bf`, `\text`, etc.)
* Comprehensive mathematical symbol library
* Customizable text and background colors

**Note:** **SwiftMath** exclusively implements LaTeX's mathematical mode commands. Language support
is presently limited to Western European languages and select Cyrillic characters. To extend
linguistic capabilities, consider either:

1. Identifying a mathematically-compatible OpenType font containing requisite glyphs, or
2. Architecting support for standard Unicode fonts with comprehensive glyph coverage.

While the former approach proves considerably more straightforward, the latter presents an
intriguing technical challenge for ambitious contributors.

### Demonstration Project

[SwiftMathDemo](https://github.com/mgriebling/SwiftMathDemo) presents a sophisticated SwiftUI interpretation
of the original Objective-C demonstration from `iosMath`, elegantly leveraging **SwiftMath** as a package dependency.

### Advanced Configuration

`MTMathUILabel` offers refined configuration capabilities for discerning requirements:

##### Mathematical Mode

Configure `MTMathUILabel` to operate in either Display Mode
(analogous to `$$` or `\[` in LaTeX) or Text Mode (corresponding to `$`
or `\(` in LaTeX). Display Mode is the default configuration. To transition to Text Mode:

```swift
label.labelMode = .text
```

##### Text Alignment
Equations default to left alignment. This may be elegantly adjusted to center or right positioning:

```swift
label.textAlignment = .center
```

##### Font Size
The default typeface size is 30pt. Adjust as desired:

```swift
label.fontSize = 25
```
##### Typeface Selection
The framework defaults to the distinguished *Latin Modern Math* typeface. Alternative fonts may be specified:

```swift
label.font = MTFontManager.fontmanager.termesFont(withSize:20)
```

This distribution encompasses 12 meticulously curated fonts, though any OpenType mathematical
font may be employed. An accompanying Python utility generates the requisite `.plist` configuration
files for integrating additional `.otf` fonts with **SwiftMath**. We enthusiastically welcome
contributions of validated font configurations to benefit the broader community.

**Note:** The `KpMath-Light`, `KpMath-Sans`, and `Asana` typefaces presently exhibit rendering
anomalies with particularly large radical expressions. This appears attributable to incomplete
glyph offset specifications within the font definitions. Community contributions addressing
this limitation would be most welcome.

##### Color Customization
Rendered equations default to black. Customize the color palette as desired:

```swift
label.textColor = .red
```

For granular control, selectively colorize specific equation components by accessing
the `displayList` property and configuring the `textColor` attribute of individual display elements. 

##### Custom Command Definition
Extend the framework's vocabulary by defining bespoke commands analogous to LaTeX macros:

```swift
MTMathAtomFactory.addLatexSymbol("lcm", value: MTMathAtomFactory.operator(withName: "lcm", limits: false))
```

This registers a custom `\lcm` operator available for use within LaTeX expressions.

##### Content Insets
`MTMathUILabel` provides `contentInsets` for precise spatial control over equation positioning
within the view bounds. Configure as needed:

```swift
label.contentInsets = UIEdgeInsets(top: 0, left: 10, bottom: 0, right: 20)
```

##### Error Handling

When `MTMathUILabel` encounters invalid LaTeX syntax or unsupported commands,
it gracefully displays an error message in lieu of rendering.

Access diagnostic information programmatically via `label.error`. To suppress
inline error display:

```swift
label.displayErrorInline = false
```

## Roadmap & Future Enhancements

While comprehensive, the current implementation does not yet encompass the entirety of
LaTeX's mathematical mode. Planned enhancements for future releases include:

* Explicit large delimiter support (`\bigl`, `\bigr`, etc.)
* Additional plain TeX command coverage 

## License

**SwiftMath** is distributed under the permissive MIT license. Consult the [LICENSE](./LICENSE)
file for comprehensive terms.

### Font Licensing
This distribution incorporates the following professionally crafted typefaces, each governed
by their respective licenses:
* Latin Modern Math: 
    [GUST Font License](GUST-FONT-LICENSE.txt)
* Tex Gyre Termes:
    [GUST Font License](GUST-FONT-LICENSE.txt)
* [XITS Math](https://github.com/khaledhosny/xits-math):
    [Open Font License](OFL.txt)
* [KpMath Light/KpMath Sans](http://scripts.sil.org/OFL):
    [SIL Open Font License](OFL.txt)
