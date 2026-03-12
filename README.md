# org-project-manager

org-project-manager links each project to a single org-roam node so you can jump to the right project note immediately.

By default, the package uses [projectile](https://github.com/bbatsov/projectile) to detect the current project. If you prefer Emacs built-in project support, you can switch it to `project.el`.

Similar packages such as [org-projectile](https://github.com/IvanMalison/org-projectile) exist, but this package is focused on working directly with org-roam nodes.

## What it does

- Opens the org-roam node associated with the current project.
- Remembers that association across Emacs sessions.
- Lets you capture directly into the current project's node.
- Lets you open an agenda view scoped to the current project's note.

## Requirements

- Emacs 28.1 or newer
- org-roam 2.2.2 or newer
- One project library:
  - `projectile` by default
  - `project.el` if configured explicitly

## Installation

Install the package and make sure `org-roam` is already configured.

### use-package example

```emacs-lisp
(use-package org-project-manager
  :load-path "path/to/org-project-manager"
  :after org-roam)
```

If you use `projectile`, load it before `org-project-manager`.

```emacs-lisp
(use-package projectile
  :config
  (projectile-mode 1))

(use-package org-project-manager
  :load-path "path/to/org-project-manager"
  :after (org-roam projectile))
```

## Usage

### Open the project node

The main command is `org-project-manager-open-node`.

On first use inside a project, the command prompts you to choose an existing org-roam node. After that, the project-to-node mapping is stored and reused in future sessions.

If the project does not have a node yet, create one first with an org-roam command such as `org-roam-node-find`, then run `org-project-manager-open-node` again.

### Capture into the current project

Use `org-project-manager-capture-current` to capture into the current project's org-roam node.

This command uses `org-roam-capture`, so your existing `org-roam-capture-templates` continue to apply.

### Open a project-scoped agenda

Use `org-project-manager-open-agenda` to open `org-agenda` with the current project's note as the active agenda file.

### Reset saved mappings

Use `org-project-manager-delete` to clear all remembered project-to-node associations.

## Configuration

### Use project.el instead of projectile

Set `org-project-manager-default-project-library` to `project`.

```emacs-lisp
(setq org-project-manager-default-project-library 'project)
```

The default value is `projectile`.

## Persistence

Saved project mappings are written under your Emacs directory in:

```text
~/.emacs.d/org-project-manager/data.txt
```

## Commands

- `org-project-manager-open-node`
- `org-project-manager-capture-current`
- `org-project-manager-open-agenda`
- `org-project-manager-delete`

## Notes

- The package expects the selected org-roam node to already exist.
- If you hit issues, check that `org-roam` is initialized and that your chosen project library is available before this package loads.

## License

This project is distributed under the GPLv3. See `LICENSE.txt` for details.
