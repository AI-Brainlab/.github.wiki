You can use 'managed identity' to log in to Azure in the GitHub Action.

## The Problem

When you want to access the Azure resources, you need an account.

However, you may not want to store your credentials in the Organization repository because everyone on the team will use it.

## The solution

The common way to solve this is to create a common credential maybe an account or private-public key pairs.

In the new standard to authenticate with the cloud, we have `OpenID connect` (OIDC) which is designed for this scenario.

## How?

The idea is we create 1 OIDC account in Azure (per resource) and put the appropriate information in the GitHub repository secret. 

1. Go to Azure and Managed Identities resource.
2. Create a new Identity. The creating information is for billing and managing. I put it in the same resource group with the Azure Container Registry (ACR) I want to access.
3. Once it is created, go inside the created Managed Identity > Federated credentials. This is where we put the authentication information. In this menu, click `+ Add Credential`
4. Select `Configure a GitHub issued token to impersonate this application and deploy to Azure`. The form to put in the information will appear.
5. The actual endpoint is `Subject identifier` which is similar to username but this is per repository. We don't fill this directly, instead, we fill the form above which will reflect what `Subject identifier` is. So fill in `Organization` as `AI-Brainlab` and `Repository` as `<Your REPO name>` which I put `frontend_template`. The `Entity` is more like a fine-grained control. This depends on your design but I select `Environment` which I will then put `template` (you could put `dev`, `staging`, or maybe `production`) as a value. My final `Subject identifier` is `repo:AI-Brainlab/frontend_template:environment:template`.
6. Add a Name with any unique name. Please make it meaningful.

Once you save, now we will treat this `Managed Identities` as an account which means we have to assign this to a role in ACR.

1. Go to ACR. Here I use `aibrainlabtemplate` ACR.
2. Go to `Access control (IAM)` and `+ Add` > `Add role assignment` (if it says `(disabled)`, it means you don't have permission to assign. Contact an Admin).
3. In the assignment page, select a role and member as the `Managed Identities` we created.

Now we go to GitHub Repository to configure the GitHub Action workflow.

1. In the repository, go to `Settings`. Find `Security` > `Scretes and variables` > `Actions`
2. Create the following Repository secretes 
  - `AZURE_CLIENT_ID`: The `Client ID` of the managed identity
  - `AZURE_SUBSCRIPTION_ID`: The `Subscription ID` of the managed identity
  - `AZURE_TENANT_ID`: The `Tenant ID` which is the ID of Azure Active Directory
3. Create or Copy the login example from [here](https://github.com/AI-Brainlab/.github/blob/main/workflow-templates/login-azure-identity.yml) (if we pay for GitHub Organization or use a public repository, you can select a template within the `Actions` menu)
4. Once pushed, try to run the Action and see if it works.

Good Luck!!!!!


## Reference

- https://github.com/marketplace/actions/azure-login

