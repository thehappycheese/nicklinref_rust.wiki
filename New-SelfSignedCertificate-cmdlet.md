- [1. Docs and Examples](#1-docs-and-examples)
- [2. Create Temporary Certificates for Use During Development](#2-create-temporary-certificates-for-use-during-development)
	- [2.1. Self-signed root authority certificate](#21-self-signed-root-authority-certificate)
- [3. New certificate signed by a root authority certificate](#3-new-certificate-signed-by-a-root-authority-certificate)
- [4. Installing a Certificate in the Trusted Root Certification Authorities Store](#4-installing-a-certificate-in-the-trusted-root-certification-authorities-store)
	- [4.1. To install a self-signed certificate in the Trusted Root Certification Authorities](#41-to-install-a-self-signed-certificate-in-the-trusted-root-certification-authorities)
- [5. Nick's Notes](#5-nicks-notes)
	- [5.1. `-DnsName`](#51--dnsname)
	- [5.2. `-Type`](#52--type)

## 1. Docs and Examples

Docs and Examples for the `New-SelfSignedCertificate` cmdlet are here: <https://docs.microsoft.com/en-us/powershell/module/pki/new-selfsignedcertificate?view=windowsserver2019-ps>

## 2. Create Temporary Certificates for Use During Development

From <https://docs.microsoft.com/en-us/dotnet/framework/wcf/feature-details/how-to-create-temporary-certificates-for-use-during-development>

Having a certificate chain enables you to scope a set of certificates where typically the root authority is from your organization or business unit. To emulate this at development time, you can create two certificates to satisfy the security requirements. The first is a self-signed certificate that is placed in the Trusted Root Certification Authorities store, and the second certificate is created from the first and is placed in either the Personal store of the Local Machine location, or the Personal store of the Current User location. This topic walks through the steps to create these two certificates using the PowerShell New-SelfSignedCertificate) cmdlet.

> Important
>
> The certificates that the New-SelfSignedCertificate cmdlet generates are provided for testing purposes only.
>
> By default, the New-SelfSignedCertificate cmdlet creates certificates that are self-signed and these certificates are insecure. Placing the self-signed certificates in the Trusted Root Certification Authorities store enables you to create a development environment that more closely simulates your deployment environment.

### 2.1. Self-signed root authority certificate

The following command creates a self-signed certificate with a subject name of "RootCA" in the Current User Personal store.

```PowerShell
$rootCert = New-SelfSignedCertificate `
-CertStoreLocation Cert:\CurrentUser\My `
-DnsName "RootCA" `
-TextExtension @("2.5.29.19={text}CA=true") `
-KeyUsage CertSign,CrlSign,DigitalSignature
```

We need to export the certificate to a PFX file so that it can be imported to where it's needed in a later step. When exporting a certificate with the private key, a password is needed to protect it. We save the password in a SecureString and use the Export-PfxCertificate cmdlet to export the certificate with the associated private key to a PFX file. We also save just the public certificate into a CRT file using the Export-Certificate cmdlet.

```PowerShell
[System.Security.SecureString]$rootCertPassword = `
ConvertTo-SecureString `
-String "password" `
-Force `
-AsPlainText

[String]$rootCertPath = `
Join-Path `
-Path 'cert:\CurrentUser\My\' `
-ChildPath "$($rootCert.Thumbprint)"

Export-PfxCertificate `
-Cert $rootCertPath `
-FilePath 'RootCA.pfx' `
-Password $rootCertPassword

Export-Certificate `
-Cert $rootCertPath `
-FilePath 'RootCA.crt'
```

## 3. New certificate signed by a root authority certificate

The following command creates a certificate signed by the RootCA with a subject name of "SignedByRootCA" using the private key of the issuer.

```PowerShell
$testCert = `
  New-SelfSignedCertificate `
 -CertStoreLocation Cert:\CurrentUser\My `
 -DnsName "SignedByRootCA" `
 -KeyExportPolicy Exportable `
 -KeyLength 2048 `
 -KeyUsage DigitalSignature,KeyEncipherment `
 -Signer $rootCert
```



Similarly, we save the signed certificate with private key into a PFX file and just the public key into a CRT file.

```PowerShell
[String]$testCertPath = `
 Join-Path `
 -Path 'cert:\CurrentUser\My\' `
 -ChildPath "$($testCert.Thumbprint)"

Export-PfxCertificate `
 -Cert $testCertPath 
 -FilePath testcert.pfx 
 -Password $rootCertPassword

Export-Certificate `
-Cert $testCertPath `
-FilePath testcert.crt
```

## 4. Installing a Certificate in the Trusted Root Certification Authorities Store

Once a self-signed certificate is created, you can install it in the Trusted Root Certification Authorities store. Any certificates that are signed with the certificate at this point are trusted by the computer. For this reason, delete the certificate from the store as soon as you no longer need it. When you delete this root authority certificate, all other certificates that signed with it become unauthorized. Root authority certificates are simply a mechanism whereby a group of certificates can be scoped as necessary. For example, in peer-to-peer applications, there is typically no need for a root authority because you simply trust the identity of an individual by its supplied certificate.

### 4.1. To install a self-signed certificate in the Trusted Root Certification Authorities

1. Open the certificate snap-in. For more information, see How to: View Certificates with the MMC Snap-in.
1. Open the folder to store the certificate, either the Local Computer or the Current User.
1. Open the Trusted Root Certification Authorities folder.
1. Right-click the Certificates folder and click All Tasks, then click Import.
1. Follow the on-screen wizard instructions to import the RootCA.pfx into the store.

## 5. Nick's Notes

### 5.1. `-DnsName`

The `-DnsName` specified will be the `Subject Name` and must match the host name of the web service using it. This means that in the how-to above,`"SignedByRootCA"` should be replaced with `"localhost"`.

Alternatively, you can use anything for the Subject Name, and add `Subject Alternative Name`s to the certificate. This can be achieved using the `-TextExtension` field,:

`- DnsName "AnythingYouWant" -TextExtension @("2.5.29.17={text}DNS=A&DNS=B&DNS=C&DNS=localhost")`

I think this can also be achieved by simply listing them after the main `-DnsName` command like this:

`-DnsName "AnythingYouWant", "A.com","B.com.au","www.C.com","localhost"`

From my interpretation of the docs:

- The first DNS name is saved as the `Subject Name`.
- If no signing certificate is specified, the first DNS name is also saved as the Issuer Name.
- All following names are saved as `Subject Alternative Names`

### 5.2. `-Type`

The default value is "SSLServerAuthentication" which is exactly what we want.


