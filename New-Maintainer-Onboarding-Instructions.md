<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

- [Introduction ](#introduction)
- [Credentials](#credentials)
- [Streetlives Architecture Overview](#streetlives-architecture-overview)
   * [Back-end environments](#back-end-environments)
   * [YourPeer](#yourpeer)
   * [GoGetta](#gogetta)
      + [Environments](#environments)
- [Setup a local dev environment](#setup-a-local-dev-environment)
   * [Run YourPeer.nyc front-end locally, and use cloud-hosted streetlives-api back-end](#run-yourpeernyc-front-end-locally-and-use-cloud-hosted-streetlives-api-back-end)
   * [Run YourPeer.nyc front-end locally, host streetlives-api back-end locally](#run-yourpeernyc-front-end-locally-host-streetlives-api-back-end-locally)
      + [Run front-end locally](#run-front-end-locally)
      + [Check out the back-end](#check-out-the-back-end)
      + [Open a new issue and request to be onboarded](#open-a-new-issue-and-request-to-be-onboarded)
      + [Run streetlives-api application](#run-streetlives-api-application)
      + [Run yourpeer application, and point it to the local back-end](#run-yourpeer-application-and-point-it-to-the-local-back-end)
   * [Run everything locally:  YourPeer.nyc front-end, streetlives-api back-end, and database](#run-everything-locally-yourpeernyc-front-end-streetlives-api-back-end-and-database)
      + [Setup local postgres ](#setup-local-postgres)
         - [Install Postgres ](#install-postgres)
         - [Setup postgres for local login with password authentication ](#setup-postgres-for-local-login-with-password-authentication)
         - [Create the Streetlives user, streetlives database, and the test database ](#create-the-streetlives-user-streetlives-database-and-the-test-database)
         - [Load a copy of the data into local Streetlives database ](#load-a-copy-of-the-data-into-local-streetlives-database)
      + [Run the back-end locally and connect it to the local database](#run-the-back-end-locally-and-connect-it-to-the-local-database)
- [Deployment](#deployment)
   * [YourPeer.nyc front-end](#yourpeernyc-front-end)
   * [streetlives-api backennd](#streetlives-api-backennd)
   * [Database](#database)
- [License](#license)
- [Tools ](#tools)
   * [Squirrel SQL ](#squirrel-sql)
- [Auto-approval + merge procedure (Codex + QA)](#auto-approval-merge-procedure-codex-qa)
      + [Overview](#overview)
   * [Why the requirements differ](#why-the-requirements-differ)
      + [`yourpeer.nyc` (2 approvals)](#yourpeernyc-2-approvals)
      + [`streetlives-api` (1 approval) and `streetlives-web` (1 approval)](#streetlives-api-1-approval-and-streetlives-web-1-approval)
   * [Step-by-step procedure](#step-by-step-procedure)
      + [`yourpeer.nyc` PRs (2 approvals)](#yourpeernyc-prs-2-approvals)
      + [`streetlives-api` and `streetlives-web` PRs (1 approval)](#streetlives-api-and-streetlives-web-prs-1-approval)
   * [What happens after merge (auto-deploy destinations)](#what-happens-after-merge-auto-deploy-destinations)
   * [Practical guidance](#practical-guidance)

<!-- TOC end -->

# Introduction 

These are instructions on how to onboard a new maintainer to Streetlives. 

# Credentials


New account credentials will be created and shared for the following services:

1. Slack
2. AWS
3. Heroku
4. ...

# Streetlives Architecture Overview

Streetlives supports two main web applications: 
1. [YourPeer.nyc](https://github.com/streetlives/yourpeer.nyc/): A new resource directory application. 
2. [GoGetta.nyc](https://gogetta.nyc/): A resource directory aplication, as well as an editor inferface (at [GoGetta.nyc/team](https://www.gogetta.nyc/team/))


## Back-end environments

There are two deployed environments for the streetlives-api back-end, and two deployed environments for the database: 

* PROD: [API endpoint](https://w6pkliozjh.execute-api.us-east-1.amazonaws.com/prod)
* test: [API endpoint](https://w6pkliozjh.execute-api.us-east-1.amazonaws.com/Stage)

For more information on the Streetlives API, see [this document](https://docs.google.com/document/d/1xhHZOIvtluaSnM2FeC63Fc0weyJetIDzDMQn7vPXzQY/edit?tab=t.0). 

## YourPeer

1. [YourPeer.nyc](https://github.com/streetlives/yourpeer.nyc/): NextJS front-end, hosted on Heroku. [Repository](https://github.com/streetlives/yourpeer.nyc/)
2. [streetlives-api](https://github.com/streetlives/streetlives-api): Node.js back-end hosted on AWS Lambda. Communicates with YourPeer.nyc via REST API. [Repository](https://github.com/streetlives/streetlives-api)
3. Database: PostgreSQL database running on RDS

There are multiple deployed environments for the YourPeer.nyc front-end:

1. [Prod](https://yourpeer.nyc/): Uses the PROD back-end.
2. [Staging](https://staging.yourpeer.nyc/): Uses the PROD back-end.
3. [Test](https://test.yourpeer.nyc/): Uses the test back-end. 
4. Pull Request: Uses Heroku Review Apps to deploy the application automatically whenever a new pull request is created on [YourPeer.nyc](https://github.com/streetlives/yourpeer.nyc/) repository. These depoyed applications use the test back-end

## GoGetta

1. [GoGetta.nyc](https://gogetta.nyc/): React/Redux front-end, hosted on AWS S3/Cloudflare. [Repository](https://github.com/streetlives/streetlives-web)
2. [streetlives-api](https://github.com/streetlives/streetlives-api): Node.js back-end hosted on AWS Lambda. Communicates with YourPeer.nyc via REST API. [Repository](https://github.com/streetlives/streetlives-api)
3. Database: PostgreSQL database running on RDS

### Environments

Two environments:
* [PROD](https://gogetta.nyc/): Uses the PROD back-end
* [Test](https://test.gogetta.nyc/): Uses the test back-end

# Setup a local dev environment

There are different ways to run the application locally. In order of difficulty (simplest to most advanced):
1. Run YourPeer.nyc front-end locally, and use cloud-hosted streetlives-api back-end. This is suitable when only changes to the front-end are needed.
2. Run YourPeer.nyc front-end locally, host streetlives-api back-end locally, and use cloud-hosted test database. This is needed when making changes to streetlives-api back-end that do not require changes to the database schema. 
3. Run everything locally:  YourPeer.nyc front-end, streetlives-api back-end, and database. This is needed when making changes to the database schema. These should be tested locally so as not to break the deployed test environment.

## Run YourPeer.nyc front-end locally, and use cloud-hosted streetlives-api back-end

```
git clone git@github.com:streetlives/yourpeer.nyc.git
npm install
```

Use the following vscode run configuration to run the application locally in vscode: [`Next.js: debug server-side (https/remote dev)`](https://github.com/streetlives/yourpeer.nyc/blob/main/.vscode/launch.json#L25)

## Run YourPeer.nyc front-end locally, host streetlives-api back-end locally

### Run front-end locally

```
git clone git@github.com:streetlives/yourpeer.nyc.git
```

### Check out the back-end

```
git clone git@github.com:streetlives/streetlives-api.git
```

### Open a new issue and request to be onboarded

Open a new issue with the following:

1. Your Github account name
2. Your IP address

An envfile called `.env.remote.dev` will be sent to you on slack, which contains credentials to login to the RDS test database; and your IP address will be added to the AWS whitelist. Put .env.remote.dev in streetlives-api project directory (after cloning the project - see below). 

### Run streetlives-api application

```
npm install
source .env.remote.dev
PORT=3001 npm start
```
### Run yourpeer application, and point it to the local back-end

Use the following vscode run configuration to run the application locally in vscode: [`Next.js: debug server-side (https/local)`](https://github.com/streetlives/yourpeer.nyc/blob/main/.vscode/launch.json#L15)

## Run everything locally:  YourPeer.nyc front-end, streetlives-api back-end, and database

### Setup local postgres 

**Note**: these instructions are specific to Ubuntu 22.04. You will need different instructions to set up your local postgres database on other operating systems. 

#### Install Postgres 

```
sudo apt install postgresql postgresql-14-postgis-3
```


#### Setup postgres for local login with password authentication 

Make sure you can login to your local postgresql database using a password for authentication. Something like this:

```
local   all             streetlives                                md5
```

#### Create the Streetlives user, streetlives database, and the test database 

Login to database as administrator. Here's how I do this on ubuntu:

```
sudo bash
su postgres
psql
```

By default, in ubuntu, this will allow you to login to the database without a specifying a password. 

Then, as postgres user, from psql shell:

```
create user streetlives with password 'password';
create database streetlives_prod with owner streetlives;
```

Logout and log back into the new database with user streetlives:

`psql -d streetlives_prod`

```
create extension postgis  schema public;
```

#### Load a copy of the data into local Streetlives database 

As your user (not postgres user), cd in project directory streetlives-api. You will dump a copy of the test database, then restore it to your local:

```
source .env.remote.dev
./scripts/backup.sh
sed -i 's/devuser/streetlives/g' prod-`date +%F`.sql
source .env.local
./scripts/restore-from-sql.sh
```
### Run the back-end locally and connect it to the local database

```
npm install
source .env.local
PORT=3001 npm start
```

# Deployment

## YourPeer.nyc front-end

When you create a pull request, Heroku Review Apps will automatically deploy your branch. This is configured to point to the test back-end.

When you merge to main, your app will be automatically deployed [test.yourpeer.nyc](https://test.yourpeer.nyc/).

In order to deploy to prod, through the Heroku dashboard:
1. Manually build and deploy staging from main branch.
2. Promote staging to prod.

*Note*: Do *not* promote test to prod. Otherwise prod will point to the test database, which will cause a great deal of confusion.

## streetlives-api backennd

To build deploy the test environment:

`AWS_PROFILE=streetlives npm run package-deploy:dev`

To build deploy the prod environment:

`AWS_PROFILE=streetlives npm run package-deploy:prod`

## Database

Database migrations are handled through the sequelize cli. Migrations are stored in the streetlives-api respository. 

Use `npm run sequelize:db:migration:generate` to initialize a new, empty migration. 

Use `npm run sequelize:db:migrate` to run a migration. 

You should have an env file for: local, test and prod environments (e.g. .env.local, .env.remote.dev, .env.remote.prod). You should source each of these files to control where you want to deploy the db migration.

# License

Ensure that each source file includes the correct license header template, like this: 

```
Copyright (c) 2024 Streetlives, Inc., [your name]

Use of this source code is governed by an MIT-style
license that can be found in the LICENSE file or at
https://opensource.org/licenses/MIT.
```

# Tools 

## Squirrel SQL 

```
~/.local/squirrel-sql-4.2.0/squirrel-sql.sh
```

Connect to your local database with:

```
URL: jdbc:postgresql:streetlives_prod
Username: streetlives
Password: password
```



# Auto-approval + merge procedure (Codex + QA)

### Overview

We use different approval requirements depending on the repo:

* **`yourpeer.nyc`**: **2 approvers required**

  1. **Code review approval** (can be **Codex** *or* a human reviewer)
  2. **QA approval** (currently **human-in-the-loop**, typically Adam or another team member)

* **`streetlives-api`** and **`streetlives-web`**: **1 approver required**

  * **Code review approval** (can be **Codex** *or* a human reviewer)

## Why the requirements differ

### `yourpeer.nyc` (2 approvals)

`yourpeer.nyc` uses **Heroku**, which automatically deploys a per-PR environment (“review app”). That means we can do QA against the PR’s deployed site before merging, so we require a dedicated QA approval.

### `streetlives-api` (1 approval) and `streetlives-web` (1 approval)

We **don’t yet** have automated per-PR “review app” environments for these repos. QA often has to happen in shared/dev environments, so we currently require **code review only**, and we can automate that approval via Codex.


## Step-by-step procedure

### `yourpeer.nyc` PRs (2 approvals)

1. **Open a PR**
2. **Get code review approval**

   * Preferably via **Codex auto-approval** (or a human reviewer)
3. **QA the deployed PR environment**

   * For now, QA is done by **Adam or another team member**
   * This is the required “human-in-the-loop” step today
4. **Get QA approval**
5. **Merge once both approvals are present**

**Future goal:** automate QA using **AI-driven testing (Playwright MCP)**, so QA approval can eventually be automated too.

### `streetlives-api` and `streetlives-web` PRs (1 approval)

1. **Open a PR**
2. **Get code review approval**

   * Preferably via **Codex auto-approval** (or a human reviewer)
3. **Merge to `develop`/`master` once approved**

## What happens after merge (auto-deploy destinations)

Merges to `main` / `master` / `develop` automatically deploy to test environments:

* **`yourpeer.nyc` →** `test.yourpeer.nyc`
* **`streetlives-web` →** `test.gogetta.nyc`
* **`streetlives-api` →** `https://w6pkliozjh.execute-api.us-east-1.amazonaws.com/Stage/`

## Practical guidance

* If you’re working in **`yourpeer.nyc`**, your fastest path is:

  * **Get Codex code-review approval**, then
  * **Request QA approval** from Adam (or another teammate), based on the deployed review environment.
* If you’re working in **`streetlives-api`** or **`streetlives-web`**, aim for:

  * **Codex code-review approval**, then merge once approved.

