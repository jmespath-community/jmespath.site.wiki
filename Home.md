# Wiki

Welcome to the JMESPath.site wiki.

## Running the website locally

You can [test your developments](https://code.visualstudio.com/docs/remote/create-dev-container) on you local machine using
[Visual Studio Code](https://code.visualstudio.com/) and
[Docker](https://www.docker.com/).

- Clone this repository.
- Open a Visual Studio Code workspace at the root of the `jmespath.site` folder.

Visual Studio Code will detect the `.devcontainer` folder and prompt to reopen the workspace in a Docker container.
Click `Reopen in Container`.

![](./assets/vscode_popup_reopen_in_container.png)

- Wait for a few seconds for Docker to pull the images and Visual Studio Code to build the dev container image.

![](./assets/vscode_starting_dev_container.png)

- You will find that Visual Studio Code is now connected to the remote workspace.

![](./assets/vscode_devcontainer_workspace.png)

On the first start, the website is automatically generated and served on [a local development server](http://localhost:1313) that you can use this container to test your developments.

![](./assets/vscode_open_browser.png)

- Locate the Visual Studio Code console and press <kbd>Ctrl</kbd>+<kbd>C</kbd> to exit the local development server.

- Open the Visual Studio Code integrated terminal and type `hugo` to build the static website after a change. You can also type `hugo server` to run the local development server.

![](./assets/vscode_serve_localhost.png)
