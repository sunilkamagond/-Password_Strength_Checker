# 🔐 Password Strength Checker with NFA

> A sophisticated web-based password strength checker powered by **Non-deterministic Finite Automaton (NFA)** theory

[![NFA Theory](https://img.shields.io/badge/Powered%20By-NFA%20Theory-blue.svg)](https://en.wikipedia.org/wiki/Nondeterministic_finite_automaton)
[![Web Interface](https://img.shields.io/badge/Interface-Modern%20Web%20UI-green.svg)](https://localhost:8000)
[![Educational](https://img.shields.io/badge/Purpose-Educational-orange.svg)](https://github.com/vinayak4236/Password_Strength_Checker)

## 🎯 Project Overview

This project demonstrates the practical application of **Non-deterministic Finite Automata (NFA)** in password validation. The system uses parallel computation paths to check if a password contains **at least one digit OR one special character**, showcasing the power of nondeterministic computation.

## ✨ Key Features

### 🤖 NFA-Powered Validation
- **Parallel Path Processing**: Two simultaneous computation paths
- **Logical OR Operation**: Accepts if either path succeeds
- **Educational Visualization**: Live NFA state diagram

### 🎨 Modern Web Interface
- **Responsive Design**: Works seamlessly on all devices
- **Real-time Feedback**: Instant validation as you type
- **Beautiful Animations**: Smooth transitions and hover effects
- **Glass-morphism UI**: Modern semi-transparent design

### 🧪 Comprehensive Testing
- **20+ Test Cases**: Edge cases and scenarios covered
- **Automated Test Suite**: Complete validation testing
- **Example Presets**: Quick test buttons for common cases

## 🚀 Quick Start

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Python 3.x (for local server)

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/vinayak4236/Password_Strength_Checker.git
   cd Password_Strength_Checker
   ```

2. **Start the web server**
   ```bash
   python -m http.server 8000
   ```

3. **Open in browser**
   - Main Application: `http://localhost:8000/src/nfa/`
   - Test Suite: `http://localhost:8000/src/nfa/test.html`

## 🧠 NFA Concept Explanation

### Theoretical Foundation
A **Non-deterministic Finite Automaton (NFA)** can be in multiple states simultaneously and accepts input if **any path** leads to an accept state.

### Application to Password Validation
Our NFA implements two parallel paths:
- **Path 1**: Searches for digits (0-9)
- **Path 2**: Searches for special characters (!@#$%^&*()_+-=[]{}|;':",./<>?)

**Acceptance Criteria**: Password is accepted if **either path** finds its target character.

### NFA States
```
START → {LOOKING_FOR_DIGIT, LOOKING_FOR_SPECIAL}
├── LOOKING_FOR_DIGIT → {FOUND_DIGIT} (if digit found)
├── LOOKING_FOR_SPECIAL → {FOUND_SPECIAL} (if special found)
└── Both paths can succeed independently
```

## 📊 Test Results & Validation

### Test Coverage
| Category | Count | Status |
|----------|-------|--------|
| Basic Acceptance | 5 | ✅ Pass |
| Digit Detection | 4 | ✅ Pass |
| Special Character | 4 | ✅ Pass |
| Edge Cases | 7 | ✅ Pass |
| **Total Tests** | **20** | **100% Pass** |

### Example Test Cases
| Password | Expected | Actual | Status |
|----------|----------|--------|--------|
| `"abc123"` | ✅ PASS | ✅ PASS | ✅ |
| `"hello!"` | ✅ PASS | ✅ PASS | ✅ |
| `"abcdef"` | ❌ FAIL | ❌ FAIL | ✅ |
| `"P@ssw0rd"` | ✅ PASS | ✅ PASS | ✅ |
| `"123"` | ✅ PASS | ✅ PASS | ✅ |
| `"!@#"` | ✅ PASS | ✅ PASS | ✅ |

## 🎨 User Interface Features

### Main Dashboard
- **Password Input Field**: Secure password entry with visibility toggle
- **Strength Indicator**: Visual progress bar with color coding
- **Rule Validation**: Real-time checking of individual requirements
- **NFA Visualization**: Live state diagram showing computation paths
- **Example Buttons**: Quick testing with predefined passwords

### Interactive Elements
- **Hover Effects**: Smooth animations on all interactive elements
- **Modal Education**: Detailed explanation of NFA concepts
- **Keyboard Shortcuts**: Ctrl+L to clear input quickly
- **Responsive Layout**: Adapts to mobile and desktop screens

## 🔧 Technical Implementation

### File Structure
```
Password_Strength_Checker/
├── src/
│   └── nfa/
│       ├── index.html      # Main web interface
│       ├── nfa.js         # NFA implementation
│       ├── script.js      # UI controller
│       ├── styles.css     # Modern CSS styling
│       ├── test.html      # Comprehensive test suite
│       └── package.json   # Project metadata
├── README.md              # This file
└── LICENSE               # MIT License
```

### Core Technologies
- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with gradients and animations
- **Vanilla JavaScript**: Pure JavaScript implementation
- **Python**: Local development server

### NFA Implementation (`nfa.js`)
```javascript
class NFA {
    // States: START, LOOKING_FOR_DIGIT, LOOKING_FOR_SPECIAL, 
    //          FOUND_DIGIT, FOUND_SPECIAL, ACCEPT
    
    transition(state, char) {
        // Parallel path computation
        // Path 1: Digit detection
        // Path 2: Special character detection
    }
}
```

## 🎯 Educational Value

### Learning Outcomes
- **NFA Theory**: Understanding nondeterministic computation
- **Parallel Processing**: Concept of simultaneous path exploration
- **Automata Applications**: Real-world usage of theoretical concepts
- **Web Development**: Modern frontend development practices

### Suitable For
- Computer Science students studying automata theory
- Web developers learning advanced validation techniques
- Educators teaching theoretical computer science
- Anyone interested in the intersection of theory and practice

## 🚀 Advanced Usage

### Customization
The NFA implementation can be easily extended to support:
- Additional character classes (uppercase, lowercase)
- Length requirements
- Complex logical operations (AND, OR, NOT)
- Custom validation rules

### Integration
The modular design allows for easy integration into:
- Existing web applications
- Educational platforms
- Security frameworks
- Research projects

## 📈 Performance
- **Time Complexity**: O(n) where n is password length
- **Space Complexity**: O(1) constant space usage
- **Real-time Processing**: Instant feedback for typical password lengths

## 🤝 Contributing

Contributions are welcome! Areas for enhancement:
- Additional NFA visualizations
- More complex automata implementations
- Extended test coverage
- Performance optimizations
- Educational content expansion

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Automata Theory**: Based on classical computer science concepts
- **Modern Web Design**: Inspired by contemporary UI/UX practices
- **Educational Community**: For making theoretical concepts accessible

---

**Built with ❤️ by [Vinayak](https://github.com/vinayak4236)**

> *"Bringing theoretical computer science to life through practical applications"*

---

## 🔗 Quick Links

- **Live Demo**: `http://localhost:8000/src/nfa/`
- **Test Suite**: `http://localhost:8000/src/nfa/test.html`
- **Repository**: `https://github.com/vinayak4236/Password_Strength_Checker`
- **Issues**: `https://github.com/vinayak4236/Password_Strength_Checker/issues`

*⭐ Don't forget to star this repository if you find it educational or useful!*