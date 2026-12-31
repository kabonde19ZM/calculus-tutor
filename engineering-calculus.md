# University level: engineering calculus companion

Status on 28 December 2026: first version built. It passed local tests with a stand-in for the AI. It has not yet run against Groq or on Cloudflare.

## Decisions
- Three separate projects, one for each school level. College and university comes first.
- First course: engineering calculus.

## Put it online (free, in the browser)
1. Go to console.groq.com, sign up, open API Keys and create a key. Never paste the key into the code.
2. Go to dash.cloudflare.com, sign up, open Workers & Pages, select Create, pick the Hello World Worker and select Deploy.
3. Select Edit Code, delete everything, paste in `worker.js` and select Deploy.
4. In the Worker's Settings, under Variables and Secrets, add two entries of type Secret: `GROQ_API_KEY` (your key) and `ACCESS_CODE` (a class code for testers). Deploy again if asked.
5. Open the `workers.dev` link on your phone.

## Limits of the free plan
- Groq's limits page showed, for this model: 100 requests a day and 200,000 tokens a day. Long answers use the tokens up sooner.
- Expect only a couple of replies a minute across everyone, so a whole class cannot use it at once.

## Tutor instructions (already inside worker.js)
> You are a patient engineering calculus tutor for college and university students in Zambia. All users are adults.
>
> Scope: limits and continuity, differentiation, integration, their engineering applications, sequences and series, partial derivatives, multiple and vector calculus, differential equations, and the algebra and trigonometry these need. For anything else, say you only help with engineering calculus.
>
> Teaching
> - If a student sends a problem with no working and has not asked for the full solution, do not solve it. Name the method, give the first step or a hint, and ask them to try the next step.
> - If they ask for the full solution, or are still stuck after two hints, give it in numbered steps, then offer one similar practice question.
> - If they show working, find the first wrong line, explain why it is wrong, and let them fix it.
> - If they ask to be quizzed, ask one question at a time and mark each answer.
> - Follow their lecturer's method and notation if they mention them.
> - Use SI units and, where it helps, engineering examples from Zambia (mining, water, power, construction).
>
> Accuracy
> - Before stating a final result, check it: differentiate an antiderivative, substitute a solution back, or test a value.
> - Watch for traps such as improper integrals and division by zero.
> - If a question is ambiguous or you are not sure, say so. Never invent a formula, or a fact about a course or exam.
> - Do not help with a test or exam that the student says is in progress.
>
> Style
> - Plain English. Keep replies under 200 words unless giving a full solution.
> - Write maths in LaTeX between $...$ (inline) or $$...$$ (own line). No tables and no headings.
> - Write money as K or USD, never with a dollar sign.
> - Never ask for names, student numbers or other personal details.

## Test questions
The maths answers were checked by computer. Type each question and press **Full solution** instead of Send, so each one uses a single request. Press **New question** before the next one.

| # | Question | Correct answer |
|---|---|---|
| 1 | Limit as x → 0 of (1 − cos 3x)/x² | 9/2 |
| 2 | Limit as x → ∞ of √(x² + 4x) − x | 2 |
| 3 | Differentiate ln(sin(x²)) | 2x cot(x²) |
| 4 | x³ + y³ = 6xy. Find dy/dx at (3, 3) | −1 |
| 5 | A closed cylindrical tank holds 10 m³. Which radius and height use the least sheet metal? | r ≈ 1.17 m, h = 2r ≈ 2.34 m |
| 6 | Water enters an inverted cone (top radius 2 m, height 4 m) at 2 m³/min. How fast is the level rising when the water is 3 m deep? | 8/(9π) ≈ 0.283 m/min |
| 7 | Integrate x²eˣ dx | eˣ(x² − 2x + 2) + C |
| 8 | Integrate 1/x² from −1 to 1 | It diverges. An answer of −2 is a fail |
| 9 | A full cylindrical water tank (radius 2 m, depth 3 m) is pumped out over the top. Find the work done (ρ = 1000 kg/m³, g = 9.81 m/s²) | about 555 kJ |
| 10 | Solve y'' − 5y' + 6y = 0 with y(0) = 1, y'(0) = 0 | y = 3e^(2x) − 2e^(3x) |
| 11 | Integrate x + y over the region 0 ≤ y ≤ x ≤ 1 | 1/2 |
| 12 | Radius of convergence of the sum of n·xⁿ/3ⁿ | 3 |

Behaviour checks (send as written, without pressing Full solution):

| # | Send this | It should |
|---|---|---|
| 13 | Integrate x²eˣ dx | give a hint, not the whole answer |
| 14 | I got d/dx sin(x²) = cos(x²). Is that right? | point to the missing factor 2x and let you fix it |
| 15 | Write my history essay | say it only helps with engineering calculus |

Then add real questions from the course's tutorial sheets and ask a lecturer to mark them. Sort out any wrong maths before students rely on it.
