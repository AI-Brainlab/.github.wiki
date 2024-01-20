You can use 'managed identity' to log in to Azure in the GitHub Action.

## The Problem

When you want to access the Azure resources, you need an account.

However, you may not want to store your credentials in the Organization repository because everyone on the team will use it.

## The solution

The common way to solve this is to create a common credential maybe an account or private-public key pairs.

In the new standard to authenticate with cloud, we have `OpenID connect` (OIDC)