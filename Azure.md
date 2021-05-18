# Azure Functions

## [Regioner / locations](https://github.com/Azure/azure-extensions-cli/blob/master/regions.go)
Innputt blir normalisert med `region.ToLower()` og `region.Replace(' ', '')`. Det betyr at "West Europe", "WestEurope" og "westeurope" i praksis blir det samme.


[Azure Functions Core Tools](https://github.com/Azure/azure-functions-core-tools) last ned msi eller: `npm i -g azure-functions-core-tools@3 --unsafe-perm true`

Lokal utvikling med [Storage Emulator](https://docs.microsoft.com/en-us/azure/storage/common/storage-use-emulator).

Brukes lettest slik: `"StorageAccountConnectionString": "UseDevelopmentStorage=true",`

# Tid
[Windows](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/default-time-zones)
`"WEBSITE_TIME_ZONE": "W. Europe Standard Time"`

[Linux](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)
`"TZ": "Europe/Oslo"` eller er det WEBSITE_TIME_ZONE for Linux også?

Uansett, dette fungerer ikke for Linuz Consumption Plan per nå [mer info](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer?tabs=csharp#ncrontab-time-zones).

# Terraform

## Diverse linker
- [Deploying Multiple Environments with Terraform](https://medium.com/capital-one-tech/deploying-multiple-environments-with-terraform-kubernetes-7b7f389e622)

## GitHub Actions
- [GitHub Action - Setup Terraform](https://github.com/marketplace/actions/hashicorp-setup-terraform)
- [Automate Terraform with GitHub Actions](https://learn.hashicorp.com/tutorials/terraform/github-actions)
- [Azure Provider: Authenticating using a Service Principal with a Client Secret](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/guides/service_principal_client_secret)
-[Eksempler azurerm](https://github.com/terraform-providers/terraform-provider-azurerm/tree/master/examples)
-[Quickstart fra Azure-repoet](https://github.com/Azure/terraform/tree/master/quickstart)

```
az ad sp create-for-rbac --role="Contributor" --scopes="/subscriptions/SUBSCRIPTION_ID"

{
  "appId": "...",
  "displayName": "...",
  "name": "...",
  "password": "...",
  "tenant": "..."
}
```

Disse verdiene mapper til Terraform slik:
```
client_id = appId
client_secret = password
tenant_id = tenant
```

Test login:
`az login --service-principal -u APP_ID -p PASSWORD --tenant TENANT`

Bruk i GitHub Actions. Må legges inn i repository secrets:
```
env:
  ARM_CLIENT_ID: ${{ secrets.ARM_CLIENT_ID }}
  ARM_CLIENT_SECRET: ${{ secrets.ARM_CLIENT_SECRET }}
  ARM_SUBSCRIPTION_ID: ${{ secrets.ARM_SUBSCRIPTION_ID }}
  ARM_TENANT_ID: ${{ secrets.ARM_TENANT_ID }}
```


## State i backend
[Tutorial: Store Terraform state in Azure Storage](https://docs.microsoft.com/en-us/azure/developer/terraform/store-state-in-azure-storage)
[Storage Account som backend for state](https://www.terraform.io/docs/language/settings/backends/azurerm.html)


# Service Principal og RBAC og sånn
[Using Azure Service Principal for RBAC as Deployment Credential](https://github.com/Azure/functions-action#using-azure-service-principal-for-rbac-as-deployment-credential)
Man kan gi mer spesifikk kontroll, men hvis man for eksempel oppretter ressursen med Terraform, så blir det litt høna og egget om å lage en RBAC akkurat for denne ressursen. Denne her gir tilgang for hele subscriptionen:
```
az ad sp create-for-rbac --name "mitt-app-navn" --role contributor --scopes /subscriptions/{SubscriptionId} --sdk-auth
```
