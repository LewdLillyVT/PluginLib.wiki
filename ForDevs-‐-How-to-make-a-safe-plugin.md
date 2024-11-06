# goCLI Plugin Developer Guide

Welcome to the `goCLI` Plugin Developer Guide. This guide provides instructions for creating plugins compatible with `goCLI`, a CLI tool developed to support a wide range of customizable functionalities through user-created plugins. Plugins can be written in JavaScript, Python, or PowerShell.

## Table of Contents
- [Folder Structure](#folder-structure)
- [Plugin Requirements](#plugin-requirements)
- [Supported Plugin Types](#supported-plugin-types)
- [Creating a Plugin](#creating-a-plugin)
- [Input and Output Handling](#input-and-output-handling)
- [Plugin Information Footer](#plugin-information-footer)
- [Example Plugin](#example-plugin)
- [Installing Plugins](#installing-plugins)
- [Disallowed Plugin Types](#disallowed-plugin-types)
- [Running Plugins](#running-plugins)
- [Troubleshooting](#troubleshooting)

---

## Folder Structure

`goCLI` organizes its files within directories under the `LOCALAPPDATA` environment variable:

- **Plugins Directory**: `LOCALAPPDATA\goCLI\plugins` — Place your plugins here.
- **Logs Directory**: `LOCALAPPDATA\goCLI\logs` — Error and output logs are stored here.
- **Dependencies Directory**: `LOCALAPPDATA\goCLI\dependencies` — Reserved for dependencies required by plugins.

## Plugin Requirements

1. **Naming**: The plugin filename should have an extension corresponding to its scripting language:
   - `.js` for JavaScript
   - `.py` for Python
   - `.ps1` for PowerShell
2. **Placement**: Place all plugins in the `plugins` directory.
3. **Footer Information**: Each plugin must include a footer with descriptive information. This footer should contain comments at the end of the file, describing the plugin’s purpose and usage (see [Plugin Information Footer](#plugin-information-footer) below).

## Supported Plugin Types

`goCLI` currently supports three scripting languages for plugins:

- **JavaScript (.js)** — Executed using the Otto interpreter.
- **Python (.py)** — Requires Python installed and accessible in the system PATH.
- **PowerShell (.ps1)** — Runs with PowerShell. Ensure your system has an `ExecutionPolicy` that allows script execution (`Bypass` is recommended).

## Creating a Plugin

To create a plugin:

1. **Choose the scripting language** that best suits your needs.
2. **Write the script logic** for your functionality, ensuring that it’s compatible with the guidelines below.
3. **Add a footer** at the end of the file with information about the plugin's purpose and usage.

### Input and Output Handling

`goCLI` expects plugins to handle their own **input processing** independently. Your plugin should be designed to manage any input prompts, data validation, or formatting required to gather information from the user or system.

- **Handle inputs** (e.g., file paths, user data) through script parameters or prompts.
- **Print output** directly to the console. `goCLI` displays this output without additional processing.

> **Note**: `goCLI` does not process inputs for plugins. Your plugin should implement all necessary input prompts.

> **Summary**:
>   - **Input**: Managed by the plugin (e.g., using prompts, arguments, or configuration settings). 
>   - **Output**: Displayed by `goCLI` exactly as printed by the plugin.

### Plugin Information Footer

Each plugin must include a footer comment section, which `goCLI` uses to retrieve information about the plugin. This section must appear at the end of the file and should describe:

- **The purpose of the plugin** (e.g., “Computes SHA-256 hash of a specified file”).
- **Any usage notes** or required input formats.
- **A link to the plugins repo or wiki page**.

## Example Footer

```powershell
# hash.ps1 by LewdLillyVT
# Computes the SHA-256 hash of a specified file. Usage: Provide the path of the file to hash.
# link-your-repo
```

## Example Plugin

Here’s a PowerShell example that computes a SHA-256 hash for a given file:

```powershell
# Prompt the user for the file path
param(
    [string]$FilePath
)

# Check if the file path is provided, if not prompt the user to enter it
if (-not $FilePath) {
    $FilePath = Read-Host "Enter the file path to hash"
}

# Verify that the file exists
if (Test-Path $FilePath) {
    # Compute the SHA-256 hash
    $hash = Get-FileHash -Path $FilePath -Algorithm SHA256
    # Output the hash
    Write-Output "SHA-256 Hash: $($hash.Hash)"
} else {
    Write-Output "File not found: $FilePath"
}
```

## Installing Plugins

To install a plugin:

1. Place the plugin file in the `LOCALAPPDATA\goCLI\plugins` directory.
2. Ensure that the file has the correct extension (.js, .py, or .ps1).

## Disallowed Plugin Types

The following types of plugins are strictly prohibited:

- **Encrypted Code**: Any form of plugin code that is encrypted or obfuscated.
- **Malware or Harmful Code**: Plugins that contain any form of malicious software or harmful scripts.
- **Stolen Code**: Plugins must not contain any code copied from other sources without proper attribution to the original author or repository.
- **Cracking or Hacking Tools**: No code that is intended for cracking, hacking, cheating, or otherwise disrupting the normal operation of `goCLI` or any other programs.

## Running Plugins

To run a plugin, simply invoke it from the `goCLI` command line interface. Ensure that any required inputs are provided according to the plugin's design.

## Troubleshooting

If you encounter issues with your plugin:

1. Check the logs located in the `LOCALAPPDATA\goCLI\logs` directory for error messages.
2. Ensure that your plugin adheres to the guidelines outlined in this document.
3. Make sure that all required dependencies are installed and available.

Thank you for contributing to the `goCLI` ecosystem. Happy coding!
