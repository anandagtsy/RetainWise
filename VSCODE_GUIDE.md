# Set up RetainWise and publish it to GitHub

These steps use Windows and the PowerShell terminal in VS Code. You can publish the code without running the notebook first.

## 1. Extract the project

Extract `RetainWise_GitHub.zip`. Keep the `retainwise` folder somewhere outside an existing Git repository, for example in your Documents folder. Open VS Code and choose **File > Open Folder**, then select the folder containing `README.md` and `RetainWise_Complete.ipynb`.

## 2. Install Git

Install [Git](https://git-scm.com/downloads) if needed, then restart VS Code. Open **Terminal > New Terminal** and check:

```powershell
git --version
```

## 3. Set your commit identity

Replace the example values with your name and the email you use for GitHub. You can use your GitHub-provided no-reply email.

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Skip this step if Git is already configured. These values identify commits; GitHub sign-in happens later.

## 4. Create your first commit

Open **Source Control** with **Ctrl+Shift+G** and select **Initialize Repository**. Review the files under Changes, then select the **+** beside Changes to stage them all. Enter `Add RetainWise churn analysis` as the commit message and click **Commit**.

The included `.gitignore` excludes the data, Python environment, model files and output folder. The notebook is supplied with empty outputs. If you run it before committing, use **Clear All Outputs** and save it before staging.

## 5. Publish from VS Code

Press **Ctrl+Shift+P**, search for **Publish to GitHub**, and select it. Sign in to your GitHub account if prompted. Use `retainwise-churn-analysis` as the repository name, or choose your own. Select Public for a portfolio repository or Private for restricted access. Confirm the files if VS Code asks, then wait for publishing to finish.

You do not need to create an empty repository on the GitHub website first. This command creates the repository and pushes your local commit.

## 6. Check GitHub

Use **Open on GitHub** or visit your new repository. Check that the README, notebook, requirements and guide appear. The raw CSV files, `.venv` and `model_outputs` should not appear.

## 7. Run the notebook locally

Install [Python 3.11](https://www.python.org/downloads/release/python-3119/) if you do not have it. In VS Code, install the Microsoft **Python** and **Jupyter** extensions. Open a terminal in the project folder and run:

```powershell
py -3.11 --version
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

These commands use the environment directly, so you do not need to activate it or change PowerShell's execution policy.

Copy `Client.csv` and `Report.csv` (or `Record.csv`) into `data/`. Open `RetainWise_Complete.ipynb`, click **Select Kernel > Python Environments**, choose `.venv`, and click **Run All**. Outputs will appear in `model_outputs/`.

## 8. Push future edits

Save your files. If the notebook was run, clear its outputs and save again before staging. In **Source Control**, review and stage your changes, write a short commit message, click **Commit**, and then **Sync Changes**. Sync can pull remote commits as well as push your commits. If you only want to push, use the Source Control menu's **Push** command.

## Common problems

| Problem | What to do |
|---|---|
| `git` is not recognized | Install Git and restart VS Code. |
| Python 3.11 is unavailable | Install Python 3.11, reopen the terminal, and rerun `py -3.11 --version`. |
| No `.venv` kernel | Finish installing requirements, reopen the kernel picker, or reload the VS Code window. |
| `ModuleNotFoundError` | Check that the notebook uses `.venv`, not a different Python installation. |
| CSV files not found | Put the full input files in `data/` and open the project folder as the VS Code workspace. |
| Repository name already exists | Choose another name, or clone the existing repository and copy these files into it. |
| Publish command asks you to sign in | Complete the GitHub browser sign-in and return to VS Code. |

## Official instructions

- [VS Code source control quickstart](https://code.visualstudio.com/docs/sourcecontrol/quickstart)
- [Publishing repositories from VS Code](https://code.visualstudio.com/docs/sourcecontrol/repos-remotes)
- [Jupyter notebooks in VS Code](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)
