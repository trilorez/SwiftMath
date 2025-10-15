# SwiftMath

An elegant, pure-Swift mathematical typesetting framework for iOS, macOS, and visionOS applications. `SwiftMath` delivers pixel-perfect rendering of LaTeX mathematical expressions with the same precision and sophistication as professional LaTeX typesetting engines.

Built upon the foundation of [iosMath](https://travis-ci.org/kostub/iosMath), this comprehensive Swift implementation provides native performance and seamless integration within Apple's ecosystem. The framework adheres faithfully to LaTeX's canonical typesetting algorithms, ensuring mathematical expressions are rendered with academic rigor and visual excellence.

Explore [SwiftMathDemo](https://github.com/mgriebling/SwiftMathDemo.git) for sophisticated SwiftUI integration patterns and implementation examples.

### Distinguished Features

Where web-based solutions like [MathJax](https://www.mathjax.org) and [KaTeX](https://github.com/Khan/KaTeX) require WebView overhead and JavaScript bridges, `SwiftMath` delivers truly native performance. By eliminating the UIWebView dependency, the framework achieves rendering speeds orders of magnitude faster while maintaining complete type safety and Swift integration.

This modernized implementation transcends the original `iosMath` v0.9.5, incorporating extensive refinements including enhanced glyph support (λ̄ lambda bar character), comprehensive Cyrillic alphabet coverage, and meticulously resolved edge cases. The complete test suite has been rewritten in idiomatic Swift, validating correctness across the entire feature set.

Distributed as a self-contained Swift Package, `SwiftMath` requires no external dependencies beyond the standard Apple frameworks, ensuring seamless integration into any project.

## Gallery of Expressions

Witness the typographical excellence of professionally rendered mathematical formulae:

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

Additional exemplars showcasing advanced typesetting capabilities are available in [EXAMPLES](EXAMPLES.md)

## Typography Specimens
A curated selection of the meticulously crafted mathematical typefaces included in this framework:

![](img/FontsPreview.png#gh-dark-mode-only) 
![](img/FontsPreviewLight.png#gh-light-mode-only) 
 
## Platform Requirements
`SwiftMath` targets iOS 11+, macOS 12+, and visionOS. The framework leverages the following Apple system frameworks:

**Core Dependencies:**
* Foundation.framework
* CoreGraphics.framework
* QuartzCore.framework
* CoreText.framework

**Platform-Specific:**
* UIKit.framework (iOS, visionOS)
* AppKit.framework (macOS)

## Integration

### Swift Package Manager

`SwiftMath` is distributed via [Swift Package Manager](https://github.com/mgriebling/SwiftMath.git) for streamlined dependency management.

Simply add the repository URL `https://github.com/mgriebling/SwiftMath.git` through Xcode's integrated package manager to incorporate this framework into your project.

## Implementation Guide

The framework provides `MTMathUILabel`, a specialized `UIView` subclass engineered for high-fidelity mathematical expression rendering. Instantiate and configure as demonstrated:

```swift

import SwiftMath

let label = MTMathUILabel()
label.latex = "x = \\frac{-b \\pm \\sqrt{b^2-4ac}}{2a}"

```
Integrating `MTMathUILabel` into your view hierarchy will render the canonical quadratic formula with typographic precision.

### SwiftUI Integration

For modern declarative UI development, encapsulate `MTMathUILabel` within a SwiftUI-compatible wrapper:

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

**macOS Implementation:** Leverage the native AppKit bridge for macOS-targeted applications:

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
An extensive taxonomy of supported mathematical notation:

* Algebraic expressions and equations
* Rational expressions (fractions, continued fractions)
* Superscripts and subscripts
* Trigonometric and transcendental functions
* Radical expressions (√, ∛, ⁿ√)
* Calculus notation (limits, derivatives, integrals)
* Large operators (∏, ∑, ⋃, ⋂)
* Adaptive delimiters (`\left`, `\right`)
* Greek alphabet (complete)
* Combinatorial notation (`\binom`, `\choose`)
* Geometric symbols (∠, ≅, ⊥)
* Proportional relationships and percentages
* Fine-grained mathematical spacing
* Overlines and underlines
* Diacritical marks and accents
* Matrix environments
* Multi-line equation alignment
* Font style variations (`\bf`, `\text`, `\mathcal`, `\mathbb`)
* Comprehensive symbol library
* Customizable text and background colors

**Note on Linguistic Scope:** `SwiftMath` implements LaTeX's mathematical mode exclusively. Current language support encompasses Western European languages and select Cyrillic characters. Enhanced multilingual support may be achieved through either:

1. Integration of mathematically-compatible fonts containing the requisite glyphs for target languages
2. Extension of the framework to support standard Unicode fonts with comprehensive language coverage

While the former approach offers expedient implementation, the latter presents an intellectually stimulating architectural challenge for ambitious contributors.

### Demonstration Application

The [SwiftMathDemo](https://github.com/mgriebling/SwiftMathDemo) project provides a comprehensive SwiftUI implementation exemplifying best practices for `SwiftMath` integration, serving as the spiritual successor to the original `iosMath` Objective-C demonstration.

### Advanced Configuration

`MTMathUILabel` exposes sophisticated customization parameters for fine-grained control:

##### Typesetting Mode

Toggle between **Display Mode** (analogous to `$$` or `\[` in LaTeX) and **Text Mode** (corresponding to `$` or `\(` in LaTeX). Display mode is the default presentation style. Transition to inline text mode via:

```swift
label.labelMode = .text
```

##### Horizontal Alignment
Equations default to left-justified alignment. Reconfigure to center or right alignment:

```swift
label.textAlignment = .center
```

##### Typographic Scale
The framework employs a 30pt default font size. Adjust to your design system's specifications:

```swift
label.fontSize = 25
```
##### Typeface Selection
*Latin Modern Math* serves as the default typeface. Select alternative fonts from the included collection:

```swift
label.font = MTFontManager.fontmanager.termesFont(withSize:20)
```

The framework includes twelve professionally curated mathematical typefaces. Custom OpenType Math fonts are fully supported—a Python utility script is provided to generate the requisite `.plist` metadata files. Community contributions of additional tested fonts are warmly welcomed.

**Known Issue:** The `KpMath-Light`, `KpMath-Sans`, and `Asana` typefaces exhibit rendering artifacts with oversized radical symbols due to improper glyph offset definitions within the font files themselves. Contributions addressing this limitation would be greatly appreciated.

##### Color Customization
Equations render in black by default. Specify alternative colors to match your application's aesthetic:

```swift
label.textColor = .red
```

For granular control over sub-expression coloring, directly manipulate the `displayList` property and configure `textColor` attributes on individual display components. 

##### Custom Command Definitions
Extend the framework's command vocabulary with custom macros, analogous to LaTeX's `\newcommand` facility:

```swift
MTMathAtomFactory.addLatexSymbol("lcm", value: MTMathAtomFactory.operator(withName: "lcm", limits: false))
```

This registers the `\lcm` command for use within LaTeX expressions.

##### Layout Insets
Fine-tune equation positioning within the view bounds via `contentInsets` properties:

```swift
label.contentInsets = UIEdgeInsets(top: 0, left: 10, bottom: 0, right: 20)
```

##### Error Handling

Malformed LaTeX or unsupported command sequences trigger inline error messages. Programmatically access diagnostic information via `label.error`. To suppress error visualization:

```swift
label.displayErrorInline = true
```

## Roadmap

While `SwiftMath` provides comprehensive coverage of LaTeX's mathematical typesetting capabilities, several enhancements remain on the development horizon:

* Explicit sizing for large delimiters (`\bigl`, `\bigr`, `\Big`, etc.)
* Extended plain TeX command compatibility 

## Licensing

`SwiftMath` is distributed under the permissive MIT License. Consult the [LICENSE](./LICENSE) file for complete terms.

### Font Licensing
The bundled mathematical typefaces are governed by their respective open licenses:
* Latin Modern Math: 
    [GUST Font License](GUST-FONT-LICENSE.txt)
* Tex Gyre Termes:
    [GUST Font License](GUST-FONT-LICENSE.txt)
* [XITS Math](https://github.com/khaledhosny/xits-math):
    [Open Font License](OFL.txt)
* [KpMath Light/KpMath Sans](http://scripts.sil.org/OFL):
    [SIL Open Font License](OFL.txt)
