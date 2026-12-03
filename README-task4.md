# Sprint #4: Analysis

## Overview
Each team member will contribute to the analysis of the Discord Bot. The goal is to identify security threats, test coverage, bad design, and technical debt in your bot. You may also work to close the gaps (complete unfinished features, add missing tests, improve Cyclomatic Complexity).  

**Tasks:** 
* TEAM:  
   - Complete a Security Analysis using STRIDE  
   - Create and draw a Threat Tree  
   - Create a v2.0 Tag with Release Notes in GitHub     
* INDIVIDUAL:
   - Compute Complexity Analysis on your own personal code.      
   - Write Unit Tests (or have AI write Tests) if you haven't already.  
   - Evaluate Test coverage on the project. Copy and submit to Canvas only the numbers related to the code you delivered. If your code is *"untestable"*, provide an explanation for why that is.  
   - Use AI to implement Fuzz tests of your contributions. If your contributions cannot be Fuzz Tested, provide an explanation for why that is. Otherwise, copy and submit to Canvas two things:  
      - The `fuzz.test.js` file that does the testing.
      - The output generated from running the tests.    

**Deliverables:**  
Your TEAM will have a `report.md` file in your project that has:  
* List of threats derived from doing a STRIDE Threat Analysis. You should have at least 20 threats. Note that these threats do not need to be anywhere near a real vulnerability.    
* **Required**: A picture of your HAND DRAWN Attack Tree (or Threat Tree).  
* **Optional**: In addition to the hand drawn tree, you may ALSO choose to convert your hand drawn tree into `mermaid` markup. You can use AI to interpret your drawing and convert it for you, or do it manually.  

> *Use Template*: There is a Template document in Canvas to help with this Individual work. There is also an example document.  

In **Canvas**, each INDIVIDUAL will submit a document that includes:  
* Complexity Analysis on your *longest function*  
   - Provide the `Cyclomatic Complexity` number and the category (Simple, Moderate, Complex, Unstable). Show the math that shows how you arrived at the number.    
   - Have AI conduct a *subjective* `Cognitive Complexity` Analysis of the function.  
   - Have AI help you rewrite the code to improve the complexity.  
   - After the rewrite, reflect on the new code. Do you think the code is better? Less bug prone? More understandable?  
* Test Coverage Numbers  
   - Write tests if needed  
   - Run a coverage test  
   - Delete lines that is not related to your own code  
* Fuzz Test Results  
   - Have AI help you implement Fuzz Tests
   - Run your tests and include the output


## Tests
* You should have a folder named `test`.   
* Files in that folder that have tests should be named: `*.test.js`.   
* run the tests with `node --test` in the terminal window.  

```javascript
import test from 'node:test';
import assert from 'node:assert/strict';

import {
  myMethodToTest,
} from '../commands/my_command.js';

test('sample test of myMethodToTest', () => {
  assert.equal(myMethodToTest(), 1);
});
```

You could also modify `package.json` to have:
```json
"scripts": {
  "test": "node --test",
  "test:coverage": "node --test --experimental-test-coverage"
}
```
The code coverage feature is an experimental feature available in node version 20+.  

Then you can do: `npm run test:coverage` or just `npm test`.

### Example Coverage Report
Each student will submit their own report. Generate a full report (as shown below), and then delete the lines that you did not contribute to.  

