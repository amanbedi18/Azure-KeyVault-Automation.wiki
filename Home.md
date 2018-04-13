# Azure-KeyVault-Automation
## Automation PowerShell scripts for Azure KeyVault

### This repository contains PowerShell scripts to accomplish the following common key vault management tasks:

1. Creating a self signed certificate to secure an AD application / uploading certificates to keyvault.
2. Creating an Azure AD application for authenticating users / service principals to access key vault with customized set of permissions.
3. Upload secrets to key vault.

_**Each folder has necessary automation scripts and supporting files to facilitate the mentioned functionality.**_
_**Below is how to run the scripts for the same:**_

## 1. Creating & uploading certificates to keyvault.

The _KeyVaultCertificates_ folder has 2 scripts:
### * NewKvAppCertificate.ps1

This script will help to create a self signed certificate secured by the user provided password to be used against the creation of Azure AD app (in the next step) to secure access to key vault to only authenticated users through the AD app.

The following are the script parameters:
* Password = password to secure the certificate with
* CertName = name of the certificate

On executing the script a self signed password protected certificate (valid for 5 years) will be created in same directory as that of the script execution path and the same will be imported in the "My" store of the local user.

**The thumbprint of the certificate will be written to the host and should be copied for next steps.**

### * UploadCertificatesToKV.ps1

This script will upload certificates to a given key vault (provided the executing azure account / service principal context has enough permissions to perform certificate upload operation on the key vault).

The following are the script parameters:
*  KeyVaultName = name of the key vault
* kvCertPath = local file path of the certificate to be uploaded
* kvCertPassword = password of the certificate

On executing the script the certificate will be uploaded to the key vault as a secured string and stored as a secret. The resource ID of the key vault and the secret will be written on to the host.

## 2. Creating AD application (secured by the self signed certificate) to secure access to the key vault to only authenticated users and enforce policies against service principals for read / write operations.

The _KeyVaultAdApp_ folder has 1 script:

### * SetupKeyVaultApplication.ps1

This script will create an AD application secured by the self signed certificate and add the application's service principal to be able to apply read / write operations on keys and secrets in the keyvault. Along with that it will also configure other user principal and app principal accounts for keyvault access as well as enable app service to store and retrieve certificates from the keyvault.

The following are the script parameters:
* WebApplicationName = 
* CertName = name of the certificate
* CertName = name of the certificate
* CertName = name of the certificate
* CertName = name of the certificate
* CertName = name of the certificate
* CertName = name of the certificate
