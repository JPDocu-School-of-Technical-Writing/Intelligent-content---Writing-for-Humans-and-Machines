# Lesson 8 — Exercise: Run the Build

**Lesson:** 8 — Publishing: Human Guide + RAG
**Deliverable:** A published documentation site live at `https://[your-github-username].github.io/[your-repo-name]/`

You will install MkDocs, run a local preview of your documentation set, check that the navigation reflects your information model, and publish the finished site to GitHub Pages. You will need Python installed on your machine.

> **Before you start:** You cannot do this exercise if you have not completed Exercises 4–7 and built your documentation repository with topic files in the `docs/` folder. (Setting Up the Project through Metadata and Machine Readability.)

---

## Background

MkDocs is a free, open-source static site generator for documentation. It reads the docs/ folder in your repository and compiles every Markdown file into an HTML website with navigation, search, and consistent styling. You run one command. The website is built.

This exercise follows the demo. You will set up MkDocs, build the site, and check that the navigation reflects the information model.

---

## Prerequisites

Before starting:

- Your GitHub repository is **public**. GitHub Pages on a free account only works with public repositories. Check: open the repository in a browser. If you see a lock icon next to the repository name, go to Settings → Danger Zone → Change repository visibility → Make public.
- Python is installed on your machine. Check: open a terminal and type `python3 --version` (Mac) or `python --version` (Windows). If Python is not installed, download it from [python.org](https://www.python.org/).
- Your GitHub repository is cloned to your local machine. Open a terminal and run:
  ```
  git clone https://github.com/[your-github-username]/securepath-docs-[your-github-username]
  ```
  If you do not have git installed, download the repository as a ZIP instead: open your repository on GitHub, click **Code → Download ZIP**, and unzip it.

> **Getting unstuck with technical steps:** [Claude.ai](https://claude.ai) can give you immediate, step-by-step help for your specific operating system. Tell it what you need to do. Example prompts you can use as-is:
> - *"I am on a Mac. How do I open a terminal and check if Python is installed?"*
> - *"I am on Windows. Walk me through installing Python and then running `pip install mkdocs`."*
> - *"I ran `pip install mkdocs` and got this error: [paste the error here]. How do I fix it?"*
> - *"I need to clone a GitHub repository to my local machine. I am on Windows. What do I need and how do I do it?"*

---

## Step 1 — Install MkDocs

Open a terminal. Run:

**Mac:**
```
pip3 install mkdocs
pip3 install mkdocs-material
```

**Windows:**
```
pip install mkdocs
pip install mkdocs-material
```

Verify the installation:

```
mkdocs --version
```

---

## Step 2 — Create the configuration file

Navigate to the root folder of your repository (the folder that contains the `docs/` folder and `README.md`).

Create a new file named `mkdocs.yml` in that root folder. Add the following content:

```yaml
site_name: SecurePath Documentation
docs_dir: docs
theme:
  name: material
```

Save the file.

---

## Step 3 — Add a home page

MkDocs requires a `docs/index.md` file to serve the site's home page. Without it, the site opens to a 404 error.

In your `docs/` folder, create a file named `index.md`. Add a brief introduction — one heading and two or three sentences describing what the documentation covers. Commit it with the message: `Add home page`

---

## Step 3 — Run the local preview

In the terminal, from the repository root folder, run:

```
mkdocs serve
```

Open a browser and go to: `http://127.0.0.1:8000`

You should see the navigation sidebar on the left and the content area on the right.

---

## Step 4 — Check the navigation

Look at the navigation sidebar. Answer both questions:

**Check 1:** Does the sidebar show four sections — one for each topic type folder: `concepts`, `tasks`, `reference`, and `qa`?

If yes: the directory structure is correctly encoding the information model.

If no: check that your `docs/` folder contains the four subdirectories. Run `ls docs/` in the terminal to verify.

**Check 2:** Click on one Topic page. Does the page show the correct heading, sections, and content from your Markdown file?

---

## Step 5 — Apply one fix if needed

If the navigation sidebar does not show the four sections, or a topic page shows raw Markdown symbols instead of formatted content, apply the fix and run `mkdocs serve` again.

Common fixes:
- Missing subfolder: create the missing `docs/concepts/`, `docs/tasks/`, `docs/reference/`, or `docs/qa/` folder with at least one `.md` file inside it
- Markdown syntax error: check that the YAML frontmatter block is properly closed with `---` on its own line

---

## Step 6 — Enable GitHub Pages

Before deploying, configure GitHub Pages to serve from the branch MkDocs will create.

Open your GitHub repository in a browser. Click **Settings → Pages**. Under Source, select:
- Branch: `gh-pages`
- Folder: `/ (root)`

Click **Save**.

GitHub Pages is now configured. You only need to do this once.

---

## Step 7 — Publish to GitHub Pages

**Deploying** means publishing your site to the internet so anyone can visit it at a public URL. Until now, the site existed only on your machine. After this step, it is live.

Stop the local server (Ctrl+C), then run:

```
mkdocs gh-deploy
```

This command builds the HTML site and pushes it to the `gh-pages` branch you configured in Step 6. GitHub Pages serves from that branch.

After the command completes, your site will be live at:
`https://[your-github-username].github.io/[your-repo-name]/`

Open that URL in a browser to confirm the site is live and the navigation is correct.

---

## Self-check

Before stopping the server:

1. Does the navigation sidebar show four sections?
2. Does at least one Task topic render with the correct template structure (Summary, Prerequisites, Steps, Result)?
3. Does the YAML frontmatter block appear as a code block at the top of the page, or is it invisible? (Either is fine — MkDocs with the default theme renders frontmatter as a code block; with the Material theme, it is hidden.)
4. In one sentence: describe what happens between a user typing a question into an AI tool and the AI returning an answer — using the content you just published.

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
*FICTIONAL DOCUMENT — SecurePath is a fictional product created for educational purposes.*
