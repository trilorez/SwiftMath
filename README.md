<div align="center">

# SwiftMath

### Beautiful LaTeX Math Rendering for iOS, macOS & visionOS

[![Swift Version](https://img.shields.io/badge/Swift-5.0+-orange.svg)](https://swift.org)
[![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20macOS%20%7C%20visionOS-lightgrey.svg)](https://github.com/mgriebling/SwiftMath)
[![SPM Compatible](https://img.shields.io/badge/SPM-compatible-brightgreen.svg)](https://swift.org/package-manager/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Examples](#-examples) • [Fonts](#-fonts) • [Demo](#-demo)

</div>

---

## 📖 Overview

**SwiftMath** is a full Swift implementation of [iosMath](https://github.com/kostub/iosMath) for displaying beautifully rendered math equations in native iOS, macOS, and visionOS applications. It typesets formulae written in **LaTeX** using the same rules as LaTeX itself, ensuring pixel-perfect mathematical typography.

### Why SwiftMath?

- ✨ **Native Performance** - Significantly faster than `UIWebView` or `WKWebView` based solutions
- 🎯 **LaTeX Compatible** - Renders equations exactly as LaTeX would
- 📦 **Zero Dependencies** - No need for MathJax, KaTeX, or JavaScript
- 🎨 **SwiftUI Ready** - Easy integration with modern Swift frameworks
- 🌍 **Multi-Platform** - Works seamlessly on iOS 11+, macOS 12+, and visionOS

> Think of it as **MathJax** or **KaTeX** for native Apple platforms, but faster!

Check out [SwiftMathDemo](https://github.com/mgriebling/SwiftMathDemo.git) for SwiftUI examples.

---

## ✨ Features

<table>
<tr>
<td width="50%">

### Core Capabilities
- ✓ Algebraic equations
- ✓ Fractions & continued fractions
- ✓ Exponents & subscripts
- ✓ Trigonometric formulae
- ✓ Roots (square & n-th)
- ✓ Calculus symbols (limits, derivatives, integrals)
- ✓ Big operators (sum, product, etc.)
- ✓ Big delimiters (`\left`, `\right`)
- ✓ Greek alphabet & Cyrillic support

</td>
<td width="50%">

### Advanced Features
- ✓ Matrices & equation alignment
- ✓ Combinatorics (`\binom`, `\choose`)
- ✓ Geometry symbols
- ✓ Math accents, overline & underline
- ✓ Font styles (`\bf`, `\text`, `\mathcal`, etc.)
- ✓ Text & background colors
- ✓ Custom commands (LaTeX macros)
- ✓ **12 beautiful math fonts included**

</td>
</tr>
</table>

---

## 🎨 Examples

### Quadratic Formula
```latex
x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}
```

![Quadratic Formula](img/quadratic-light.png#gh-light-mode-only)
![Quadratic Formula](img/quadratic-dark.png#gh-dark-mode-only)

### Fourier Transform
```latex
f(x) = \int\limits_{-\infty}^\infty\!\hat f(\xi)\,e^{2 \pi i \xi x}\,\mathrm{d}\xi
```

![Calculus](img/calculus-light.png#gh-light-mode-only)
![Calculus](img/calculus-dark.png#gh-dark-mode-only)

### AM-GM Inequality
```latex
\frac{1}{n}\sum_{i=1}^{n}x_i \geq \sqrt[n]{\prod_{i=1}^{n}x_i}
```

![AM-GM](img/amgm-light.png#gh-light-mode-only)
![AM-GM](img/amgm-dark.png#gh-dark-mode-only)

### Ramanujan's Identity
```latex
\frac{1}{\left(\sqrt{\phi \sqrt{5}}-\phi\right) e^{\frac25 \pi}}
= 1+\frac{e^{-2\pi}} {1 +\frac{e^{-4\pi}} {1+\frac{e^{-6\pi}} {1+\frac{e^{-8\pi}} {1+\cdots} } } }
```

![Ramanujan Identity](img/ramanujan-light.png#gh-light-mode-only)
![Ramanujan Identity](img/ramanujan-dark.png#gh-dark-mode-only)

> 📚 **More examples:** See [EXAMPLES.md](EXAMPLES.md) for additional formula demonstrations

---

## 🎭 Fonts

SwiftMath includes **12 professionally crafted math fonts**:

![Font Preview Dark](img/FontsPreview.png#gh-dark-mode-only)
![Font Preview Light](img/FontsPreviewLight.png#gh-light-mode-only)

**Default:** Latin Modern Math | **Also includes:** XITS Math, TeX Gyre Termes, and more!

> 💡 You can use any OTF math font with SwiftMath. A Python script is included to generate the necessary `.plist` files.

---

## 📦 Installation

### Swift Package Manager

Add SwiftMath to your project via Xcode:

1. **File** → **Add Packages...**
2. Enter the repository URL:
   ```
   https://github.com/mgriebling/SwiftMath.git
   ```
3. Click **Add Package**

Or add to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/mgriebling/SwiftMath.git", from: "1.0.0")
]
```

### Requirements

| Platform | Minimum Version |
|----------|----------------|
| iOS      | 11.0+          |
| macOS    | 12.0+          |
| visionOS | 1.0+           |

**Frameworks:**
- Foundation
- CoreGraphics
- QuartzCore
- CoreText
- UIKit (iOS/visionOS) or AppKit (macOS)

---

## 🚀 Usage

### Basic UIKit Example

```swift
import SwiftMath

let label = MTMathUILabel()
label.latex = "x = \\frac{-b \\pm \\sqrt{b^2-4ac}}{2a}"
```

Add the label to your view hierarchy, and you're done!

### SwiftUI Integration (iOS)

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

### SwiftUI Integration (macOS)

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

---

## ⚙️ Configuration

### Math Display Modes

```swift
// Display mode (equivalent to $$ or \[ in LaTeX)
label.labelMode = .display

// Text mode (equivalent to $ or \( in LaTeX)
label.labelMode = .text
```

### Text Alignment

```swift
label.textAlignment = .left    // Default
label.textAlignment = .center
label.textAlignment = .right
```

### Font Customization

```swift
// Change font size
label.fontSize = 25

// Change font family
label.font = MTFontManager.fontmanager.termesFont(withSize: 20)
```

### Colors

```swift
// Change text color
label.textColor = .red

// Or set colors for specific parts via displayList
// Access displayList and modify individual display elements
```

### Content Insets

```swift
label.contentInsets = UIEdgeInsets(top: 0, left: 10, bottom: 0, right: 20)
```

### Custom LaTeX Commands

Define your own macros:

```swift
MTMathAtomFactory.addLatexSymbol("lcm",
    value: MTMathAtomFactory.operator(withName: "lcm", limits: false))
```

Now you can use `\lcm` in your LaTeX!

### Error Handling

```swift
// Check for errors
if let error = label.error {
    print("LaTeX error: \(error)")
}

// Hide inline error display
label.displayErrorInline = false
```

---

## 🎮 Demo

The [**SwiftMathDemo**](https://github.com/mgriebling/SwiftMathDemo) project showcases SwiftMath in action with SwiftUI. It's a complete rewrite of the original iosMath demo using modern Swift and SwiftUI patterns.

---

## 🗺️ Roadmap

Future enhancements planned:

- [ ] Support for explicit big delimiters (`\bigl`, `\bigr`, etc.)
- [ ] Additional plain TeX commands
- [ ] Extended language support beyond Western European and Cyrillic

---

## 🤝 Contributing

Contributions are welcome! If you:

- Generate and test new font `.plist` files
- Fix font rendering issues (especially KpMath-Light, KpMath-Sans, Asana radicals)
- Discover and fix bugs
- Add new features

Please submit a pull request or open an issue!

---

## 📄 License

SwiftMath is available under the **MIT License**. See [LICENSE](./LICENSE) for details.

### Font Licenses

Included fonts are licensed as follows:

| Font | License |
|------|---------|
| Latin Modern Math | [GUST Font License](GUST-FONT-LICENSE.txt) |
| TeX Gyre Termes | [GUST Font License](GUST-FONT-LICENSE.txt) |
| [XITS Math](https://github.com/khaledhosny/xits-math) | [Open Font License](OFL.txt) |
| KpMath Light/Sans | [SIL Open Font License](OFL.txt) |

---

## 🙏 Acknowledgments

SwiftMath is a Swift translation of [iosMath](https://github.com/kostub/iosMath) v0.9.5, with additional bug fixes and enhancements including:
- Lambda bar (`\lbar`) character support
- Cyrillic alphabet support
- visionOS compatibility
- Various bug fixes and improvements

---

<div align="center">

**Made with ❤️ for the Swift community**

[⭐ Star this repo](https://github.com/mgriebling/SwiftMath) • [🐛 Report a bug](https://github.com/mgriebling/SwiftMath/issues) • [💡 Request a feature](https://github.com/mgriebling/SwiftMath/issues)

</div>
