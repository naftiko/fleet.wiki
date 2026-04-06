# Getting Started

## Prerequisites

- An up-to-date [Docker Desktop](https://www.docker.com/products/docker-desktop/) running
- A GitHub Token with `repo` permission → https://github.com/settings/tokens

## Installation

### 1. Create a `docker-compose.yml` file

Copy the content below into a new file named `docker-compose.yml` on your machine:

```yaml
services:
  backstage:
    image: ghcr.io/naftiko/backstage:latest
    ports:
      - "7007:7007"
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: backstage
      POSTGRES_PASSWORD: backstage
      GITHUB_TOKEN: your_token_here  # <-- replace with your GitHub token
    depends_on:
      - postgres

  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: backstage
      POSTGRES_PASSWORD: backstage
      POSTGRES_DB: backstage
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

> **💡 Make sure your GitHub Token has the `repo` permission.**

---
### 2. Launch Backstage

```bash
docker compose up
```
Open your browser at http://localhost:7007

<img src="https://naftiko.github.io/docs/images/technology/backstage/create-templates.png" width="600">

---
### 3. Create a new Naftiko Capability

* Once you are on the Backstage application, go to the "Create" menu (at the bottom of the left-hand menu). You should see two templates: the Backstage example template for Node.js, and the Naftiko Capability template.

<img src="https://naftiko.github.io/docs/images/technology/backstage/naftiko-template-step-1.png" width="600">

* Click on 'Choose' button of the Naftiko Capability template. A form will appear and ask you to enter several pieces of information.
  * The name of your capability. Choose a business name (for example, register-customer).
  * Do you want to create an empty component or choose which adapter types will be exposed? If you select empty, the developer will have to configure it manually. Otherwise, the various adapters will be pre-populated.

<img src="https://naftiko.github.io/docs/images/technology/backstage/naftiko-template-step-2.png" width="600">

* Then click on 'Next' button. The second form is about your source code tool (only GitHub for the demo)
  * Type your GitHub username
  * Type the name of the repo you want to create to host your service component (for example, register-customer-repo).

<img src="https://naftiko.github.io/docs/images/technology/backstage/naftiko-template-step-3.png" width="600">

* At last click on 'Review' button. A summary of the entered parameters will be displayed. You can then finalize by clicking on the 'Create' button.

<img src="https://naftiko.github.io/docs/images/technology/backstage/naftiko-template-step-4.png" width="600">

---
### 4. Scaffold the GitHub repository

Once you click on the 'Create' button, a screen displays the various actions performed by Backstage. For each step, if an error occurs, it will be displayed; otherwise, the step turns green.

```
The user clicks on Create
        │
        ▼
Backstage pulls the skeletons files and completes them with the entered variables.
        │
        ▼
Backstage pushes the results files to a new GitHub repo
        │
        ▼
Backstage creates a new service component linked to this new repo, and adds it in its catalog
        │
        ▼
Summary informations are displayed (link to the new repo...).
```

<img src="https://naftiko.github.io/docs/images/technology/backstage/naftiko-template-step-5.png" width="600">

---
### 5. Further editing the Naftiko Capability

* You can now see a new service component in the Backstage catalog (for example `register-customer` from the Home page). 

* Click on it and you will access the details of the component. In addition to the wealth of information, you have access to the GitHub link of the repository. So you can pull it and start working from the canvas.