```
ℹ duration_ms 545.416
ℹ start of coverage report
ℹ -----------------------------------------------------------------------------
ℹ file             | line % | branch % | funcs % | uncovered lines
ℹ -----------------------------------------------------------------------------
ℹ commands         |        |          |         | 
ℹ  coldcall.js     |  68.40 |    75.44 |   92.86 | 63-64 71-72 112-113 138-14…
ℹ  credit.js       |  52.80 |    78.57 |   55.56 | 27-35 43-50 130-168 175-20…
ℹ  dad.js          |  78.50 |    66.67 |   90.00 | 22-23 34-35 49-50 68-69 93…
ℹ  poll.js         |  33.80 |   100.00 |   21.05 | 64-72 74-76 141-153 155-16…
ℹ  score.js        |  39.24 |   100.00 |    0.00 | 29-37 39-41 44-79
ℹ  setsection.js   |  47.66 |    60.00 |   40.00 | 18-26 30-37 40-47 75-80 83…
ℹ services         |        |          |         | 
ℹ  polls.js        |  88.50 |    76.92 |   98.08 | 19-20 27-28 67-68 70-71 74…
ℹ  reminders.js    |  59.09 |    53.33 |   58.33 | 23-24 31-33 57-61 70-85 88…
ℹ  sections.js     |  90.36 |    68.18 |  100.00 | 11-12 29-30 40-41 51-52
ℹ utils.js         |  33.33 |   100.00 |    0.00 | 12-33
ℹ -----------------------------------------------------------------------------
ℹ all files        |  60.79 |    74.55 |   76.35 | 
ℹ -----------------------------------------------------------------------------
ℹ end of coverage report
``` 
### Explanation of Code Coverage
Each column measures a different aspect of what your tests execute:

| Column | What it measures | What a gap suggests |
|---|---|---|
| **Line** | Percentage of executable source lines run during tests. | Some code has never been exercised. |
| **Branch** | Percentage of alternative execution paths exercised, such as both outcomes of an `if`. | Tests may cover the normal case but miss errors, boundaries, or other choices. |
| **Funcs** | Percentage of functions called at least once. | Some functions have never been exercised. |

For example:

```js
function divide(a, b) {
  if (b === 0) {
    throw new Error('Cannot divide by zero');
  }
  return a / b;
}
```

Testing only `divide(10, 2)` gives **100% function coverage**, because the function was called. Line coverage is incomplete because the `throw` never runs. Branch coverage is incomplete because the zero-denominator path was never taken.

**Function coverage is the most basic:** it shows that a function was entered, but says little about what happened inside.

**Line coverage is a useful baseline:** it reveals untested code, but high coverage can hide untested decisions.

**Branch coverage is generally the most revealing of these three**, especially for validation-heavy code such as `createPoll`. Testing valid input alone misses the rejection paths for invalid names, answer counts, indexes, and timeouts.

None measures whether the tests make good assertions. Even 100% in all three can miss incorrect results or important input combinations. Prioritize meaningful checks of critical behavior, then use coverage to find gaps.  

These tests do NOT include a **Path coverage** which measures the percentage of distinct execution paths through a function that tests exercise. 

Branch coverage checks that each decision’s outcomes have been exercised. Path coverage goes further by checking combinations of those outcomes. For example, two independent `if` statements can produce four paths; tests could cover both outcomes of each statement without covering all four combinations.

Path coverage is more demanding, but **often impractical**: the number of paths grows rapidly, loops can create unlimited paths, and some combinations are impossible. That’s why coverage tools commonly report line, branch, and function coverage instead.  

## Fuzz Testing
Use AI to help you complete the following.  

