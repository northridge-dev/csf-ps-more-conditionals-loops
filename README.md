# Problem Set: Simulations

## Spec

For this problem set, you'll write 3 programs. Each simulates a game or process.
Rather than passing tests, you'll record your results in `results.md`. Both your
code and your answers in `results.md` will be assessed.

### Pepys Problem

In 1693 Samuel Pepys asked Isaac Newton which is more likely: getting 1 at least
once when rolling a fair six-sided die six times or getting 1 at least twice
when rolling it 12 times. In `Pepys.java`, write a program that could have
provided Newton with a quick answer. Your program should take a command-line
argument that sets the number of times the game should be simulated.

### Let's Make a Deal

In the game show Let’s Make a Deal, a contestant is presented with three doors.
Behind one of them is a valuable prize. After the contestant chooses a door, the
host opens one of the other two doors (never revealing the prize, of course).
The contestant is then given the opportunity to switch to the other unopened
door. Should the contestant do so? Intuitively, it might seem that the
contestant’s initial choice door and the other unopened door are equally likely
to contain the prize, so there would be no incentive to switch. Write a program
in `MakeADeal.java` to test this intuition by simulation.

### Population Growth

In `PopulationGrowth.java`, write a program to study the following simple model
for population growth, which might be applied to study ﬁsh in a pond, bacteria
in a test tube, or any of a host of similar situations. We suppose that the
population ranges from 0 (extinct) to 1 (maximum population that can be
sustained). If the population at generation `g` is `x`, then we suppose the
population at generation `g + 1` to be `r * x * (1 - x)`, where the argument
`r`, known as the _fecundity parameter_, controls the rate of growth.

`results.md` includes several scenarios to simulate. If your program accepts the
initial population, fecundity parameter, and the number of genreations as
command-line arguments, it will be easier to run all these experiments. It will
also help if you print for each generation the generation number, the new
population, and how the population has changed from the previous generation.

## How To...

### Compile

For example, `javac <ClassName>.java`. If the compiler succeeds, it will produce
a new file, `<ClassName>.class`.

### Execute Compiled Programs

For example, `java <ClassName> [args...]`.

### Run Test Suites

No tests in this problem set.

### Submit the Problem Set

**Be sure you have completed `results.md`. `{}` indicates where your results and
answers should be recorded. When you're finished, no `{}` placeholders should
remain.**

1. **Stage** your changes: `git add .` from the root directory. (You can instead
   use the VS Code source control tool.)
2. **Commit** your changes with a commit message:
   `git commit -m "completed problem set"`
3. **Push** your changes to your repository: `git push`.
4. Navigate to your assignment repository and verify that your commits have been
   added.
   - When your repository is created, GitHub will create a _pull request_. This
     is where I will leave feedback.
