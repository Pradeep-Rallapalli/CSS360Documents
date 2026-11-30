# Period 4: Reading Reflections

## Summary
This section's overall the... blah 

### Slide Decks

* <a href="#3.7">3.7 Testing and Analysis</a> 
* <a href="#3.8">3.8 Code Reviews & Complexity</a>  
* <a href="#4.1">4.1 Facts & Falacies</a>  
* <a href="#4.2">4.2 Airport</a>  

### Reading

#### 3.8 Code Reviews & Complexity
* [Review this -- Inspections ](https://imwrightshardcode.com/2005/07/review-this-inspections/)  
* [10 Principles of a Good Code Review - DEV Community  (many are practices)](https://dev.to/codemouse92/10-principles-of-a-good-code-review-2eg)
* [What Are Code Reviews? Process & How It Works | Atlassian ](https://www.atlassian.com/agile/software-development/code-reviews)
* [What to look for in a code review | eng-practices](https://google.github.io/eng-practices/review/reviewer/looking-for.html)  

Optional:
* [My favorite principle for code quality | Path-Sensitive](https://www.pathsensitive.com/2018/02/making-bugs-impossible-illustrating.html) 
* [The 11 Aspects of Good Code | Path-Sensitive ](https://www.pathsensitive.com/2023/07/the-11-aspects-of-good-code.html) 

#### 4.1 Facts & Falacies
* [Revisiting The Facts and Fallacies of Software Engineering](https://blog.codinghorror.com/revisiting-the-facts-and-fallacies-of-software-engineering/) 
* [Facts and Fallacies of Software Engineering (O'Reilly Book)](https://learning.oreilly.com/library/view/facts-and-fallacies/0321117425/)
* [Laws of Software Engineering](https://lawsofsoftwareengineering.com/)  

#### 4.2 Airport  


<a id="3.7"></a>

## 3.7 Testing & Analysis 
This information comes from the Slide Deck.  

**According to Dijkstra, what can program testing show and what can it not show?**  
Dijkstra said testing can show the presence of bugs but never their absence, so passing tests do not prove a program is bug-free. Debugging is the separate process of finding and eliminating bugs once they are known.

**Verification vs validation: What's the difference?**  
Verification asks *"Are we building the product right?"* meaning the software conforms to its specification. Validation asks *"Are we building the right product?"* meaning the software does what the user really requires, which customers and users judge.

For example, let's say that a player of an electronic board game says, "I know this game has dice, players, and cards, but this is not the game I wanted." Is this a verification or a validation problem?   

It is a *validation* problem: the software may match its specification, but it is the wrong product for the user's real needs. A *verification* problem would be a game that fails to follow its own requirements, such as not giving an advantage when rolling doubles.

**Consider the componentents of a Bug. What do priority and severity mean, and how are they different?**  
Priority is the importance of fixing the bug, considering its reproducibility, how common it is, its impact, and so on. Severity is the impact on the user or business when the bug is hit, so a rare crash can have high severity but modest priority.

**What do regression tests do, and when are they most important?**  
Regression tests confirm that updates do not break existing functionality. They matter most whenever code changes, since a new change can accidentally break features that previously worked.

**What are a test scenario and a test case, and how do they differ for the requirement "Users can log in"?**  
A test scenario is a higher-level behavior to verify, such as "Given valid credentials, when the user logs in, then the dashboard is shown." A test case is the low-level, exact procedure, with detailed steps, inputs, preconditions, and expected results. In practice scenarios blur into test cases, so the distinction matters less than testing properly.

**What are white box, black box, and gray box testing?**  
*White box* testing is done from an internal perspective with access to the source code, while *black box* testing is done from an external perspective using public interfaces and entry points. In *gray box* testing the tester studies the requirements specification and talks with the developer to learn the code's internal structure.

**What is a gated check-in, and why would a team use one?**  
A gated check-in prevents code from being checked in to the main repository until the tests pass. Teams use it to keep broken code out of the main branch.

**There are _Equivalency Classes_ of test scenarios used categorize tests that are effectively the same. What are the typical classes:**
- **Positive** (input that results in true)  
- **Negative** (input that results in false)  
- **Edge** (empty, large, boundary--on the edges of the expected range)  
- **Exception** (input or environment that triggers an exception or is outside expected bounds).  

Thinking in these categories helps a tester cover different kinds of input.

**What are the three parts of a unit test's structure?**  
1. **Arrange**:  sets up the preconditions  
2. **Act**: invokes the code under test  
3. **Assert**: verifies the expected outcome (which may include catching expected exceptions).  

Note that one example of a poor test is one that only verifies that no exception was thrown. For more examples of good and bad tests, see [Practical Java: Test Guidelines.](https://java.mrstride.com/frameworks/good_tests.html)  

**Why are small, single-purpose unit tests better than tests that check many things at once?**  
When a test checks only one thing, a single failure points to a single, easy-to-identify bug. Tests that cover many things, like integration tests, make it harder to tell where the bug is, and tests that fail to be easy to use risk being turned off or ignored.

**What does test coverage include?**  
Complete and total coverage means that all code is executed, all code paths are executed, and all user scenarios are tested. A testing framework can provide code coverage statistics. In practice, it is highly unusually to have full and complete test coverage.  

**How do static analysis and dynamic analysis work, and what tools are examples of each?**  
Static analysis examines source code without executing it, detecting common errors with tools such as linters and compilers. Dynamic analysis examines the program while it runs, observing runtime behavior, memory usage, performance, and security flaws with tools such as profilers and fuzz testing.

**What is the purpose of Chaos Monkey, and why is it typically run in production?**  
Chaos Monkey, developed by Netflix, randomly shuts down servers or services to test how a system handles failure and recovers automatically. It is run in production so weaknesses show up in the real environment, which promotes resilient, fault-tolerant design but needs a carefully controlled setup.  


<a id="3.8"></a>
## 3.8 Code Reviews & Complexity  

There are two goals with Code Reviews:
1. Improve the Programmer (*Understanding Debt*)  
2. Improve the Code (*Technical Debt*)  

### Principles and Practices  
The table below helps draw out some principles and practices that dress both of the goals. It is intended to stretch your mind a bit--to pull you out of the mindset that all you need to do during a Code Review is to find a bug. In fact, finding a bug is quite low on the priority list of goals.  

| Principle | Example Practices |
|------------|------------|
| **Share knowledge and learn from others** | Ask questions; explain reasoning; discuss alternatives; use reviews as mentoring opportunities; document lessons learned. |
| **Be timely** | Review promptly; keep changes small; respond to follow-up comments quickly; avoid letting reviews sit for long periods. |
| **Be a team player** | Be respectful, humble, supportive, and collaborative; balance praise with critique; assume good intentions; avoid "gotcha" reviews. |
| **Focus on the code, not the person** | Use objective language; discuss the code rather than the developer; avoid blame; frame comments as observations or questions. |
| **Look for long-term maintainability** | Evaluate technical debt; assess scalability and extensibility; consider future maintenance costs; review architectural impacts. |
| **Ensure adequate testing** | Request test coverage; verify tests for new functionality; review test quality; ensure bugs are accompanied by regression tests. |
| **Use frameworks and libraries appropriately** | Identify misuse of APIs; ensure adherence to framework conventions; verify secure and maintainable usage patterns. |
| **Follow standards and conventions** | Enforce coding standards; check naming conventions; verify documentation updates; require comments that explain *why* rather than *what*. |
| **Keep reviews focused and effective** | Limit review size; prioritize logic and design before style; automate formatting and linting checks; use clear review guidelines. |
| **Maintain code quality and simplicity** | Identify poor design; reduce unnecessary complexity; eliminate duplication; improve readability; challenge overengineering. |
| **Ensure correctness, reliability and security** | Find bugs; verify behavior; check edge cases; validate error handling; follow Security Principles; review production impact; test changes when appropriate. |

### In the world of AI

None of the above goes away with AI. However, with the advent of AI, the focus can shift. The traditional view of code review **was**:

> Humans write code. Reviewers find the mistakes, weaknesses & omissions.

With AI-generated code, a growing portion of the code was not written line-by-line by the developer. The reviewer's job **now becomes**:

> AI writes code. Humans determine whether the solution should exist, whether it is *appropriate*, and whether it is maintainable.

That shifts emphasis from implementation details toward understanding and ownership.

Some tasks are now *less* central, though *not unimportant*:  catching simple syntax errors, detecting obvious bugs, enforcing formatting conventions, checking naming consistency, verifying style-guide compliance, detecting missing null checks and boilerplate guard clauses. This is because AI tools, linters, static analyzers, and automated tests are increasingly effective at those tasks.

The following becomes even **more** important:  
1. **Ensure understanding an ownership**: A developer should never approve code that they cannot explain. In the past it was generally safe to assume that the developer wrote the code and therefore understands it. No longer!! AI can generate correct-looking solutions that developers accept without comprehension. That creates **understanding debt**.  
2. **Protect architectural integrity**: AI often produces locally reasonable code while missing broader architectural concerns.  
3. **Preserve simplicity**: AI tends to over-engineer.  
4. **Protect maintainability**: AI's code can be technically correct while increasing future maintenance costs. Reviewers should evaluate: readability, clarity, discoverability, consistency with existing patterns, ease of debugging. 
5. **Ensure security**: AI occasionally introduces insecure approaches that appear legitimate.
6. **Ensure effective tests**: The focus shifts from, "*Are there tests?*" to *"Do these tests effectively demonstrate that the AI-generated solution is actually correct?"*  AI can generate large volumes of tests that merely exercise code without validating behavior.

For an AI-assisted world, the center of gravity moves:
|from|to|
|----|--|
|finding coding mistakes|evaluating decisions, understanding, and long-term consequences|  

AI is becoming increasingly good at writing code. It is still much less reliable at deciding which code should exist in the first place and how that code fits into a larger system. Those are the areas where code reviews provide the most value today.  

### Code Review Comments

Strong code review comments usually:
1. Focus on the code, not the person
   - "This method is difficult to understand"
   - Not: "You wrote confusing code"

2. Ask questions when appropriate
   - "What was the reasoning behind this approach?"
   - Not: "This is obviously wrong"

3. Offer actionable suggestions
   - Suggest refactoring, renaming, documentation, or testing
   - Avoid vague criticism

4. Support knowledge sharing
   - Explain concerns and tradeoffs
   - Encourage discussion instead of issuing commands

5. Maintain a respectful, collaborative tone
   - Assume good intentions
   - Avoid sarcasm, blame, and personal attacks

6. Balance praise with critique
   - Recognize good decisions when they occur
   - Reviews should improve code and strengthen team relationships

### Sample Comments
In this section, we focus on the **voice** of the comments. Here w provide some sample code review comments, evaluate the voice and how appropriate it is (or is not), and then provide a possible rewrite. 

**"This code looks like it was written by an utter beginner. It's riddled with spaghetti code and deserves a total rewrite."**  
* **Bad**: Attacks the developer rather than discussing the code. Uses insulting language and provides no actionable guidance.  
* **Possible rewrite:** "This method is difficult to follow because the logic is spread across several nested conditionals. Could we discuss ways to simplify the control flow or break the logic into smaller methods?"  


**"Could you explain why you chose a linked list here instead of an ArrayList? I'm curious about the tradeoffs."**
* **Good**: Respectful, asks a question, encourages knowledge sharing.  
* *No rewrite needed.*  

**"This variable name is terrible."**   
* **Bad**: Vague and unhelpful. Focuses on criticism without guidance.  
* **Possible rewrite:** "The variable name x doesn't clearly communicate its purpose. Would a name like studentCount make the intent easier to understand?"   


**"You clearly didn't test this code."**  
* **Bad**: Assumes developer behavior and assigns blame. 
* **Possible rewrite:** "I noticed a case where the method throws an exception when the input is null. Was this scenario included in testing?"  


**"Nice work. The method names make the code easy to follow."**    
* **Good**: Specific praise that reinforces good practices. 
* *No rewrite needed.*  


**"Why would anyone write a loop like this?"** 
* **Bad**: Sarcastic and disrespectful. 
* **Possible rewrite:** "I found the loop a little difficult to follow. Could it be simplified using a helper method or a collection operation?"  

**"I think this code may have duplicated logic. Could we extract a helper method to reduce repetition?"**  
* **Good**: Focuses on the code and proposes a constructive improvement. 
* *No rewrite needed.*  

**"This is wrong."**   
* **Bad**: Provides no explanation or guidance.  
* **Possible rewrite:** "The calculation appears to produce incorrect results when the input is negative. Could we review that case together?"  

**"This pull request is way too big."**  
* **Partially Good**: Raises a valid concern, but lacks guidance.  
* **Possible rewrite:** "This review is challenging because it contains many unrelated changes. For future work, could we consider splitting large changes into smaller pull requests?" 


### Cyclomatic \& Congitive Complexity 
**Cyclomatic complexity**  
Developed by Thomas McCabe in 1976 in his paper, ["A complexity measure"](https://ieeexplore.ieee.org/document/7725232), Cyclomatic Complexity is a software metric that measures the number of linearly independent paths through a method or function, giving an indication of its complexity. The metric is objective, avoiding subjective viewpoints, which makes the metric quite valuable. Some literature says that higher complexity indicates that the method is harder to understand and maintain, but there is another metric we can use for that--Cognitive Complexity. While hard-to-read code will likely have a high cycolomatic complexity, easy-to-read code may also have high cyclomatic complexity. A better use of the Cyclomatic Complexity metric is as **an indicator of how many tests the code needs**. 

**Cognitive Complexity** 
Cognitive complexity is a metric that quantifies the mental effort developers need to understand and maintain code. Unlike traditional metrics like cyclomatic complexity, which count execution paths, cognitive complexity emphasizes human comprehension, accounting for factors such as control flow, nesting depth, and code readability. It captures both structural intricacies and the psychological load imposed on developers when reasoning about code.  

#### Calculating Cyclomatic Complexity
The formal definition comes from graph theory: `M = E - N + 2P`, where `E` is the number of edges in the control-flow graph, `N` the number of nodes, and `P` the number of connected components (almost always 1 for a single function). In practice, no tool builds an explicit graph anymore - they walk the abstract syntax tree and increment a counter for every decision point: `if`, `else` `if`, `for`, `while`, `case`, `switch`, ternary expressions, and boolean operators (`&&`, `||`) inside a condition. A function with zero branches starts at 1; each additional decision point adds one.

> The simple "decisions + 1" rule is often used: **V(G)=Number of decision points+1**. This simpler definition is often taught in introductory software engineering courses.The rule assumes a straightforward control structure, which will be true in most cases.  

<figure style="margin: 2rem 0; padding: 1rem; background-color: #fff; border-radius: .5rem; display:flex; justify-content:center; flex-direction:column; align-items:center;"><svg viewBox="0 0 700 240" xmlns="http://www.w3.org/2000/svg" font-family="system-ui, sans-serif" role="img" aria-label="Diagram showing a function's control flow graph with branch points, each adding one to the cyclomatic complexity count starting from a base of 1" style="display: block; width: 100%; max-width: 700px; height: auto; overflow: visible;"><circle cx="60" cy="40" r="16" style="fill:oklch(88.2% .059 254.128); stroke:oklch(62.3% .214 259.815);" stroke-width="1.5"></circle><text x="60" y="45" text-anchor="middle" font-size="11" font-weight="700" style="fill:oklch(42.4% .199 265.638);">1</text><text x="60" y="70" text-anchor="middle" font-size="10" style="fill:oklch(44.6% .03 256.802);">start</text><line x1="76" y1="40" x2="150" y2="40" style="stroke:oklch(70.7% .022 261.325);" stroke-width="2" marker-end="url(#arrowc)"></line><rect x="150" y="20" width="90" height="40" rx="8" style="fill:oklch(96.2% .059 95.617); stroke:oklch(76.9% .188 70.08);" stroke-width="1.5"></rect><text x="195" y="44" text-anchor="middle" font-size="11" font-weight="600" style="fill:oklch(55.5% .163 48.998);">if (a)</text><line x1="240" y1="40" x2="310" y2="40" style="stroke:oklch(70.7% .022 261.325);" stroke-width="2" marker-end="url(#arrowc)"></line><text x="275" y="30" text-anchor="middle" font-size="10" font-weight="700" style="fill:oklch(66.6% .179 58.318);">+1</text><rect x="310" y="20" width="90" height="40" rx="8" style="fill:oklch(96.2% .059 95.617); stroke:oklch(76.9% .188 70.08);" stroke-width="1.5"></rect><text x="355" y="44" text-anchor="middle" font-size="11" font-weight="600" style="fill:oklch(55.5% .163 48.998);">for (i)</text><line x1="400" y1="40" x2="470" y2="40" style="stroke:oklch(70.7% .022 261.325);" stroke-width="2" marker-end="url(#arrowc)"></line><text x="435" y="30" text-anchor="middle" font-size="10" font-weight="700" style="fill:oklch(66.6% .179 58.318);">+1</text><rect x="470" y="20" width="110" height="40" rx="8" style="fill:oklch(96.2% .059 95.617); stroke:oklch(76.9% .188 70.08);" stroke-width="1.5"></rect><text x="525" y="44" text-anchor="middle" font-size="11" font-weight="600" style="fill:oklch(55.5% .163 48.998);">case x, y</text><line x1="580" y1="40" x2="640" y2="40" style="stroke:oklch(70.7% .022 261.325);" stroke-width="2" marker-end="url(#arrowc)"></line><text x="610" y="30" text-anchor="middle" font-size="10" font-weight="700" style="fill:oklch(66.6% .179 58.318);">+2</text><circle cx="660" cy="40" r="20" style="fill:oklch(93.6% .032 17.717); stroke:oklch(63.7% .237 25.331);" stroke-width="2"></circle><text x="660" y="45" text-anchor="middle" font-size="13" font-weight="700" style="fill:oklch(50.5% .213 27.518);">6</text><text x="350" y="130" text-anchor="middle" font-size="14" style="fill:oklch(44.6% .03 256.802);">Base of 1, plus one for each decision point along the way</text><rect x="150" y="160" width="130" height="50" rx="8" style="fill:oklch(97.9% .021 166.113); stroke:oklch(76.5% .177 163.223);" stroke-width="1"></rect><text x="215" y="182" text-anchor="middle" font-size="10" font-weight="700" style="fill:oklch(50.8% .118 165.612);">1-10</text><text x="215" y="198" text-anchor="middle" font-size="9" style="fill:oklch(44.6% .03 256.802);">simple</text><rect x="290" y="160" width="130" height="50" rx="8" style="fill:oklch(98.7% .022 95.277); stroke:oklch(82.8% .189 84.429);" stroke-width="1"></rect><text x="355" y="182" text-anchor="middle" font-size="10" font-weight="700" style="fill:oklch(55.5% .163 48.998);">11-20</text><text x="355" y="198" text-anchor="middle" font-size="9" style="fill:oklch(44.6% .03 256.802);">moderate</text><rect x="430" y="160" width="130" height="50" rx="8" style="fill:oklch(98% .016 73.684); stroke:oklch(75% .183 55.934);" stroke-width="1"></rect><text x="495" y="182" text-anchor="middle" font-size="10" font-weight="700" style="fill:oklch(55.3% .195 38.402);">21-50</text><text x="495" y="198" text-anchor="middle" font-size="9" style="fill:oklch(44.6% .03 256.802);">complex</text><rect x="570" y="160" width="110" height="50" rx="8" style="fill:oklch(97.1% .013 17.38); stroke:oklch(70.4% .191 22.216);" stroke-width="1"></rect><text x="625" y="182" text-anchor="middle" font-size="10" font-weight="700" style="fill:oklch(50.5% .213 27.518);">50+</text><text x="625" y="198" text-anchor="middle" font-size="9" style="fill:oklch(44.6% .03 256.802);">untestable</text><defs><marker id="arrowc" markerWidth="8" markerHeight="8" refX="4" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" style="fill:oklch(70.7% .022 261.325);"></path></marker></defs></svg><figcaption style="text-align:center; font-size: .875rem; line-height: 1.42857143; color:oklch(55.1% .027 264.364); margin-top: .5rem;">Each decision point adds to the count; the widely used bands run from "simple" to "effectively untestable" as the score climbs.</figcaption></figure>

Example:
```java
public int f(int x, int y) {
	if (x > 0 && y > 0) {   // decision(s)
    	return x + y;
	} else {
    	return 0;
	}
}
```
V(G) = 2 or 3, depending on the convention used.  

**Convention 1:** Count only control-flow statements
```
Base complexity = 1
`if` = +1
Cyclomatic Complexity = 2
```

**Convention 2:** Count boolean operators (&&, ||) as additional decisions  
```
Base complexity = 1
`if` = +1  
`&&` = +1 (because it introduces another independent condition)  
Cyclomatic Complexity = 3   
```
#### Cognitive Complexity
Cognitive Complexity is a software metric that estimates how difficult code is for a person to read, understand, and reason about. Unlike Cyclomatic Complexity, which measures the number of possible execution paths through a program, Cognitive Complexity focuses on the mental effort required to follow the logic. Code becomes more cognitively complex when it contains deeply nested conditionals, loops within loops, complicated branching structures, or other constructs that force readers to keep track of multiple levels of logic at the same time.  

Cognitive Complexity is calculated using a set of rules that assign points to control-flow structures such as if statements, loops, and exception handling blocks, with additional penalties for nesting. As a result, two methods can have the same Cyclomatic Complexity but different Cognitive Complexity scores if one is significantly harder to understand. Developers use Cognitive Complexity as an indicator of maintainability because code with lower cognitive complexity is generally easier to review, debug, test, and modify. While no metric can perfectly measure readability, Cognitive Complexity provides a useful way to identify methods that may benefit from simplification or refactoring.  

<a id="4.1"></a>
## 4.1 Facts & Falacies 

TODO!!!

<a id="4.2"></a>
## 4.2 Airport 

TODO!!!

