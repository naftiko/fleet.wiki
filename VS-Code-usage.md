# Spec-Driven Integration based on Capabilities

Help with editing and linting of Naftiko capabilities to enable AI integration and API reusability based on the first spec-driven integration solution, the open source [Naftiko Framework](https://github.com/naftiko/framework).

## Getting Started

The Naftiko extension for VS Code is not yet published in the VS Code marketplace, however you can easily install it manually.

### Prerequisites

* Install [Visual Studio Code](https://code.visualstudio.com/) as your code editor, or a compatible AI IDE like [Cursor](https://cursor.com/), [Windsurf](https://windsurf.com/), [Kiro](https://kiro.dev/) or [Trae](https://www.trae.ai/).
* The Naftiko extension depends on the [YAML extension by Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml). If you don't have it installed yet, it will be suggested to you automatically.

### Steps

* 1. Download the extension

The Naftiko VS Code extension file is a `vsix` file you can download here:\
https://github.com/naftiko/fleet/releases/download/v1.0.0-alpha1/naftiko-vscode-1.0.0-alpha1.vsix

* 2. Install the extension

Once you're in your VS Code editor, click on the extension icon (in the left bar menu `Extensions`). Then click on the button with three small dots in the top right corner. Finally, choose the `Install from VSIX...` option and select the Naftiko VSIX file you downloaded.

## Features

Nothing special to do. You will benefit from the extension's features with the only condition of your files end with the extension .naftiko.yaml or .naftiko.yml.

* Live validation of your Naftiko files structure.
* Live validation of the Naftiko rules for your files. Caution: due to performance optimization, when editing or changing file in VS Code, the validation is waiting for 3s before refreshing.

Messages are displayed inline inside the VS Code file editor, and also in the `PROBLEMS` bottom window.

![Validation display](https://raw.githubusercontent.com/naftiko/docs/refs/heads/main/images/technology/vscode-extension/screenshot-validation-display.png)

> If you still wish to manually force validation on a particular file: open that file in VS Code and then execute the "Validate Capability File" palette command.

## Extension Settings

No specific settings needed.

## Release Notes

Naftiko VS Code extension versions are aligned with those of Naftiko Framework.

### 1.0.0-alpha1

Alpha version

---





