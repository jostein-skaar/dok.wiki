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

## GitHub Actions
[GitHub Action - Setup Terraform](https://github.com/marketplace/actions/hashicorp-setup-terraform)
[Automate Terraform with GitHub Actions](https://learn.hashicorp.com/tutorials/terraform/github-actions)
[Azure Provider: Authenticating using a Service Principal with a Client Secret](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/guides/service_principal_client_secret)

## State i backend
[Tutorial: Store Terraform state in Azure Storage](https://docs.microsoft.com/en-us/azure/developer/terraform/store-state-in-azure-storage)
[Storage Account som backend for state](https://www.terraform.io/docs/language/settings/backends/azurerm.html)