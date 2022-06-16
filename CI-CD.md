# GitHub Actions

## Bruk
- [Miljøvariabler](https://docs.github.com/en/actions/reference/environment-variables)

### Node.js-versjon:
Kan bruke setup-node og angi versjon som for eksempel '12', '12.x', eller '>=12.0.0'.
```
      - uses: actions/setup-node@v2
        with:
          node-version: '>=12.0.0'
```

Kan bruke en matrix-strategi slik at det lages flere bygg.

```
    runs-on: ubuntu-latest    
    strategy:
      matrix: # Tester ut å bruke både Node.js 12 og 14.
        node-version: [12.x, 14.x]
```

## Lage
- [Creating Actions](https://docs.github.com/en/actions/creating-actions/about-actions)
- [Toolkit for Node.js](https://github.com/actions/toolkit)

### [Create a JavaScript Action using TypeScript](https://github.com/actions/typescript-action)
- Bygger lokalt og ender opp med enten:
-- En enkelt index.js.fil, eller
-- JS-filer, node_modules og alt som trengs.

### [Versjonering](https://github.com/actions/toolkit/blob/master/docs/action-versioning.md)
```
git tag -fa v1 -m "Oppdaterer v1-taggen"
git push origin v1 --force
```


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

## Outputs til GHA Secrets
```
    steps:
      - run: echo "environment er ${{ env.miljo }}"
      - uses: actions/checkout@v2
      - uses: hashicorp/setup-terraform@v1
        with:
          terraform_version: '>=1.0.0'
          terraform_wrapper: false

      # terraform init, apply etc...
      
      - name: gh secret set
        shell: bash
        run: |
          gh auth login --with-token <<< "${{ secrets.gh_token }}"          
          gh secret set AZURE_STATIC_WEB_APPS_API_TOKEN --body $(terraform -chdir="${{ env.iac_mappe }}" output swa_token)          
          gh secret set FA_HOSTNAME --body $(terraform -chdir="${{ env.iac_mappe }}" output fa_hostname)     

      # Dette er en hack for å kunne se hva som er i en secret.
      - run: echo ${{ secrets.test2 }} | sed 's/./& /g'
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

# Octopus
For å bruke variabler som er satt i et steg med `Set-OctopusVariable`, må man sette en vanlig prosjektvariabel (eller lignende?) og referere slik: `#{Octopus.Action[Navnet til steget].Output.Variabelnavnet}`