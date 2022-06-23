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

# Azure Storage
Dotnet: https://docs.microsoft.com/en-us/dotnet/api/overview/azure/storage

## Azure Tables
NuGet: Azure.Data.Tables

## Azure Blobs
NuGet: Azure.Storage.Blobs

### Index tags
Tags på en blob blir automatisk indeksert, og dette kan derfor brukes for å søke etter blobber. Men det har en del mangler:
- azurite støtter ikke tags
- kloning av en container bevarer ikke tags (den bevarer metadata)
- azcopy tar ikke med tags når en blob blir kopiert
- maks 10 søkbare tags
- bruker man Object replication så blir ikke tags kopiert (kun metadata)
- når man tar undelete på en blob, så blir den ikke reindeksert. Man må inn og pirke og gjøre en endring for at LastModified skal bli oppdatert og bloben bli reindeksert

