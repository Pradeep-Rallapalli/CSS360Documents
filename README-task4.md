# Sprint #4: Analysis

## Overview
Each team member will contribute to the analysis of the Discord Bot. The goal is to identify security threats, test coverage, bad design, and technical debt in your bot. You may also work to close the gaps (complete unfinished features, add missing tests, improve Cyclomatic Complexity).  

**Tasks:** 
* TEAM:  
   - Complete a Security Analysis using STRIDE  
   - Create an draw a Threat Tree  
   - Create a v2.0 Tag in GitHub     
* INDIVIDUAL:
   - Compute Cyclomatic Complexity on your own personal code. (To simplify, you can focus on just two long functions.)    
   - Write Unit Tests (or have AI write Tests) if you haven't already.  
   - Evaluate Test coverage on the project. Copy and submit to Canvas only the numbers related to the code you delivered. If your code is *"untestable"*, provide an explanation for why that is.      

**Deliverables:**  
Your TEAM will have a `report.md` file in your project that has:  
* List of threats derived from doing a STRIDE Threat Analysis. You should have at least 20 threats. Note that these threats do not need to be anywhere near a real vulnerability.    
* **Required**: A picture of your HAND DRAWN Attack Tree (or Threat Tree).  
* **Optional**: In addition to the hand drawn tree, you may ALSO choose to convert your hand drawn tree into `mermaid` markup. You can use AI to interpret your drawing and convert it for you, or do it manually.  

In **Canvas**, each INDIVIDUAL will submit a document that includes:  
* Cyclomatic Complexity analysis on 2+ long functions.
   - Provide numbers.  
   - Explain whether you think these numbers are good or bad.  
   - Have AI help you rewrite the code to improve the complexity.  
   - After the rewrite, do you think the code is better? Less bug prone? More understandable?  
* Test Coverage Numbers  
   - Write Tests if needed  
   - Run a coverage test  
   - Delete lines that is not related to your own code  

## Fuzz Testing
You will use **property-based testing**: generate many varied inputs and check rules that should always hold. With `fast-check`, a failure is reduced to a smaller example that helps reveal the bug. [fast-check introduction](https://fast-check.dev/docs/introduction/getting-started/)

Your bot already uses Node's test runner, so it would fit into the existing `test` directory.

The process should be:

1. Install `fast-check` as a development dependency in Codespaces: `npm install --save-dev fast-check`.
2. Add a test file such as `test/fuzz.test.js`.
3. Generate inputs and assert expected behavior.
4. Run it with `node --test test/fuzz.test.js`, or include it in your existing `npm test`.
5. Use AI to help you identify useful targets and to create *useful* fuzz tests.  

**Choose the expected behavior first.** *"Never throws"* is often too broad: rejecting an invalid filename with an error is correct behavior. A useful fuzzer distinguishes expected rejection from crashes, corrupt data, or incorrect results.

Use temporary files, reset shared state between generated cases, and mock Discord requests so tests stay isolated. When a failure appears, use fast-check's reported seed and replay path to reproduce it, then keep the smallest failing example as a regression test. [Configuration](https://fast-check.dev/docs/configuration/)

### Stride's Bot Specifics
Useful targets in Stride's bot include:
| Target | Inputs to generate | Rule to check |
|---|---|---|
| Reminders | Messages, durations, timestamps | Valid durations produce the expected due time and preserve the message |
| Section selection | Server IDs and selection sequences | One server’s selection never changes another server’s selection |
| Section filenames | Unknown names and traversal strings | Only discovered CSV files can be selected |
| Command handlers | Missing options, empty text, unusual characters | Inputs receive a valid response or an intentional validation error |
| Polls | Vote, change-vote, and close sequences | Counts stay consistent and closed polls reject further votes |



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

