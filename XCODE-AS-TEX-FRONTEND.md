# Using Xcode as a LaTeX Front-End <br> with `latexmk` and Isolated Build Artifacts

This guide explains how to turn Xcode into a fully functional LaTeX IDE by setting up an automated compilation workflow using `latexmk`. Unlike a fixed dual-pass script, `latexmk` automatically runs the exact number of passes required to resolve cross-references, tables of contents, and bibliographies, while isolating all temporary files in a dedicated `build/` directory to keep your Git repository clean.

> **Note:** This specific configuration is tailored for **LaTeX (`pdflatex` via `latexmk`)** compilation.

---

## Prerequisites

Ensure that **MacTeX** or **BasicTeX** is installed on your Mac, and that `latexmk` and `pdflatex` are available in `/Library/TeX/texbin`.

---

## Step-by-Step Configuration in Xcode

### 1. Create a Custom Target
1. Open your project in Xcode.
2. Select your project in the project navigator (top of the left sidebar).
3. Click the **`+`** button at the bottom of the **Targets** list.
4. Search for **Cross-platform**, scroll down to the **Other** section, and select **External Build System**.
5. Name your target (e.g., `LaTeX-Build`).

### 2. Add the Compilation Script
1. With your new target selected, navigate to the **Build Phases** tab.
2. Click the **`+`** icon in the top left of the main pane and select **New Run Script Phase**.
3. Expand the **Run Script** section and replace any default placeholder text with the following Shell script:

```bash
# =========================================================================
# LaTeX Automated Compilation Script using latexmk
# Tailored for macOS (Intel & Apple Silicon M-series)
# =========================================================================

# Add MacTeX binaries to PATH
export PATH="/Library/TeX/texbin:$PATH"

# IMPORTANT: Replace "YOUR_FILE_NAME" below with the actual name of your root .tex file (without extension)
# For example, if your file is "my_article.tex", change it to: FILE_NAME="my_article"
FILE_NAME="YOUR_FILE_NAME"

TEX_FILE="${SRCROOT}/${FILE_NAME}.tex"
BUILD_DIR="${SRCROOT}/build"

# Optional: Uncomment the following line if you use an external PDF viewer with SyncTeX (e.g., Skim)
# SYNCTEX="-synctex=1"

# Create an isolated directory for auxiliary files (.aux, .log, .fls, etc.)
mkdir -p "${BUILD_DIR}"

echo "Building ${FILE_NAME}.tex with latexmk..."

# Run latexmk:
# -pdf                   : Generate a PDF using pdflatex
# ${SYNCTEX}             : Optional SyncTeX flag (empty unless uncommented above)
# -interaction=nonstopmode : Prevent compilation from hanging on syntax errors
# -file-line-error       : Format errors so Xcode highlights the exact line in the editor
# -auxdir                : Isolate all temporary files inside build/
# -outdir                : Output the final PDF directly into your project root
latexmk -pdf \
        ${SYNCTEX} \
        -interaction=nonstopmode \
        -file-line-error \
        -auxdir="${BUILD_DIR}" \
        -outdir="${SRCROOT}" \
        "${TEX_FILE}"

# Check exit status and report errors natively in Xcode's Issue Navigator
if [ $? -ne 0 ]; then
    echo "error: LaTeX compilation failed. Check ${BUILD_DIR}/${FILE_NAME}.log for details."
    exit 1
fi

echo "Build successful! PDF updated at ${SRCROOT}/${FILE_NAME}.pdf"
```

### 3. Customize the Script for Your Project
Before building, you **must** edit the script to point to your specific document:
* In the script editor window inside Xcode, look for the line: `FILE_NAME="YOUR_FILE_NAME"`
* Replace `YOUR_FILE_NAME` with the exact name of your main `.tex` file, omitting the `.tex` extension.

---

## Git & GitHub Integration (`.gitignore`)

To keep your Git commits focused strictly on your `.tex` source files, your `.xcodeproj` build configuration, and your final `.pdf`, exclude the isolated `build/` folder and Xcode's local user state files.

Add the following rules to a `.gitignore` file in your project root (or to your global `~/.gitignore_global`):

```gitignore
# macOS system files
.DS_Store

# Isolated LaTeX build directory
build/

# Residual LaTeX and SyncTeX files
*.aux
*.log
*.out
*.toc
*.synctex.gz
*.fdb_latexmk
*.fls

# Xcode user-specific workspace state (keeps project.pbxproj tracked)
xcuserdata/
```

> **Tip:** If you use a global ignore file (`~/.gitignore_global`), make sure Git is configured to read it by running:
> `git config --global core.excludesfile ~/.gitignore_global`

---

## Why Use This `latexmk` Setup?

* **Automatic Multi-Pass Resolution:** Instead of guessing whether a document needs one, two, or three passes (such as when adding BibTeX/Biber citations or updating a Table of Contents), `latexmk` inspects the `.log` file after each run and performs only the necessary passes.
* **Clean Git Workflow (`build/` Isolation):** Rather than deleting `.aux` files after every build—which slows down subsequent compilations—all temporary files are stored in `\${SRCROOT}/build` and ignored by Git while preserving incremental build speed.
* **Native Xcode Error Reporting:** Using `-file-line-error` and `-interaction=nonstopmode` ensures Xcode never freezes on a syntax error and displays red error banners directly on the offending line in your `.tex` editor.
* **Integrated PDF Preview:** Keep your generated `.pdf` open side-by-side in Xcode's **Assistant Editor** (`Ctrl + Cmd + T`). Every time you build, Xcode automatically refreshes the PDF view in place.

---

## How to Build

Simply select your `LaTeX-Build` scheme in Xcode and hit **`Cmd + B`** (**Product > Build**).

* **On Success:** Your cross-references, citations, and TOC are updated, your final `.pdf` is refreshed at the root of your project, and all auxiliary files remain tucked inside `build/`.
* **On Failure:** Xcode stops the build immediately and highlights the LaTeX errors in the **Issue Navigator** (`Cmd + 5`), while preserving the full log inside `build/YOUR_FILE_NAME.log`.
