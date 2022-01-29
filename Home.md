# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Sample homework | Simple cpp tasks | 0. Build succeeded | ✔ |
|  |  | 0. Style errors | ✘ |
|  |  | Input output test | ✔ |
|  |  | String output test | ✔ |
|  |  | Wrong output fail | ✘ |

## Encountered errors
### `[Sample homework][Simple cpp tasks][0. Style errors]:`

*stderr*:
```apiblueprint
./main.cpp:11:  Could not find a newline character at the end of the file.  [whitespace/ending_newline] [5]

```
*stdout*:
```
Done processing ./main.cpp
Category 'whitespace/ending_newline' errors found: 1
Total errors found: 1

```
--------
### `[Sample homework][Simple cpp tasks][Wrong output fail]:`

*stderr*:
```apiblueprint
Given input: ''
Your output 'This is a long test output that we expect to be produced by the code. We will compare the ouput to this EXACTLY.'
Expected output: 'Unexpected output.'
```
*stdout*:
```
This is a long test output that we expect to be produced by the code. We will compare the ouput to this EXACTLY.

```
--------
--------
With 💙 from homework bot 🤖
