# TextEngine

An interactive **C++14** command-line autocomplete and spell checker built on a Trie and Levenshtein edit distance, using only the standard library.

![C++14](https://img.shields.io/badge/C%2B%2B-14-00599C?logo=cplusplus&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

## Features

- **Autocomplete:** up to 5 completions for a prefix, ranked by frequency.
- **Spell check:** words within edit distance 2, closest first (up to 10 shown).
- **Usage-based ranking:** selecting a suggestion or checking a known word raises its frequency.
- **Persistence:** new words and updated frequencies are saved on exit.
- **Case-insensitive** matching for ASCII text.

## Build and run

**Requirements:** a C++14 compiler such as `g++` or `clang++`.

```bash
git clone https://github.com/mehta-aryan/TextEngine.git
cd TextEngine
g++ -std=c++14 -O2 main.cpp trie.cpp editdistance.cpp -o textengine
./textengine
```

Run it from the repository root, because it loads `dictionary.txt` from the current directory.

## Usage

| Menu option | Action |
|---|---|
| `1` | Autocomplete a prefix |
| `2` | Check a word; if unknown, pick a suggestion or enter `0` to add it |
| `3` | Add a new word |
| `4` | Save the dictionary and exit |

```text
Choice: 1

Enter prefix: app

--- Results ---
Suggestions for 'app':
  1. apple (freq: 950)
  2. application (freq: 900)
  3. apply (freq: 850)
  4. approximate (freq: 800)

Select a suggestion (1-4) or 0 to skip:
```

The dictionary holds one `word frequency` pair per line:

```text
algorithm 980
apple 950
```

## How it works

```mermaid
flowchart LR
    D["dictionary.txt"] --> T["Trie"]
    P["Prefix"] --> T
    T -->|DFS over subtree| R["Sort by frequency"]
    W["Unknown word"] --> E["Edit distance against<br/>every stored word"]
    T --> E
    E --> S["Filter at distance 2 or less"]
```

Each Trie node stores its children in an `unordered_map`, along with an end-of-word flag and a frequency. Edit distance uses two rolling DP rows sized to the shorter word, not a full matrix.

| File | Responsibility |
|---|---|
| `Trie.h`, `trie.cpp` | Insert, search, autocomplete, suggestions and saving |
| `editdistance.cpp` | Levenshtein distance |
| `main.cpp` | Dictionary loading and interactive menu |

## Complexity

| Operation | Time |
|---|---|
| Insert, search | O(m) average |
| Autocomplete | O(m + s + r log r), plus the cost of building candidate strings |
| Spell check of an unknown word | O(N · m · n), plus sorting matches |

*m* is the input length, *n* a dictionary word length, *N* the number of words, *s* the nodes under the prefix and *r* the matching words. Edit distance uses O(min(m, n)) space.

## Testing

There is no automated test suite. The menu prints the elapsed time of each query for manual checks.

## Limitations

- Spell checking scans the whole dictionary.
- Suggestions at the same edit distance are not ranked by frequency.
- Changes are lost unless you exit through option `4`, which rewrites the file in alphabetical order.
- End-of-input (`Ctrl+D`) is not handled and leaves the menu looping.

## License

MIT. See [LICENSE](LICENSE).