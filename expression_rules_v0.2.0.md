# Node Expression Syntax Guide - Updated 09.16.2025
Every agent needs to end with a control node. There can only be one control node. The control node's output updates roll, pitch, yaw, throttle, and aux1. When you start an agent, each node is evaluated until the control node sends the roll, pitch, yaw, throttle and aux1 commands. This process happens in a loop until the agent is complete.

## Values

| Type            | Example(s)                 | Notes                                   |
| --------------- | -------------------------- | --------------------------------------- |
| **Numbers**     | `1`, `3.14`, `-2`, `1e-3`  | Standard numeric formats                |
| **Constants**   | `pi`, `PI`                 | Case-insensitive                        |
| **Variables**   | `throttle`, `roll`, `aux1` | Any parameter from node’s parameter map |
| **Special var** | `time`                     | Runtime seconds                         |

---

## Operators

| Category        | Symbols             | Notes                               |
| --------------- | ------------------- | ----------------------------------- |
| **Arithmetic**  | `+ - * /`           | Use parentheses `(...)`             |
| **Comparisons** | `< > <= >= == !=`   | Return `1.0` (true) / `0.0` (false) |
| **Logical**     | `&&`, `\|\|`        | Non-zero = true                     |
| **Precedence**  | Standard math rules | Use parentheses to group            |

---

## Functions

| Category        | Functions                                                                                                                      | Notes                       |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------------------- |
| **Math**        | `sin(x)`, `cos(x)`, `tan(x)`<br>`sqrt(x)`, `abs(x)`, `floor(x)`, `ceil(x)`, `sign(x)`                                          | Standard math functions     |
| **Conditional** | `if(condition, true_val, false_val)`                                                                                           | Works like ternary operator |
| **Random**      | `rand()` → `[0,1]` uniform<br>`randn()` → normal `(0,1)`<br>`randint(n)` → integer `[0,n-1]`<br>`randrange(n)` → float `[0,n]` | Random utilities            |

---

## Control Outputs

| Type       | Example                                                             |
| ---------- | ------------------------------------------------------------------- |
| **Single** | `roll = 1500`                                                       |
| **Multi**  | `roll = 1500; pitch = 1200; yaw = 800; throttle = 300; aux1 = 1600` |

**Notes**

* Multiple assignments → executed as-is
* Single assignment → compiled using RHS expression only

---

## Errors (Fail Compilation/Eval)

* Unmatched parentheses
* Division by zero
* Unknown function or wrong arg count
* Empty expression

---

## Examples

| Category          | Expression Example                                     |
| ----------------- | ------------------------------------------------------ |
| **Math**          | `0.5 * (sin(time * 2.0) + 1) * 2000`                   |
| **Logic/Compare** | `if(time > 300 && parameter == 1, 1, 0)`                |
| **Randomized**    | `992 + randrange(50)`                                  |
| **Control block** | `roll = 1500; pitch = 1200; yaw = 900; throttle = 300; aux1 = 1800;` |

---
Logic statements work with outputs as well. For example
`roll = if(time > 300 && parameter == 1, 1, 0); pitch = 1200; yaw = 900; throttle = 300;`
