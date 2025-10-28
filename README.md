<div align="center">

# SwiftMath

### Beautiful LaTeX Math Rendering for iOS & macOS

[![Swift](https://img.shields.io/badge/Swift-5.0+-orange.svg)](https://swift.org)
[![Platforms](https://img.shields.io/badge/Platforms-iOS%20|%20macOS%20|%20visionOS-blue.svg)](https://developer.apple.com)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Swift Package Manager](https://img.shields.io/badge/SPM-Compatible-brightgreen.svg)](https://swift.org/package-manager)

[Features](#-features) • [Examples](#-examples) • [Installation](#-installation) • [Usage](#-usage) • [Demo](#-demo)

</div>

---

## Overview

**SwiftMath** provides a full Swift implementation of [iosMath](https://travis-ci.org/kostub/iosMath) for displaying beautifully rendered math equations in iOS and macOS applications. It typesets formulae written using **LaTeX** in a `UILabel` equivalent class, using the same typesetting rules as LaTeX to ensure equations are rendered exactly as LaTeX would render them.

> **Tip:** Check out [SwiftMathDemo](https://github.com/mgriebling/SwiftMathDemo.git) for examples of how to use `SwiftMath` from SwiftUI!

### Why SwiftMath?

- **Native Performance** - Similar to [MathJax](https://www.mathjax.org) or [KaTeX](https://github.com/Khan/KaTeX) but for native iOS/macOS applications
- **No WebView Required** - No need for `UIWebView` and Javascript
- **Lightning Fast** - Significantly faster than web-based solutions
- **Pure Swift** - Translation of the latest `iosMath` v0.9.5 with bug fixes and enhancements
- **Swift Package Manager Ready** - Everything prepackaged for direct access via SPM

### Enhancements Over iosMath

- New `\lbar` (lambda bar) character
- Cyrillic alphabet support
- All test suites translated to Swift and passing
- Continuous bug fixes and improvements

---

## ✨ Examples

Here are screenshots of some formulae rendered with this library:

<table>
<tr>
<td width="50%">

**Quadratic Formula**

```latex
x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}
```

![Quadratic Formula](img/quadratic-light.png#gh-light-mode-only)
![Quadratic Formula](img/quadratic-dark.png#gh-dark-mode-only)

</td>
<td width="50%">

**Fourier Transform**

```latex
f(x) = \int\limits_{-\infty}^\infty\!\hat f(\xi)\,e^{2 \pi i \xi x}\,\mathrm{d}\xi
```

![Calculus](img/calculus-light.png#gh-light-mode-only)
![Calculus](img/calculus-dark.png#gh-dark-mode-only)

</td>
</tr>
<tr>
<td width="50%">

**AM-GM Inequality**

```latex
\frac{1}{n}\sum_{i=1}^{n}x_i \geq \sqrt[n]{\prod_{i=1}^{n}x_i}
```

![AM-GM](img/amgm-light.png#gh-light-mode-only)
![AM-GM](img/amgm-dark.png#gh-dark-mode-only)

</td>
<td width="50%">

**Ramanujan's Identity**

```latex
\frac{1}{\left(\sqrt{\phi \sqrt{5}}-\phi\right) e^{\frac25 \pi}}
= 1+\frac{e^{-2\pi}} {1 +\frac{e^{-4\pi}} {1+\frac{e^{-6\pi}} {1+\frac{e^{-8\pi}} {1+\cdots} } } }
```

![Ramanujan Identity](img/ramanujan-light.png#gh-light-mode-only)
![Ramanujan Identity](img/ramanujan-dark.png#gh-dark-mode-only)

</td>
</tr>
</table>

> **More examples available in [EXAMPLES.md](EXAMPLES.md)**

---

## 🎨 Fonts

SwiftMath comes bundled with **12 beautiful math fonts**:

![Font Preview](img/FontsPreview.png#gh-dark-mode-only)
![Font Preview](img/FontsPreviewLight.png#gh-light-mode-only)

---

## 📋 Requirements

| Platform | Minimum Version |
|----------|----------------|
| iOS | 11.0+ |
| macOS | 12.0+ |
| visionOS | 1.0+ |

### Required Frameworks

**All platforms:**
- Foundation.framework
- CoreGraphics.framework
- QuartzCore.framework
- CoreText.framework

**iOS specific:**
- UIKit.framework

**macOS specific:**
- AppKit.framework

---

## 📦 Installation

### Swift Package Manager

Add SwiftMath to your project using Xcode's Swift Package Manager:

1. In Xcode, go to **File → Add Packages...**
2. Enter the repository URL:
   ```
   https://github.com/mgriebling/SwiftMath.git
   ```
3. Select version/branch and add to your project

Or add it to your `Package.swift` dependencies:

```swift
dependencies: [
    .package(url: "https://github.com/mgriebling/SwiftMath.git", from: "1.0.0")
]
```

---

## 🚀 Usage

### Basic UIKit Example

```swift
import SwiftMath

let label = MTMathUILabel()
label.latex = "x = \\frac{-b \\pm \\sqrt{b^2-4ac}}{2a}"
```

Add `MTMathUILabel` as a sub-view of your `UIView` to render the equation.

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

## 🎯 Features

SwiftMath supports a comprehensive range of LaTeX math mode features:

<details>
<summary><b>Click to expand full feature list</b></summary>

- ✅ Simple algebraic equations
- ✅ Fractions and continued fractions
- ✅ Exponents and subscripts
- ✅ Trigonometric formulae
- ✅ Square roots and n-th roots
- ✅ Calculus symbols (limits, derivatives, integrals)
- ✅ Big operators (product, sum, etc.)
- ✅ Big delimiters (using `\left` and `\right`)
- ✅ Greek alphabet
- ✅ Combinatorics (`\binom`, `\choose`, etc.)
- ✅ Geometry symbols (angle, congruence, etc.)
- ✅ Ratios, proportions, percentages
- ✅ Math spacing
- ✅ Overline and underline
- ✅ Math accents
- ✅ Matrices
- ✅ Equation alignment
- ✅ Font styles (`\bf`, `\text`, `\mathcal`, etc.)
- ✅ Extensive math symbols library
- ✅ Colors for text and background

</details>

### Language Support

SwiftMath supports **West European languages** and **some Cyrillic characters**.

**Want to add more language support?**
1. Find a math font compatible with SwiftMath containing the required glyphs *(easier)*
2. Add support for standard Unicode fonts with all language glyphs *(harder, but contributions welcome!)*

---

## 🎛️ Advanced Configuration

### Math Mode

Switch between Display Mode (`$$` or `\[` in LaTeX) and Text Mode (`$` or `\(` in LaTeX):

```swift
label.labelMode = .text  // Default is .display
```

### Text Alignment

```swift
label.textAlignment = .center  // Options: .left, .center, .right
```

### Font Size

```swift
label.fontSize = 25  // Default is 30pt
```

### Font Selection

```swift
label.font = MTFontManager.fontmanager.termesFont(withSize: 20)
```

**Available Fonts:** This project includes **12 bundled fonts**, and you can use any OTF math font. A Python script is included to generate the `.plist` files needed for custom fonts.

> **Note:** `KpMath-Light`, `KpMath-Sans`, and `Asana` fonts currently have issues with very large radicals. Contributions to fix these are welcome!

### Text Color

```swift
label.textColor = .red
```

For multi-color equations, access the `displayList` field and set `textColor` on individual display components.

### Custom Commands

Define custom LaTeX commands (macros):

```swift
MTMathAtomFactory.addLatexSymbol("lcm", value: MTMathAtomFactory.operator(withName: "lcm", limits: false))
```

### Content Insets

```swift
label.contentInsets = UIEdgeInsets(top: 0, left: 10, bottom: 0, right: 20)
```

### Error Handling

Invalid LaTeX or unsupported commands will display an error message by default:

```swift
let error = label.error  // Retrieve error programmatically

// Hide inline error display
label.displayErrorInline = false
```

---

## 🎪 Demo

Check out [**SwiftMathDemo**](https://github.com/mgriebling/SwiftMathDemo) - a SwiftUI implementation showcasing SwiftMath as a Swift package dependency.

---

## 🗺️ Future Enhancements

- [ ] Support for explicit big delimiters (`\bigl`, `\bigr`, etc.)
- [ ] Additional plain TeX commands
- [ ] More language support
- [ ] Enhanced font compatibility

**Contributions are welcome!** Please report bugs or submit pull requests.

---

## 📄 License

SwiftMath is available under the **MIT License**. See the [LICENSE](./LICENSE) file for details.

### Font Licenses

This distribution includes fonts licensed as follows:

| Font | License |
|------|---------|
| **Latin Modern Math** | [GUST Font License](GUST-FONT-LICENSE.txt) |
| **TeX Gyre Termes** | [GUST Font License](GUST-FONT-LICENSE.txt) |
| **[XITS Math](https://github.com/khaledhosny/xits-math)** | [Open Font License](OFL.txt) |
| **KpMath Light / KpMath Sans** | [SIL Open Font License](OFL.txt) |

---

<div align="center">

**Made with ❤️ for the Swift community**

[Report Bug](https://github.com/mgriebling/SwiftMath/issues) • [Request Feature](https://github.com/mgriebling/SwiftMath/issues) • [Contribute](https://github.com/mgriebling/SwiftMath/pulls)

</div>
