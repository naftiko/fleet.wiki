# Spec-Driven Integration based on Capabilities

Help with editing and linting of Naftiko capabilities to enable AI integration and API reusability based on the first spec-driven integration solution, the open source [Naftiko Framework](https://github.com/naftiko/framework).

## Getting Started

The Naftiko extension for VS Code is not yet published in the VS Code marketplace, however you can easily install it manually.

### Prerequisites

* Install [Visual Studio Code](https://code.visualstudio.com/) as your code editor, or a compatible AI IDE like [Cursor](https://cursor.com/), [Windsurf](https://windsurf.com/), [Kiro](https://kiro.dev/), [Antigravity](https://antigravity.google/) or [Trae](https://www.trae.ai/).
* The Naftiko extension depends on the [YAML extension by Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml). If you don't have it installed yet, it will be suggested to you automatically.

### Steps

* 1. Download the extension

The Naftiko VS Code extension file is a `vsix` file you can download here:\
https://github.com/naftiko/fleet/releases/download/v1.0.0-alpha2/naftiko-vscode-1.0.0-alpha3.vsix

* 2. Install the extension

Once you're in your VS Code editor, click on the extension icon (in the left bar menu `Extensions`). Then click on the button with three small dots in the top right corner. Finally, choose the `Install from VSIX...` option and select the Naftiko VSIX file you downloaded.

## Features

To take advantage of this extension, your files must be recognized. There are two solutions for this:
* Simply use the modeline recognition by adding this specific comment on top of your file.
    ```yaml
    # @naftiko
    ```
* Or name your YAML files using the extension ".naftiko.yaml" or ".naftiko.yml".

Your files will then be supported by the extension:
* Structure validation based on [the JSON Schema/Structure](https://github.com/naftiko/framework/wiki/Specification-%E2%80%90-Schema) of the Naftiko Specification.
* Rules validation based on [the Spectral Rules](https://github.com/naftiko/framework/wiki/Specification-%E2%80%90-Rules) of the Naftiko Specification.

To optimize the IDE performance, when editing Naftiko files, there is a 3 seconds delay for validation.

Messages are displayed inline inside the VS Code file editor, and also in the "PROBLEMS" view.

![Validation display](https://raw.githubusercontent.com/naftiko/docs/refs/heads/main/images/technology/vscode-extension/screenshot-validation-display.png)

Note that you can manually force validation on a particular file: open that file then execute the "Validate Capability File" palette command.

## Extension Settings

No specific settings needed.

## Release Notes

The Naftiko Extension for VS Code is provided as part of the free Naftiko Fleet product, along with the open source Naftiko Framework.

### 1.0.0 Alpha 2 (2026-04-30)
* [Release notes](https://github.com/naftiko/fleet/releases/tag/v1.0.0-alpha2)

### 1.0.0 Alpha 1 (2026-04-03)
* [Release notes](https://github.com/naftiko/fleet/releases/tag/v1.0.0-alpha1)

---





