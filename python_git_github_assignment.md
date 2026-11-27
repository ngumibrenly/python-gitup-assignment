# Python Project Setup, Git, and GitHub Workflow

Project name: `aheen_day_2` | GitHub repository: `aheen_day_two`

## 1. Create the GitHub account and repository (in your browser)

1. Sign up at https://github.com.
2. Click **+ > New repository**.
3. Set **Repository name** to `aheen_day_two` and visibility to **Public**.
4. Do **not** tick "Add a README file" (you will create one locally).
5. Click **Create repository**.

## 2. Set up the Python project (in your terminal)

```bash
mkdir aheen_day_2
cd aheen_day_2

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install requests            # example package; use what your course needs
pip freeze > requirements.txt
```

## 3. Create the project files

**main.py**

```python
def main():
    print("Hello from aheen_day_2!")


if __name__ == "__main__":
    main()
```

**.gitignore** (keeps the virtual environment and cache files out of Git)

```
venv/
__pycache__/
*.pyc
.env
.DS_Store
```

**README.md**

```markdown
# aheen_day_2

A simple Python project used to practise project setup, Git, and the GitHub workflow.

## Setup
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

## Run
python main.py
```

## 4. Initialize Git and make the first commit

```bash
git init
git add .
git commit -m "Initial commit: Python project setup"
git branch -M main
```

## 5. Connect to GitHub and push

Replace `your-username` with your GitHub username:

```bash
git remote add origin https://github.com/your-username/aheen_day_two.git
git push -u origin main
```

GitHub asks for a username and a **personal access token** in place of a
password. Create one under **Settings > Developer settings > Personal access
tokens**.

## 6. Branch workflow (if the assignment asks for it)

```bash
git checkout -b feature/add-greeting
# edit main.py, then:
git add main.py
git commit -m "Add greeting feature"
git push -u origin feature/add-greeting
```

On GitHub, click **Compare & pull request**, then **Merge**. Back in the
terminal:

```bash
git checkout main
git pull
```

## 7. Submit

Send the repository link:

```
https://github.com/your-username/aheen_day_two
```

## Notes

- The project folder is `aheen_day_2` and the repository is `aheen_day_two`,
  following the names given in the assignment. Check which name your instructor
  expects for the repository.
- Steps 1, 5, and 6 must be run on your own machine and GitHub account.
