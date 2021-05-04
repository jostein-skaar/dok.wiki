# Azure Functions

[Azure Functions Core Tools](https://github.com/Azure/azure-functions-core-tools) last ned msi eller: `npm i -g azure-functions-core-tools@3 --unsafe-perm true`

Lokal utvikling med [Storage Emulator](https://docs.microsoft.com/en-us/azure/storage/common/storage-use-emulator).

Brukes lettest slik: `"StorageAccountConnectionString": "UseDevelopmentStorage=true",`

# Tid
[Windows](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/default-time-zones)
`"WEBSITE_TIME_ZONE": "W. Europe Standard Time"`

[Linux](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)
`"TZ": "Europe/Oslo"`

# Terraform
[Storage Account som backend for state](https://www.terraform.io/docs/language/settings/backends/azurerm.html)