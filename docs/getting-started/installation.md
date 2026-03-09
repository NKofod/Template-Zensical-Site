---
icon: lucide/download
---

# Installation

This guide walks you through installing and setting up the Template Zensical Site on your local machine.

## Prerequisites

Ensure you have the following installed:

| Tool | Minimum Version | Check Command |
|------|----------------|---------------|
| Python | 3.10+ | `python --version` |
| pip | Latest | `pip --version` |
| Git | Any recent | `git --version` |

## Step 1: Clone the Repository

```bash
git clone https://github.com/NKofod/Template-Zensical-Site.git
cd Template-Zensical-Site
```

Alternatively, if you're using this as a template, click the **"Use this template"** button on GitHub to create your own repository.

## Step 2: Create a Virtual Environment (Recommended)

```bash
# Create a virtual environment
python -m venv venv

# Activate it
# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

## Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

This installs Zensical and all required dependencies. The `requirements.txt` pins Zensical to version `0.0.24`.

## Step 4: Verify Installation

```bash
zensical --version
```

You should see:

```
0.0.24
```

## Step 5: Start the Development Server

```bash
zensical serve
```

Open [http://localhost:8000](http://localhost:8000) in your browser. You should see this template site.

!!! tip "Live reload"
    The development server automatically rebuilds and refreshes the page when you make changes to your content or configuration files.

## Step 6: Build for Production

```bash
zensical build
```

This generates the static site in the `site/` directory, ready for deployment.

## Troubleshooting

??? question "I get a `command not found` error for zensical"
    Make sure your virtual environment is activated and that Zensical was installed successfully. Try `pip install zensical==0.0.24`.

??? question "The site doesn't load on localhost:8000"
    Check that no other application is using port 8000. You can specify a different port with:
    ```bash
    zensical serve --dev-addr localhost:8080
    ```

## Next Steps

Once you have the site running locally, proceed to [Configuration](configuration.md) to customize it.
