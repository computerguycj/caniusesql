# Deploying the API to Azure Container Apps (stage 3, chunk 5)

One-time setup. After it, every push to `main` that touches `server/` or
`data.json` deploys automatically (.github/workflows/api.yml).

Goal: $0 a month. The Container Apps consumption plan's free monthly grant
(180,000 vCPU-seconds, 360,000 GiB-seconds and 2 million requests per
subscription) should cover this site. Azure has no hard spending cap on
pay-as-you-go, so the setup limits what can go wrong:

- at most 1 replica of 0.25 vCPU / 0.5 GiB, scaling to zero when idle,
  so the worst case (busy all month) is roughly $10–15;
- no Log Analytics workspace (it bills per GB of logs);
- a $1 budget alert (step 7), so any charge is noticed in days.

Run steps 1–5 in **Azure Cloud Shell** (portal.azure.com, the `>_` icon,
choose **Bash**). If it asks about storage, pick **No storage account
required**: an ephemeral session is free, a storage account isn't.

## 0. Do you have a subscription?

In Cloud Shell:

```bash
az account list --query "[].{name:name, id:id, state:state, offer:offerType}" -o table
```

- One row, state `Enabled`: use it.
- Several: pick one and run `az account set --subscription <id>`.
- None (or Cloud Shell won't start): create a subscription at
  azure.microsoft.com/free. It asks for a card. The free account's credit
  lasts 30 days; afterwards it has to be upgraded to pay-as-you-go to keep
  running, and the Container Apps free grant still applies after the upgrade.

## 1. Names

Paste this first in every new Cloud Shell session; later steps use it.

```bash
SUB=$(az account show --query id -o tsv)
TENANT=$(az account show --query tenantId -o tsv)
RG=caniusesql-rg
LOC=westus2
ENVNAME=caniusesql-env
APP=caniusesql-api
REPO=computerguycj/caniusesql
IMAGE=ghcr.io/computerguycj/caniusesql-api:latest
```

## 2. Make the image public (GitHub, in a browser)

github.com/users/computerguycj/packages/container/caniusesql-api/settings →
**Change visibility** → Public. Without this, step 3 fails to pull.

## 3. Create the container app

```bash
az provider register --namespace Microsoft.App --wait
az extension add --name containerapp --upgrade --only-show-errors
az group create --name $RG --location $LOC
az containerapp env create --name $ENVNAME --resource-group $RG --location $LOC --logs-destination none
az containerapp create --name $APP --resource-group $RG --environment $ENVNAME \
  --image $IMAGE --target-port 8080 --ingress external \
  --cpu 0.25 --memory 0.5Gi --min-replicas 0 --max-replicas 1
```

Check it, and note the hostname for the Vercel rewrite:

```bash
FQDN=$(az containerapp show --name $APP --resource-group $RG --query properties.configuration.ingress.fqdn -o tsv)
echo $FQDN
curl -s https://$FQDN/api/v2/health
```

## 4. Let GitHub Actions deploy (OpenID Connect, no stored secret)

An app registration Azure trusts only for tokens from this repo's
`production` environment, allowed to change only this container app.

```bash
CLIENT=$(az ad app create --display-name caniusesql-github-deploy --query appId -o tsv)
az ad sp create --id $CLIENT
az ad app federated-credential create --id $CLIENT --parameters "{
  \"name\": \"github-production\",
  \"issuer\": \"https://token.actions.githubusercontent.com\",
  \"subject\": \"repo:$REPO:environment:production\",
  \"audiences\": [\"api://AzureADTokenExchange\"]
}"
APPID=$(az containerapp show --name $APP --resource-group $RG --query id -o tsv)
az role assignment create --assignee $CLIENT --role Contributor --scope $APPID
echo "AZURE_CLIENT_ID=$CLIENT"; echo "AZURE_TENANT_ID=$TENANT"; echo "AZURE_SUBSCRIPTION_ID=$SUB"
```

## 5. Repository variables (GitHub, in a browser)

Repo → Settings → Secrets and variables → Actions → **Variables** tab →
New repository variable. Add these (none are secrets):

| Name | Value |
|---|---|
| `AZURE_CLIENT_ID` | from step 4 |
| `AZURE_TENANT_ID` | from step 4 |
| `AZURE_SUBSCRIPTION_ID` | from step 4 |
| `AZURE_RESOURCE_GROUP` | `caniusesql-rg` |
| `AZURE_CONTAINER_APP` | `caniusesql-api` (add this one last: it turns the deploy job on) |

Then Actions → API → **Run workflow** on `main`. The deploy job should go
green; if it fails at sign-in or with "authorization failed", the error
names what's missing.

## 6. Check what the proxies send (for the rate limit)

Turn on the client-IP log, stream the console, and load the site's search
(or `curl https://$FQDN/api/v2/health` from your own machine):

```bash
az containerapp update --name $APP --resource-group $RG --set-env-vars Logging__LogLevel__ClientIp=Debug
az containerapp logs show --name $APP --resource-group $RG --type console --follow
```

Copy a few `Peer …, X-Forwarded-For …` lines into the chat, then turn the
log off:

```bash
az containerapp update --name $APP --resource-group $RG --remove-env-vars Logging__LogLevel__ClientIp
```

`ForwardedHeaders__TrustedNetworks__0` (and `__1`, …) are set the same way
once the peer range is known.

## 7. Budget alert (portal)

Cost Management → Budgets → Add. Scope: the subscription. Amount: $1,
monthly. Alert at 100% of **actual** cost, to your email. It only warns;
it doesn't stop anything. To stop all spending: `az group delete --name
caniusesql-rg`.

## Undo everything

```bash
az group delete --name caniusesql-rg --yes
az ad app delete --id $(az ad app list --display-name caniusesql-github-deploy --query "[0].appId" -o tsv)
```

and delete the `AZURE_*` repository variables.
