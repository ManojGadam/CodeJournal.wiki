# Steps to create an application gateway for the backend

- Create vnet and subnets(one subnet for the application gateway)
- Create the container and note its private ip
- Create a public ip
> - In portal can create on the fly
> - To create from cli use 
```
az network public-ip create --resource-group myResourceGroup --name myAGPublicIPAddress --allocation-method Static --sku Standard
```
Once done, create the application gateway in the portal or using
```
az network application-gateway create --name myAppGateway --location eastus --resource-group myResourceGroup --capacity 2 --sku Standard_v2 --http-settings-protocol http --public-ip-address myAGPublicIPAddress --vnet-name myVNet --subnet myAGSubnet --servers "$ACI_IP" --priority 100
```

#Common Errors encountered
HTTP 404 - Backend health saying that backend is not healthy. Ensure specify the appropriate backend port in the backend settings, http/https, dont override the hostname
HTTP 504 - Bad gateway - Make sure not to override the hostname by default the backend is configured to allow anyhostname as long as it is in the 5000 port. By overriding we have to configure kestrel again in the services to let backend know.
HTTP 401 - make sure to refresh the expired tokens
HTTP 404 - Make sure to use /api in the base url since it is the root at which application is listening
