# 🧩 Paraulogic Solver

A Playwright-based bot that plays the [VilaWeb Paraulogic game](https://www.vilaweb.cat/paraulogic/) automatically using a Catalan dictionary.

---

## 📦 Installation

```bash
git clone https://github.com/your-repo/paraulogic-solver.git
cd paraulogic-solver
npm install
npx playwright install
```

---

## 🧠 How it works

- Opens the Paraulogic game in Chromium
- Scrapes the center and outer letters
- Filters a Catalan dictionary for valid words:
  - Must include the center letter
  - Must use only allowed letters
  - Must meet a minimum length
- Types and submits each valid word into the game
- Prints results and game stats

---

## 📘 Dictionary

By default, the script uses:

```
dict/catala.dic
```

Each line should contain **one Catalan word**.

To download the dictionary:

```bash
npx tsc && node dist/download-dictionary.js
```

You may also provide your own `.dic` file at the same location.

---

## 🚀 Usage

```bash
npx tsc && node dist/play.js
```

---

## 📊 Output

- Number of filtered words
- Words accepted by the game
- Score
- Game stats

**Example:**

```
Paraules vàlides del diccionari: 87
Paraules trobades: 45 / 50
🏅 Puntuació: 137 / 200

✅ Paraules acceptades a la web:
arrel, rata, ratolí, ...
```

---

## 🛠 Requirements

- Node.js
- Playwright (`npx playwright install`)
- TypeScript
- A `.dic` wordlist in Catalan

---
