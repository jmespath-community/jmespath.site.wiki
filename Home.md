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

- Open the Visual Studio Code integrated terminal and type `make html` to build the static website.

![](./assets/vscode_make_html.png)

- Type `. ./serve.sh &` to start a local web server in the background inside the dev container image.

![](./assets/vscode_serve_localhost.png)

- This will start a local web server and prompt to navigate to `http://localhost:8000`. Navigage and test your changes.

![](./assets/vscode_open_browser.png)