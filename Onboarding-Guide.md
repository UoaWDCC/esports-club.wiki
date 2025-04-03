If you're new to the esports-club repository, this page will help you setup all necessary prerequisites to get you started!

# Prerequisites

Before starting development in the repository, please make sure you have the following prerequisite software.

- VS Code: A powerful and lightweight code editor with extensions that make development easier.  https://code.visualstudio.com/
- Git: A version control system that lets us collaborate on code efficiently.  https://git-scm.com/
- Node.js: A JavaScript runtime that lets you run backend code and install dependencies for our project. https://nodejs.org/
- pnpm: A fast, efficient package manager for Node.js projects. It saves disk space and speeds up installations. Install it after setting up Node.js by running:
```npm install -g pnpm```

# Setting up the project

### 1. Clone the repository.

```sh
git clone https://github.com/UoaWDCC/esports-club.git
cd esports-club
```

### 2. Install Dependencies
```sh
pnpm install
```

### 3. Running the Project
To start the development server, run:
```sh
pnpm dev
```

This will launch the application at `http://localhost:3000`.

## Environment Variables  
If you encounter an error like `Invalid environment variables...` or `missing secret!` when running the app for the first time, it's likely due to missing environment variables.  

We use environment variables (outlined in `.env.example`) to manage sensitive secrets that should not be committed to the repository. Refer to [this spreadsheet](https://docs.google.com/spreadsheets/d/19fxQQ63qnFUJpMFC2ADEL0S5KRWp9Xls3LqC1WwmcmM/edit?gid=0#gid=0) for the required secrets for local development. 

## Formatting and Linting  
To maintain code consistency, install the following extensions in **VSCode**:  

- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) – Formats files automatically to ensure a uniform code style.  
- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) – Enforces coding standards and catches potential issues.  

For any questions, feel free to ask in the team chat!  
