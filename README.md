# DBMS Exam Preparation Portal

A comprehensive exam preparation website for **Database Management Systems (RCS5C002)** — 5th Semester BPUT (CSE/IT/CSEAI/CSIT/CST).

Built from analyzing Previous Year Questions (PYQs) from 2023-24 & 2024-25 to identify the most probable questions and provide complete answers with smart study strategies.

## 🎯 Features

- **35+ Questions with Complete Answers** — Organized by units with detailed explanations
- **Top 10 Priority Questions** — Ranked by exam probability based on PYQ analysis
- **Unit-wise Study Guide** — 6 units with focused content and priority ratings
- **Exam Pattern Analysis** — Fixed pattern breakdown (100 marks, 3 hours)
- **Hidden Examiner Patterns** — Identified patterns from analyzing both papers
- **Smart Study Strategy** — Focus on high-probability topics to maximize scores
- **Responsive Design** — Works seamlessly on desktop, tablet, and mobile
- **Accessibility Compliant** — WCAG-friendly with keyboard navigation and ARIA labels
- **Progress Tracking** — Visual scroll progress indicator
- **Dark Theme** — Eye-friendly dark mode optimized for long study sessions

## 📋 Exam Pattern

| Part | Description | Marks |
|------|-------------|-------|
| **Part I** | Compulsory (2×10) | 20 Marks |
| **Part II** | Any 8 of 12 (6×8) | 48 Marks |
| **Part III** | Any 2 of 4 (16×2) | 32 Marks |
| **Duration** | | 3 Hours |

**Total: 100 Marks**

## 📚 Units Covered

### Unit 1 — DBMS Fundamentals
- DBMS vs File System
- Three-Schema Architecture
- Schema vs Instance
- Data Models
- Metadata

**Priority:** Medium

### Unit 2 — Relational Model & SQL
- SQL: SELECT, JOIN, GROUP BY
- Relational Algebra (UNION, ∩, −)
- Referential & Entity Integrity
- Views, Nested Queries
- Primary Key vs Foreign Key

**Priority:** High

### Unit 3 — ER Diagrams & Database Design
- University ER Diagram
- Weak Entity Set
- Integrity Constraints
- ER to Relational Schema
- Cardinality & Participation

**Priority:** High

### Unit 4 — Normalization & Functional Dependencies ⭐
- FD Closure & Candidate Keys
- BCNF Normalization
- 1NF / 2NF / 3NF with examples
- Armstrong's Axioms
- Lossless & Dependency-preserving

**Priority:** Very High (MOST IMPORTANT)

### Unit 5 — Transactions & Concurrency Control ⭐
- Conflict & View Serializability
- 2PL Protocol & Deadlock
- ACID Properties
- Transaction States
- Logging & Recovery

**Priority:** Very High (2nd MOST IMPORTANT)

### Unit 6 — Indexing & Hashing
- B+ Tree Structure
- Static vs Dynamic Hashing
- Types of Indices
- Query Optimization

**Priority:** Medium

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- No server or build tools required — pure HTML/CSS/JS

### Installation

1. **Clone or Download** the repository:
   ```bash
   git clone <repository-url>
   cd DBMS
   ```

2. **Open in Browser**:
   - Simply open `index.html` in your web browser
   - Or use a local server:
     ```bash
     # Python 3
     python -m http.server 8000
     
     # Python 2
     python -m SimpleHTTPServer 8000
     
     # Node.js (with http-server)
     npx http-server
     ```

3. **Navigate**:
   - Visit `http://localhost:8000` if using a local server
   - Or directly open `index.html` in your browser

## 📁 Project Structure

```
DBMS/
├── index.html              # Landing page with overview and priorities
├── questions.html          # All questions organized by marks
├── answers-unit1.html      # Unit 1 answers
├── answers-unit2.html      # Unit 2 answers
├── answers-unit3.html      # Unit 3 answers
├── answers-unit4.html      # Unit 4 answers (Most Important)
├── answers-unit5.html      # Unit 5 answers (2nd Most Important)
├── answers-unit6.html      # Unit 6 answers
├── style.css               # Complete styling with dark theme
├── script.js               # Interactive features (nav, progress, copy)
├── favicon.svg             # Site icon
└── README.md               # This file
```

## 🎨 Design Features

### Visual Design
- **Dark Theme** — Optimized for reduced eye strain during long study sessions
- **Modern UI** — Clean, professional interface with smooth animations
- **Color-Coded Priorities** — Visual badges for quick priority identification
- **Responsive Grid Layouts** — Adapts to any screen size

### Interactive Elements
- **Sticky Navigation** — Always accessible menu bar
- **Progress Bar** — Visual indicator of scroll position
- **Copy Code Buttons** — One-click copy for SQL queries and code blocks
- **Smooth Scrolling** — Enhanced navigation experience
- **Back to Top Button** — Quick return to page top
- **Mobile Menu** — Hamburger menu for small screens

### Accessibility
- **Keyboard Navigation** — Full keyboard support
- **ARIA Labels** — Screen reader friendly
- **Skip Links** — Jump to main content
- **Focus Indicators** — Clear focus states for all interactive elements
- **Semantic HTML** — Proper heading hierarchy and structure

## 🎯 Study Strategy

### For 80+ Marks
Focus on these 5 core topics:
1. **Serializability** (Conflict + View) — 16 marks guaranteed
2. **FD Closure + Candidate Keys** — Appears at multiple mark levels
3. **BCNF Normalization** — Core 16-mark question
4. **SQL Queries** — Practice NOT EXISTS, GROUP BY, MAX, LIKE
5. **2PL Protocol & Deadlock** — Always in Part-III

### Time Allocation
- **Week 1-2:** Unit 4 (Normalization) + Unit 5 (Transactions)
- **Week 3:** Unit 2 (SQL) + Unit 3 (ER Diagrams)
- **Week 4:** Unit 1 + Unit 6 + Revision

### Exam Day Tips
- Part II gives choice (8 of 12) — prepare 9 topics to stay safe
- Part III is 2 of 4 — serializability + SQL are almost guaranteed
- ACID appears in Part-I of BOTH papers — easy 8 marks
- Practice numerical problems for FD and normalization

## 🔧 Technical Stack

- **HTML5** — Semantic markup
- **CSS3** — Custom properties, Grid, Flexbox
- **Vanilla JavaScript** — No frameworks or dependencies
- **Google Fonts** — Inter (UI) + JetBrains Mono (code)

## 📱 Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Opera 76+

## 🤝 Contributing

Contributions are welcome! If you find errors or want to add more questions:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-questions`)
3. Commit your changes (`git commit -m 'Add new questions for Unit X'`)
4. Push to the branch (`git push origin feature/new-questions`)
5. Open a Pull Request

## 📝 License

This project is created for educational purposes. Feel free to use and modify for your exam preparation.

## 👨‍💻 Author

Created with ❤️ for BPUT 5th Semester students

## 🙏 Acknowledgments

- Based on PYQ analysis from 2023-24 & 2024-25 exam papers
- Designed for RCS5C002 — Database Management Systems
- BPUT (Biju Patnaik University of Technology)

## 📞 Support

If you find this helpful, star ⭐ the repository and share with your classmates!

---

**Good luck with your exams! 🎓**
