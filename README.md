# 📚 Beecrowd Exercises (Java)

My solutions to programming problems from [Beecrowd](https://judge.beecrowd.com/), written in **Java** to practice programming logic, problem solving and algorithms. Each file solves one problem and reads the input from the standard input, the way the judge expects.

---

## 🧩 Solutions

| ID | Problem | File | Note |
|---|---|---|---|
| 1004 | [Problem 1004](https://judge.beecrowd.com/en/problems/view/1004) | [`1004.java`](1004.java) |
| 1008 | [Problem 1008](https://judge.beecrowd.com/en/problems/view/1008) | [`1008.java`](1008.java) |
| 1010 | [Problem 1010](https://judge.beecrowd.com/en/problems/view/1010) | [`1010.java`](1010.java) |
| 1015 | [Problem 1015](https://judge.beecrowd.com/en/problems/view/1015) | [`1015.java`](1015.java) |
| 1019 | [Problem 1019](https://judge.beecrowd.com/en/problems/view/1019) | [`1019.java`](1019.java) |
| 1020 | [Problem 1020](https://judge.beecrowd.com/en/problems/view/1020) | [`1020.java`](1020.java) |
| 1030 | [Problem 1030](https://judge.beecrowd.com/en/problems/view/1030) | [`1030.java`](1030.java) | ⚠️ unfinished
| 1035 | [Problem 1035](https://judge.beecrowd.com/en/problems/view/1035) | [`1035.java`](1035.java) |
| 1036 | [Problem 1036](https://judge.beecrowd.com/en/problems/view/1036) | [`1036.java`](1036.java) |
| 1051 | [Problem 1051](https://judge.beecrowd.com/en/problems/view/1051) | [`1051.java`](1051.java) |
| 1070 | [Problem 1070](https://judge.beecrowd.com/en/problems/view/1070) | [`1070.java`](1070.java) |
| 1071 | [Problem 1071](https://judge.beecrowd.com/en/problems/view/1071) | [`1071.java`](1071.java) |
| 1073 | [Problem 1073](https://judge.beecrowd.com/en/problems/view/1073) | [`1073.java`](1073.java) |
| 1078 | [Problem 1078](https://judge.beecrowd.com/en/problems/view/1078) | [`1078.java`](1078.java) |
| 1094 | [Problem 1094](https://judge.beecrowd.com/en/problems/view/1094) | [`1094.java`](1094.java) |
| 1142 | [Problem 1142](https://judge.beecrowd.com/en/problems/view/1142) | [`1142.java`](1142.java) |
| 1541 | [Problem 1541](https://judge.beecrowd.com/en/problems/view/1541) | [`1541.java`](1541.java) |
| 2006 | [Problem 2006](https://judge.beecrowd.com/en/problems/view/2006) | [`2006.java`](2006.java) |
| 2374 | [Problem 2374](https://judge.beecrowd.com/en/problems/view/2374) | [`2374.java`](2374.java) |
| 2413 | [Problem 2413](https://judge.beecrowd.com/en/problems/view/2413) | [`2413.java`](2413.java) |
| 3048 | [Problem 3048](https://judge.beecrowd.com/en/problems/view/3048) | [`3048.java`](3048.java) |

Other exercises (not tied to a problem number):

| File | What it does |
|---|---|
| [`CupGame.java`](CupGame.java) | Follows a ball through a sequence of cup swaps and prints where it ends |
| [`LED.java`](LED.java) | Counts how many LEDs are needed to display each number on a 7-segment display |
| [`Numbers.java`](Numbers.java) | Recognizes spelled-out digits (`zero` to `nine`) that have at most one wrong letter |

> ⚠️ `1030.java` is not finished yet.

---

## ▶️ How to run

**Requirement:** JDK 11 or newer.

```bash
git clone https://github.com/kaiquecerri/beecrowd-exercises
cd beecrowd-exercises
java 1004.java
```

The program waits for the problem input, so type it (or pipe it) and press Enter:

```bash
echo "3 4" | java 1004.java
# PROD = 12
```

> The files are named after the problem number, but the class inside is `Main`, because that is the name the judge requires. That is why they are run as source files (`java <file>.java`) instead of being compiled with `javac`.

The files without a number (`CupGame`, `LED`, `Numbers`) use their own class name, so they can also be compiled with `javac` and run with `java CupGame`.

---

## 👤 Author

**Kaique Cerri**: [GitHub](https://github.com/kaiquecerri) · [Portfolio](https://kaiquecerri.github.io/portfolio/)
