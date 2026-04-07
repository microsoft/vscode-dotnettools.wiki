# 🚨ATTENTION: Big changes are here in C# Dev Kit! 

With this latest pre-release, we've simplified what it means to get started with C# in VS Code and consolidated available views to make it easier to understand your repos and workspace.

## A clearer way to understand your workspace

We've consolidated C# Dev Kit's Solution Explorer view with VS Code's Explorer to ensure one primary way to navigate and understand your files and folders. Moving forward, VS Code's Explorer should be used to see and work with files and folders on disk, and the newly named "C# Project Details" should be used to view virtual project details like Dependencies, Packages, linked files, and more.

If you **weren't** using the Solution Explorer view before... this change should feel seamless and you can continue working as you were before.

If you **were** using the Solution Explorer view before...

1. Context menu items that were previously exclusive to the Solution Explorer have been migrated to VS Code's Explorer. Right-click on a folder that contains a C# project or on a `.csproj` file to perform common C# commands, without needing to switch to a different view.
<img width="394" height="288" alt="NewContextMenu" src="https://github.com/user-attachments/assets/41d2c8d1-6b01-454e-a5da-a13006384cb3" />

2. The "Solution Explorer" view has effectively been renamed to "C# Project Details" and now focuses on viewing virtual details such as Dependencies, Packages, linked files, etc.

## Getting started should just work

Alongside this consolidation, we’ve also simplified what it takes to start working with C# in VS Code.
- **Open a folder with no solution file?** Things should just work. If the folder contains a C# project, you can start coding without creating or selecting a solution.
    - When you are working in this mode, you will see `C# Workspace Dev Mode` in the status bar.
<img width="430" height="115" alt="CSharpDevModeStatusBar" src="https://github.com/user-attachments/assets/5e69e223-2a83-4c44-9875-1257b95662ef" />


- **Open a folder with exactly one solution?** We’ll automatically open it for you. No prompt, no extra step.
    - The solution opened will be in the status bar.
<img width="465" height="93" alt="SolOpenedStatusBar" src="https://github.com/user-attachments/assets/addc17f3-8924-4780-a971-d181b33b2059" />


- **Open a workspace with multiple solutions?** You'll need to pick the one you want to work with. This makes the choice explicit and avoids ambiguity about which projects, dependencies, and tooling context you’re in.
    - The solution opened will be in the status bar.
    - To switch solutions, simply click the button in the status bar and select the solution you want to work with from the dropdown list.<img width="515" height="109" alt="SwitchSolutionStatusBar" src="https://github.com/user-attachments/assets/39cb201c-9e68-45b9-871c-7c000b0fe4c6" /> <img width="245" height="113" alt="MultiSolutionSelection" src="https://github.com/user-attachments/assets/18aa6280-c848-462b-b012-38555ee9006a" />

    - If you often work with one solution in this scenario, you can set the dotnet.defaultSolution setting to the path of your preferred solution. Once configured, C# Dev Kit will automatically open that solution for you each time you open the workspace.

## What we need from you -> feedback!

We’re eager to roll this experience out to our stable build so we'd love your feedback in the [C# Dev Kit Repo](https://github.com/microsoft/vscode-dotnettools/issues) and letting us know if you are experiencing any bugs or are missing anything you'd like to see in the C# Project Details view!