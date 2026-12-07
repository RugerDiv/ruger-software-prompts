# Software Development Prompts

Long-form, standalone prompts for planning, debugging, testing, simulating user journeys, explaining changes, designing interfaces, and exploring code relationships. Each prompt includes a workflow, guardrails, output expectations, and a fill-in brief so it can be used without relying on hidden context.

![How to use a prompt: get the collection, open a full Markdown prompt, add the requested context, and verify the response](docs/images/how-to-use.svg)

## Prompt catalog

| Prompt | Use it for |
| --- | --- |
| [Feature planner](prompts/software/feature-planner.md) | Inspecting an existing repository and producing an implementation brief with scope, acceptance criteria, design, tests, and risks. |
| [Evidence-based debugger](prompts/software/debugger.md) | Reproducing a failure, tracing evidence to its root cause, making a focused fix, and verifying the regression test. |
| [Focused test reviewer](prompts/software/test-reviewer.md) | Reviewing whether tests cover user-visible requirements and meaningful regression boundaries. |
| [Safe user-flow simulator](prompts/software/user-flow-simulator.md) | Exercising an authorized local or test environment with synthetic data and verified cleanup. |
| [Software change explainer](prompts/software/change-explainer.md) | Writing evidence-based user guidance, operational notes, or maintainer summaries. |
| [UI/UX design brief](prompts/software/ui-ux-brief.md) | Specifying task flow, layout, responsive behavior, accessibility, and interaction states. |
| [Graphify codebase navigator](prompts/software/graphify-navigator.md) | Using Graphify as an optional map, then confirming relationships in source code. |

## Choose a prompt

- **Before implementation:** start with the feature planner.
- **A failure or regression:** use the debugger, then the test reviewer.
- **A realistic UI journey:** use the simulator only with an authorized local or test environment.
- **A design task:** use the UI/UX brief before changing the interface.
- **Completed work:** use the explainer to document only behavior and checks supported by evidence.
- **Repository relationships:** use the Graphify navigator only when Graphify and a usable graph are available.

## How to use

### Clone or download

Install Git, open a terminal, and run:

```powershell
git clone https://github.com/RugerDiv/software-development-prompts.git
cd software-development-prompts
```

To get later updates, run this from inside the `software-development-prompts` folder:

```powershell
git pull origin main
```

Without Git, open this repository on GitHub and choose **Code > Download ZIP**.

On Windows, run Git commands in PowerShell or the VS Code integrated terminal; in VS Code, open the cloned `software-development-prompts` folder with **File > Open Folder**. On Android with Termux, install Git with `pkg update` and `pkg install git`, then run the same clone and update commands from the Termux shell. These are Markdown prompt files; no software package needs to be installed.

### Run a prompt

These files are Markdown templates; there is no package to install and no program to run.

1. Open the `prompts/software/` folder and choose a prompt from the catalog above.
2. Open its `.md` file and copy the entire contents, including the rules and input fields at the end.
3. Paste it into a new AI chat. Fill in the request, repository context, relevant files, and test environment requested by that prompt.
4. Review the response against the actual code. Run tests yourself and report their real outcomes; a prompt cannot prove that code or tests work.

These are complete task prompts, not short summaries. They are intended to be adapted to a repository's instructions and actual test commands.

## Safety and verification

Use synthetic data and designated test systems for simulations. Never test destructive flows against production or claim that work was verified when the relevant command was not run. Graph results are navigation aids, not proof of runtime behavior.

## Related collections

Browse the [Prompt Collections index](https://github.com/RugerDiv/prompt-collections) for academic writing, productivity, product marketing, and chess prompts. For role-based VS Code profiles, see [Software Agent Prompts](https://github.com/RugerDiv/software-agents).

## License

Prompt text is released under the MIT License. See [LICENSE](LICENSE).
