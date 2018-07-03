## Overview
Working with `.NET Core` can be done with most text editors, but this page will cover working with **Visual Studio Code** by Microsoft. This is a free, light-weight IDE that supports tons of languages and extensions. Although I would recommend `Visual Studio Community` for beginners, VS Code is a solid option that requires a little more setup and skill in the CLI.

**NOTE: .NET Core works on Windows, Mac, or Linux machines.**

## Installation
Since VS Code is light-weight and highly extensible, getting it setup is rather easy!
1. Go to https://code.visualstudio.com/download
2. Download and install for the platform you're using

## Setup C#
1. Open `VS Code`
2. Open the `Extensions` tab (square icon on the left)
3. Search "c#", hit `Enter`, and Install the first result displayed by Microsoft
4. When complete, click `Reload` to finish the installation

## Setup Running Tests
1. Open the `Extensions` tab
2. Search ".net core test explorer", hit `Enter`, and Install the first result by Jun Han
3. When complete, click `Reload` to finish the installation
    - You'll now see a "flask" on the side menu. This is the `Test Explorer`
4. Open up `Settings`
    - `Menu` > `Preferences` > `Settings`
    - or use the shortcut: `Command` + `,`
5. In your `User Settings`, add the following field:
    - "dotnet-test-explorer.testProjectPath": "[path]"
        - [path] is the path to your `Test Project`
        - For this repo, I would replace [path] with `Users/Carlos/Projects/QAP/Demo`
    - If you know how to work with `Workspace Settings`, you can put it there instead
6. Open the `Test Explorer` tab
7. Once you have cloned this repo, you will see the tests displayed