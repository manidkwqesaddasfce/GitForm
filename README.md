# GitForm
<div align="center">

```text
       /\         ____ ___ _____ _____ ___  ____  __  __
      /  \       / ___|_ _|_   _|  ___/ _ \|  _ \|  \/  |
     / /\ \     | |  _ | |  | | | |_ | | | | |_) | |\/| |
    / ____ \    | |_| || |  | | |  _|| |_| |  _ <| |  | |
   /_/    \_\    \____|___| |_| |_|   \___/|_| \_\_|  |_|
  ────────────   ─────────────────────────────────────────
  [01] EXPLORE   GITHUB / TERMINAL EXPLORER · v0.1.0
  [02] INSPECT   ZERO-DEPENDENCY PYTHON CURSES TUI
A sleek, terminal-based GitHub explorer and code reader powered by Python curses.Browse repositories, inspect user profiles, navigate directory trees, and read source files seamlessly from your command line without ever touching a web browser.✨ FeaturesZero Third-Party Dependencies: Built 100% with Python's standard library (curses, urllib, json). Fast startup, lightweight, and portable.Live Repository Search: Query public GitHub repositories using full search qualifiers (language:rust, stars:>1000, etc.) sorted by popularity.User Profile Inspector: View user bios, follower stats, companies, locations, and drill straight into their recently updated repositories.Interactive File Tree Browser: Navigate folders and branches effortlessly with breadcrumb history and file size readouts.Terminal Source Code Reader: Decode and read files directly in your terminal with line numbers and Vim-style scrolling.Local Pinning: Bookmark your favorite repositories locally to ~/.gitform_saved.json with a single keypress.📦 InstallationRecommended (pipx)Install gitform globally in an isolated environment so it's accessible from anywhere:Bashpipx install gitform
Standard (pip)Bashpip install gitform
From Source (Developer Mode)Bashgit clone [https://github.com/yourusername/gitform.git](https://github.com/yourusername/gitform.git)
cd gitform
pip install -e .
🚀 UsageLaunch the explorer from anywhere in your terminal:Bashgitform
Increasing API Rate Limits (Optional)By default, GitHub's public REST API allows 60 requests per hour for unauthenticated guests. To unlock 5,000 requests per hour, export a personal access token (no special scopes required for public repos):Bashexport GITHUB_TOKEN="ghp_your_personal_access_token"
gitform
⌨️ Keybindings ReferenceKeyAction↑ / ↓ or j / kNavigate menus, lists, and file treesEnter or →Open selected menu item, repository, folder, or fileBackspace or ←Go up one directory level1 – 5Quick-jump to main menu destinationssPin / Unpin selected repository to Saved Items/Start a new search from the results listPgUp / PgDn (u / d)Fast-scroll inside the source code viewerg / GJump to top or bottom of a source fileEsc or qGo back / Quit application📋 RequirementsPython: 3.8 or higherTerminal Size: Minimum 78 x 28 columns/rowsOS: Linux, macOS, or Windows (via windows-curses or WSL)📄 LicenseDistributed under the MIT License. See LICENSE for more information.
