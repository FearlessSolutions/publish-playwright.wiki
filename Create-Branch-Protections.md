## Create a GitHub App

Follow the [GitHub instructions](https://docs.github.com/apps/creating-github-apps/setting-up-a-github-app/creating-a-github-app) for creating an app.

It should have at least the following permissions:

* Actions Access: Read-only

![Select read-only for Actions access](https://github.com/user-attachments/assets/286d6dc7-4949-4198-8647-6594533b83d2)

* Contents Access: Read and write

![Click read and write for Contents access](https://github.com/user-attachments/assets/7fe6c036-3187-4fb3-9e1c-c3bfd0c427b9)

* Metadata Access: Read-only (selected by default)

![Leave read-only for Metadata access](https://github.com/user-attachments/assets/0ff52ff3-ebde-48fa-9cf7-da7bfc306a8b)


## Generate Private Key for GitHub App

Open your new GitHub App.

![Open your new GitHub App](https://github.com/user-attachments/assets/6b9428c2-1422-4049-8413-a87758e98679)

Scroll down to the Private keys section and click the “Generate a private key” button

![Scroll down to the Private keys section and click the "Generate a private key button](https://github.com/user-attachments/assets/ad791f48-0974-4786-b592-1a3daa044809)

This will automatically download a `.pem` file with your new private key to your computer.

Scroll back up and click on Install App and [install your GitHub App](https://docs.github.com/en/apps/using-github-apps/installing-your-own-github-app) in your repository.

![Scroll to top and click on the Install App link in the left sidebar](https://github.com/user-attachments/assets/1ce6cad2-62dc-4aaf-852f-428191688485)

## Add Repository Keys

Open your new GitHub App and copy your “App ID” from your GitHub App

![Open your new GitHub App and copy the App ID](https://github.com/user-attachments/assets/c9c1b6d8-105b-4201-b770-42e69b30d223)

Open your GitHub repository and click Settings > Secrets and variables > Actions

![Open your GitHub repository and click the Settings tab and click Secrets and variables in the left sidebar and then click Action in the sub-menu](https://github.com/user-attachments/assets/20e0a505-b3ce-4b26-9b84-8b1a18b55e46)

Click the “Variables” tab and click the “New repository variable” button

![Click the Variables tab and click the New repository variable button](https://github.com/user-attachments/assets/317ccb57-d2df-4fbf-a5d3-55ad16cbfbd6)

Enter “APP_ID” in the Name field and paste your App Id from above into the Value field. Click the “Add variable” button to save the variable.

![Enter APP_ID in the Name field and past your app id from the GitHub app into the Value field](https://github.com/user-attachments/assets/d2ffa7cb-13f7-42a3-a361-e876eee6d7dc)

Click the Secrets tab and click the New repository secret button.

![Click the Secrets tab and click the New repository secret button](https://github.com/user-attachments/assets/686291ee-cb78-43a6-84f7-1578a7ae0dc4)

Enter “PRIVATE_KEY” in the Name field. Copy the contents from the `.pem` file that was downloaded to your computer and paste it in the Secret field. Click the “Add secret” button.

![Enter PRIVATE_KEY in the Name field and copy the contents from the .pem file that was downloaded to your computer and paste it in the Secret field](https://github.com/user-attachments/assets/2be4fc17-0426-48ca-8981-9fc746974388)

## Create the Branch Protection Ruleset

Open GitHub and click on Settings > Branches

![Open GitHub and click on the Settings tab and then Branches in the left sidebar](https://github.com/user-attachments/assets/719126f0-c426-4e3f-b7d5-0e21e3a69d6b)

Click the “Add branch ruleset” button

![Click the Add branch ruleset button](https://github.com/user-attachments/assets/bf16fd09-6b3f-40be-b309-bf316cf01206)

Name the rule and click the “Disabled” button and then click “Active”

![Name the rule and click the Disabled button and click Active in the dropdown](https://github.com/user-attachments/assets/d6781122-9d21-485d-8767-e43b47510626)

Add your new GitHub Action as a bypass for the rule

![Add your new GitHub Action as a bypass for the rule](https://github.com/user-attachments/assets/4aa05803-d49b-461a-83a9-37b34743ee4b)

Leave the bypass as “Always allow”

![Leave the bypass as Always allow](https://github.com/user-attachments/assets/f0a5d4ef-f7de-4bdd-8d72-8fb958dbffad)

Click the “Add target” button and then click “include by pattern”

![Click the Add target button and then click include by pattern in the dropdown](https://github.com/user-attachments/assets/e96efc7c-2b0b-421d-b273-987e41388c06)

Enter “gh-pages” into the Branch naming pattern field and click the “Add Inclusion pattern” button

![Enter gh-pages into the Branch naming pattern field and click the Add Inclusion pattern button](https://github.com/user-attachments/assets/670e1a24-255e-46f5-987c-56d16dcc5c7d)

Leave the default Branch rules selected and click Require a pull request before merging

![Leave the default Branch rules select and click Require a pull request before merging](https://github.com/user-attachments/assets/264e6e4e-047f-477a-a40d-252e4552c703)

Set the options that you would like for pull request requirement

![Set the options that you would like for pull request requirements](https://github.com/user-attachments/assets/a8976a35-af3f-49f7-81e8-0ea81395d4a1)

Click the “Create” button to save the ruleset

*** 

<div align="right">Next: [[Create GitHub Actions Workflow for Publishing to GitHub Pages]]</div>