You will use **property-based testing**: generate many varied inputs and check rules that should always hold. With `fast-check`, a failure is reduced to a smaller example that helps reveal the bug. [fast-check introduction](https://fast-check.dev/docs/introduction/getting-started/)

Your bot should alread use Node's test runner with a `test` directory. You should create a `test/fuss.test.js` file.

The process should be:

1. Install `fast-check` as a development dependency in Codespaces: `npm install --save-dev fast-check`.
2. Add a test file such as `test/fuzz.test.js`.
3. Generate inputs and assert expected behavior.
4. Run it with `node --test test/fuzz.test.js`, or include it in your existing `npm test`.
5. Use AI to help you identify useful targets and to create *useful* fuzz tests.  

**Choose the expected behavior first.** *"Never throws"* is often too broad: rejecting an invalid filename with an error is correct behavior. A useful fuzzer distinguishes expected rejection from crashes, corrupt data, or incorrect results.

Use temporary files, reset shared state between generated cases, and mock Discord requests so tests stay isolated. When a failure appears, use fast-check's reported seed and replay path to reproduce it, then keep the smallest failing example as a regression test. [Configuration](https://fast-check.dev/docs/configuration/)

#### Example Fuzz Test Output

```
PS C:\Users\jstride\git\discord-stride-bot> npm run test:fuzz    

> discord-bot-starter-js@1.0.0 test:fuzz
> node --test test/fuzz.test.js

✔ fuzz: reminders preserve text and timing through storage and removal (428.0033ms)
✔ fuzz: section selection sequences remain isolated by server (764.5394ms)
✔ fuzz: unknown section filenames are rejected without changing selection (337.1512ms)
✔ fuzz: poll vote/reset sequences match independent counts and scores (2129.7839ms)
✔ fuzz: invalid poll selections never change stored votes or scores (276.1059ms)
✔ fuzz: reminder command rejects missing and malformed durations (1.2069ms)
ℹ tests 6
ℹ suites 0
ℹ pass 6
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 4083.6056
```
## Extras
If we had time, we could do the following, but these are NOT required:  
   - Examine your code for technical debt and code smells.  
   - Assess the cyclomatic complexity of all the methods in your bot.  
   - Measure your cohesion and coupling (architecture diagrams might help with this).  

   - Write a fuzzer to try to break functionality in your bot (see Fast-check for a short intro to running fast-check tests in Codespaces).  
   - Smoke test. If you don't have one already, write a test that will call all the major functions in your bot and verify that core features are working.  
   - Implement continuous integration / continuous deployment for your bot.  


**Tips for Finding Gaps:**
* Think about how your bot has been used so far. What did your testers say? Did anyone try anything that didn't work or wasn't supported? Maybe that's a bug or feature request?  
* Think back to when you were writing the bot. Did you cut any corners or implement something quick and dirty, planning to come back to it later?  
* Think like a bad actor: what happens if you try to break your bot?
* Feel free to use AI tools as a tutor or source for debugging any issues that come up, however you are responsible for the content you turn in.  

## Mermaid Example
```mermaid
flowchart TD
    A["Goal: Steal User Credentials"] 
    A --> B{"OR Gate"}
    B -->|Phishing| C["Send Malicious Email"]
    B -->|Credential Stuffing| D["Try Common Passwords"]
    C --> E["Trick User to Click Link"]
    D --> F["Automated Attack"]
    E --> G["Capture Credentials"]
    F --> G
```

## Q & A
**1. Discuss the differences in `orig` and `modular-architecture`. Are the differences considered "architectural" or "design" in nature? Is modular better? Why?**  

*Are the differences architectural or design?*   
**BOTH!!** — If we focus on the **Discord Bot** itself, this would clearly be **Architectural** because this is a fundamental structural reorganization of the entire bot code, not just implementation details of a single command. However, if you look at **Discord** as a whole, at a higher level--where we have the Discord Platform, Discord Application, JSON communication protocols defined over HTTPS, with a browser or a Discord application--then the Discord Bot is a small portion of the overall architecture. In which case, file organization and modular structure looks more like Design.  

> Truth be told, it doesn't really matter that much. Call it whatever you want. :-)  

**Modular is significantly better** because:

1. **Low coupling**: Commands don't interfere with each other
2. **High cohesion**: Each command is self-contained
3. **Reduced merge conflicts**: Multiple developers can work in parallel
4. **Smaller cognitive load**: Developers understand less code to make changes
5. **Fewer bugs**: Isolation prevents accidental side effects
6. **Better scalability**: Adding features doesn't require editing existing files

The monolithic approach works fine for a small, single-developer prototype, but the modular approach is the correct choice for any project that will grow or be maintained by multiple people.

