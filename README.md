# Pattern Matching Visualizer (KMP Algorithm)

A Java Swing-based desktop application that demonstrates efficient
string pattern searching using the **Knuth--Morris--Pratt (KMP)
algorithm**. The application allows users to enter a text and a search
pattern, find matching occurrences, highlight matched text, and view
useful search statistics through a graphical user interface.

## Project Overview

Pattern matching is the process of finding a specific sequence of
characters (pattern) inside a larger string (text). A straightforward
search may repeat character comparisons after a mismatch. This project
uses the KMP algorithm to reduce unnecessary comparisons by
preprocessing the pattern and using an **LPS (Longest Proper Prefix
which is also a Suffix)** array.

The project was developed as an Algorithm Lab project for the course
**CSE 208** at the Department of Computer Science and Engineering, Green
University of Bangladesh.

## Key Features

-   **Text Input:** Enter the main text to search.
-   **Pattern Input:** Enter the pattern to find in the text.
-   **KMP Searching:** Search efficiently using the Knuth--Morris--Pratt
    algorithm.
-   **LPS Preprocessing:** Compute the LPS array to avoid repeated
    comparisons.
-   **Match Highlighting:** Visually mark the matched portion of the
    text.
-   **Match Positions:** Display the starting index of each occurrence
    using zero-based indexing.
-   **Search Statistics:** Show the total number of matches, total
    matched characters, text length, and match coverage.
-   **Input Validation:** Display a message if the text or pattern is
    empty.
-   **Clear Option:** Clear the input and output fields to perform
    another search.

## Technologies Used

  Technology      Purpose
  --------------- ------------------------------------------------------
  Java (JDK)      Application development and algorithm implementation
  Java Swing      Graphical user interface
  Eclipse IDE     Development environment
  KMP Algorithm   Efficient pattern searching

## How It Works

The application follows these steps:

1.  The user enters the main text and the pattern.
2.  The application checks that both input fields contain data.
3.  The `computeLPS()` method builds the LPS array for the pattern.
4.  The `KMPSearch()` method searches the text using the KMP algorithm.
5.  When a complete match is found, its starting index is stored.
6.  The matched text is highlighted in the output.
7.  The application displays the match positions and search statistics.

### Understanding the KMP Algorithm

KMP uses information from previous character comparisons instead of
restarting the pattern search from the beginning after every mismatch.

**LPS (Longest Proper Prefix which is also a Suffix):**

The LPS array stores, for each pattern position, the length of the
longest proper prefix that is also a suffix.

When a mismatch occurs: - If the pattern index is not zero, KMP uses the
LPS array to shift the pattern intelligently. - If the pattern index is
zero, the text index moves forward. - If the full pattern matches, the
starting position is recorded and the LPS array helps continue searching
for further matches, including overlapping matches.

**Time Complexity:**

Let: - `n` = length of the main text - `m` = length of the search
pattern

  Operation                 Time Complexity
  ------------------------- -----------------
  LPS array construction    O(m)
  KMP pattern searching     O(n)
  Overall time complexity   **O(n + m)**

The KMP algorithm is more efficient than the naive string matching
approach, whose worst-case time complexity is **O(n × m)**.

## Sample Input and Output

The following example is based on the project's provided execution
screenshots.

**Main Text**

``` text
ABABABACAD
```

**Pattern**

``` text
ABABAC
```

**Highlighted Result**

``` text
AB【ABABAC】AD
```

**Search Result**

``` text
Pattern: "ABABAC"
Pattern Length: 6 characters

Pattern FOUND 1 time(s)!

Match Positions (0-based index):
1. At index: 2

Statistics:
- Total matches: 1
- Total matched characters: 6
- Text length: 11 characters
- Match coverage: 54.55%
```

The pattern occurs once, starting at index `2` (the third character of
the text). The match coverage is calculated as:

`(Total matches × Pattern length / Text length) × 100`

For this example:

`(1 × 6 / 11) × 100 = 54.55%`

## Project Screenshots

Add the screenshots provided with the project to a folder named
`screenshots` in the repository. Use the following filenames so the
images appear correctly in this README.

### 1. Application Input Interface

![Application Input Interface](screenshots/input.png)

### 2. Highlighted Matching Text

![Highlighted Matching Text](screenshots/highlighted-output.png)

### 3. KMP Search Results and Statistics

![KMP Search Results](screenshots/search-results.png)

> **Note:** The screenshot images must be uploaded to the `screenshots`
> folder in your GitHub repository. The image links above will work
> after you add the files with these exact names.

## Getting Started

### Requirements

-   Java Development Kit (JDK)
-   Eclipse IDE or another Java IDE
-   A computer with a Java-supported environment

### Run the Project in Eclipse

1.  Clone or download this repository.
2.  Open Eclipse IDE.
3.  Import the project into your workspace.
4.  Make sure the JDK is configured.
5.  Locate the main Java class: `KMPMatcherGUI`.
6.  Run the class as a Java Application.
7.  Enter the main text and search pattern.
8.  Click **Search** to view the matching results.
9.  Click **Clear** to reset the fields.

> The report identifies `KMPMatcherGUI` as the main class. If your
> source file or package structure is different, use the corresponding
> class and package name from your actual project.

## Project Structure

A suggested repository structure is:

``` text
Pattern-Matching-Visualizer/
│
├── src/
│   └── KMPMatcherGUI.java
│
├── screenshots/
│   ├── input.png
│   ├── highlighted-output.png
│   └── search-results.png
│
└── README.md
```

The structure above is a suggested GitHub organization. Adjust it to
match the actual files in your project.

## Test Cases

The project report identifies the following test cases:

-   Multiple matches
-   No match
-   Full match
-   Empty input
-   Case sensitivity

## Limitations

-   No step-by-step algorithm animation.
-   The user interface has a simple design.
-   The available interface features are limited.
-   The current implementation supports a single search pattern at a
    time.

## Future Improvements

-   Add step-by-step KMP visualization and animation.
-   Improve the graphical user interface.
-   Add support for multiple search patterns.
-   Include additional pattern matching algorithms.
-   Add an option to export search results.

## Learning Outcomes

Through this project, learners can understand:

-   How string pattern matching works.
-   How the KMP algorithm reduces unnecessary comparisons.
-   How to construct and use an LPS array.
-   How to implement an algorithm in Java.
-   How to build a desktop GUI using Java Swing.
-   How to present algorithm results and performance statistics.

## Author

**Mushfiqur Rahman Pranto**\
Department of Computer Science and Engineering\
Green University of Bangladesh\
Student ID: `242002002`

**Course:** Algorithm Lab\
**Course Code:** CSE 208\
**Section:** 250_D2

------------------------------------------------------------------------

If you find this project useful for learning string matching and the KMP
algorithm, feel free to explore the code and improve the visualizer.
