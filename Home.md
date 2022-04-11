
## Contents
- [ILicensePart](#Org-Reddragonit-LicenseGenerator-Interfaces-ILicensePart- 'Org.Reddragonit.LicenseGenerator.Interfaces.ILicensePart')
  - [IsEmpty](#Org-Reddragonit-LicenseGenerator-Interfaces-ILicensePart-0 'Org.Reddragonit.LicenseGenerator.Interfaces.ILicensePart.IsEmpty')
  - [CanLoad(element)](#Org-Reddragonit-LicenseGenerator-Interfaces-ILicensePart-1 'Org.Reddragonit.LicenseGenerator.Interfaces.ILicensePart.CanLoad(element)')
  - [Load(element)](#Org-Reddragonit-LicenseGenerator-Interfaces-ILicensePart-2 'Org.Reddragonit.LicenseGenerator.Interfaces.ILicensePart.Load(element)')
  - [ToElement(document)](#Org-Reddragonit-LicenseGenerator-Interfaces-ILicensePart-3 'Org.Reddragonit.LicenseGenerator.Interfaces.ILicensePart.ToElement(document)')
- [SignableLicense](#Org-Reddragonit-LicenseGenerator-SignableLicense- 'Org.Reddragonit.LicenseGenerator.SignableLicense')
  - [#ctor()](#Org-Reddragonit-LicenseGenerator-SignableLicense-8 'Org.Reddragonit.LicenseGenerator.SignableLicense.#ctor()')
  - [PrivateKey](#Org-Reddragonit-LicenseGenerator-SignableLicense-0 'Org.Reddragonit.LicenseGenerator.SignableLicense.PrivateKey')
  - [PublicKey](#Org-Reddragonit-LicenseGenerator-SignableLicense-1 'Org.Reddragonit.LicenseGenerator.SignableLicense.PublicKey')
  - [AdditionalParts](#Org-Reddragonit-LicenseGenerator-SignableLicense-2 'Org.Reddragonit.LicenseGenerator.SignableLicense.AdditionalParts')
  - [StartDate](#Org-Reddragonit-LicenseGenerator-SignableLicense-3 'Org.Reddragonit.LicenseGenerator.SignableLicense.StartDate')
  - [EndDate](#Org-Reddragonit-LicenseGenerator-SignableLicense-4 'Org.Reddragonit.LicenseGenerator.SignableLicense.EndDate')
  - [Item](#Org-Reddragonit-LicenseGenerator-SignableLicense-5 'Org.Reddragonit.LicenseGenerator.SignableLicense.Item')
  - [LicenseString](#Org-Reddragonit-LicenseGenerator-SignableLicense-6 'Org.Reddragonit.LicenseGenerator.SignableLicense.LicenseString')
  - [LicenseFile](#Org-Reddragonit-LicenseGenerator-SignableLicense-7 'Org.Reddragonit.LicenseGenerator.SignableLicense.LicenseFile')
  - [AddApplication(applicationID)](#Org-Reddragonit-LicenseGenerator-SignableLicense-9 'Org.Reddragonit.LicenseGenerator.SignableLicense.AddApplication(applicationID)')
  - [AddSerialNumber(serialNumber)](#Org-Reddragonit-LicenseGenerator-SignableLicense-10 'Org.Reddragonit.LicenseGenerator.SignableLicense.AddSerialNumber(serialNumber)')
  - [GenerateSerialNumber(applicationID)](#Org-Reddragonit-LicenseGenerator-SignableLicense-11 'Org.Reddragonit.LicenseGenerator.SignableLicense.GenerateSerialNumber(applicationID)')
  - [GenerateKeyPair(publicKey,privateKey)](#Org-Reddragonit-LicenseGenerator-SignableLicense-12 'Org.Reddragonit.LicenseGenerator.SignableLicense.GenerateKeyPair(publicKey,privateKey)')
  - [AddAdditionalPart(part)](#Org-Reddragonit-LicenseGenerator-SignableLicense-13 'Org.Reddragonit.LicenseGenerator.SignableLicense.AddAdditionalPart(part)')
  - [RemoveAdditionalPart(part)](#Org-Reddragonit-LicenseGenerator-SignableLicense-14 'Org.Reddragonit.LicenseGenerator.SignableLicense.RemoveAdditionalPart(part)')
- [SignedLicense](#Org-Reddragonit-LicenseGenerator-SignedLicense- 'Org.Reddragonit.LicenseGenerator.SignedLicense')
  - [#ctor(licenseString,publicKey,isValid,parts)](#Org-Reddragonit-LicenseGenerator-SignedLicense-4 'Org.Reddragonit.LicenseGenerator.SignedLicense.#ctor(licenseString,publicKey,isValid,parts)')
  - [#ctor(licenseFile,isValid,parts)](#Org-Reddragonit-LicenseGenerator-SignedLicense-5 'Org.Reddragonit.LicenseGenerator.SignedLicense.#ctor(licenseFile,isValid,parts)')
  - [StartDate](#Org-Reddragonit-LicenseGenerator-SignedLicense-0 'Org.Reddragonit.LicenseGenerator.SignedLicense.StartDate')
  - [EndDate](#Org-Reddragonit-LicenseGenerator-SignedLicense-1 'Org.Reddragonit.LicenseGenerator.SignedLicense.EndDate')
  - [Item](#Org-Reddragonit-LicenseGenerator-SignedLicense-2 'Org.Reddragonit.LicenseGenerator.SignedLicense.Item')
  - [AdditionalParts](#Org-Reddragonit-LicenseGenerator-SignedLicense-3 'Org.Reddragonit.LicenseGenerator.SignedLicense.AdditionalParts')
  - [HasApplication(applicationID)](#Org-Reddragonit-LicenseGenerator-SignedLicense-6 'Org.Reddragonit.LicenseGenerator.SignedLicense.HasApplication(applicationID)')
  - [HasSerialNumber(serialNumber)](#Org-Reddragonit-LicenseGenerator-SignedLicense-7 'Org.Reddragonit.LicenseGenerator.SignedLicense.HasSerialNumber(serialNumber)')
  - [AddAdditionalPart(part)](#Org-Reddragonit-LicenseGenerator-SignedLicense-8 'Org.Reddragonit.LicenseGenerator.SignedLicense.AddAdditionalPart(part)')
  - [Validate(publicKey)](#Org-Reddragonit-LicenseGenerator-SignedLicense-9 'Org.Reddragonit.LicenseGenerator.SignedLicense.Validate(publicKey)')

<a name="Org-Reddragonit-LicenseGenerator-Interfaces-ILicensePart-"></a>
## ILicensePart `type`

##### Namespace

Org.Reddragonit.LicenseGenerator.Interfaces

##### Summary

This interface is used to implement a custom part that can be 
            embedded and read from the license content.

<a name="Org-Reddragonit-LicenseGenerator-Interfaces-ILicensePart-0"></a>
### IsEmpty `property`

##### Summary

Returns true if the part was loaded but is empty or was not loaded.

<a name="Org-Reddragonit-LicenseGenerator-Interfaces-ILicensePart-1"></a>
### CanLoad(element) `method`

##### Summary

Called to see if the part can be loaded from the given xml element

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| element | [T:System.Xml.XmlElement](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlElement 'T:System.Xml.XmlElement') | The xml element found in the internal document for the license that is not a built in piece |


<a name="Org-Reddragonit-LicenseGenerator-Interfaces-ILicensePart-2"></a>
### Load(element) `method`

##### Summary

Called to load the given license part from the supplied xml element

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| element | [T:System.Xml.XmlElement](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlElement 'T:System.Xml.XmlElement') | The xml element found in the internal document for the license part in question |


<a name="Org-Reddragonit-LicenseGenerator-Interfaces-ILicensePart-3"></a>
### ToElement(document) `method`

##### Summary

Called to convert the given license part into an xml element do be added to the internal document

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| document | [T:System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'T:System.Xml.XmlDocument') | The xml document that contains the license information.  This is supplied for creating new elements and content. |


<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-"></a>
## SignableLicense `type`

##### Namespace

Org.Reddragonit.LicenseGenerator

##### Summary

This class houses a Signable License.  It is used to generate a signed license, 
            with either a provided key pair or it can auto generate one.  It allows for 
            all the component building to occur and generate the license from it.

<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-8"></a>
### #ctor() `constructor`

##### Summary

Create a new signable license instance to build a license

<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-0"></a>
### PrivateKey `property`

##### Summary

A string representing the private key from the RSA key pair

<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-1"></a>
### PublicKey `property`

##### Summary

A string representing the public key from the RSA key pair

<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-2"></a>
### AdditionalParts `property`

##### Summary

Returns an array of all the ILicenseParts that were added to the license

<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-3"></a>
### StartDate `property`

##### Summary

Gets/Sets the optional start date for the datetime when this license will be valid.  Null
            means that it has no start date for validation.

<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-4"></a>
### EndDate `property`

##### Summary

Gets/Sets the optional end date for the datetime when this license will be valid until.  Null
            means that it has no end date and therefore does not expire.

<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-5"></a>
### Item `property`

##### Summary

Called to get/set additional properties within the license.  These can be used 
            for things like a company name, licensee address, etc.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| property | [T:m(System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:m(System.String 'T:m(System.String') | The name of the property to encode in the license |


<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-6"></a>
### LicenseString `property`

##### Summary

Returns the encoded license string for this signable license.  This string 
            will need to be pairs off with the public key portion in order to be verified later.

<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-7"></a>
### LicenseFile `property`

##### Summary

Returns an encoded License File.  The contents of which can be loaded in a SignedLicense
            that will allow for license verification.  This file will include the Public Key portion
            so that license verification can occur without it being supplied seperately.

<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-9"></a>
### AddApplication(applicationID) `method`

##### Summary

Add an application to the license based on its ID (this is used to validate against in the SignedLicense)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| applicationID | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The unique ID of the application being license |


<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-10"></a>
### AddSerialNumber(serialNumber) `method`

##### Summary

Add a serial number to the license.  This can be supplied as a SerialNumber created by the SerialNumber class 
            or a generic string to be encoded into a serial number.  When validating within the Signed License, it has 
            be submitted as the encoded Serial Number.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| serialNumber | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The serial number to add to the license |


<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-11"></a>
### GenerateSerialNumber(applicationID) `method`

##### Summary

Generates a Serial Number from an Application Name/ID

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| applicationID | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name/ID of the application |


<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-12"></a>
### GenerateKeyPair(publicKey,privateKey) `method`

##### Summary

Called to generate a storable public/private key rsa pair.  This can be used 
            if you want to sign multiple licenses with the same key as well as for verification 
            purposes later by having the keys available.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| publicKey | [T:System.String@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String@ 'T:System.String@') | The public key portion |
| privateKey | [T:System.String@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String@ 'T:System.String@') | The private key portion |


<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-13"></a>
### AddAdditionalPart(part) `method`

##### Summary

Called to add an additional part (implemented ILicensePart) to the license

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| part | [T:Org.Reddragonit.LicenseGenerator.Interfaces.ILicensePart](#Org-Reddragonit-LicenseGenerator-Interfaces-ILicensePart- 'T:Org.Reddragonit.LicenseGenerator.Interfaces.ILicensePart') | The ILicensePart implemented class |


<a name="Org-Reddragonit-LicenseGenerator-SignableLicense-14"></a>
### RemoveAdditionalPart(part) `method`

##### Summary

Called to remove an additional part (implement ILicensePart) from the license

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| part | [T:Org.Reddragonit.LicenseGenerator.Interfaces.ILicensePart](#Org-Reddragonit-LicenseGenerator-Interfaces-ILicensePart- 'T:Org.Reddragonit.LicenseGenerator.Interfaces.ILicensePart') | The ILicensePart implement class |


<a name="Org-Reddragonit-LicenseGenerator-SignedLicense-"></a>
## SignedLicense `type`

##### Namespace

Org.Reddragonit.LicenseGenerator

##### Summary

This class houses a Signed License (a license generated by the Signable License Class).  It can load it from 
            the string encoded license as well as the public key, or a license file.  Once loaded,
            it can be used to validate aspects of the license (assuming it was valid to being with)

<a name="Org-Reddragonit-LicenseGenerator-SignedLicense-4"></a>
### #ctor(licenseString,publicKey,isValid,parts) `constructor`

##### Summary

Create a signed license instance supplying the license string and the public key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| licenseString | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The encoded license String generated by the SignableLicense |
| publicKey | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The public key used to sign the license |
| isValid | [T:System.Boolean@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean@ 'T:System.Boolean@') | set to tru if the license is valid after loading |
| parts | [T:Org.Reddragonit.LicenseGenerator.Interfaces.ILicensePart[]](#Org-Reddragonit-LicenseGenerator-Interfaces-ILicensePart- 'T:Org.Reddragonit.LicenseGenerator.Interfaces.ILicensePart[]') | (Optional) Additional License parts that have been written and encoded into the license |


<a name="Org-Reddragonit-LicenseGenerator-SignedLicense-5"></a>
### #ctor(licenseFile,isValid,parts) `constructor`

##### Summary

Create a signed license instance supplying the content of a license file generated by a Signable License

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| licenseFile | [T:System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'T:System.Byte[]') | The content of the license file |
| isValid | [T:System.Boolean@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean@ 'T:System.Boolean@') | set to tru if the license is valid after loading |
| parts | [T:Org.Reddragonit.LicenseGenerator.Interfaces.ILicensePart[]](#Org-Reddragonit-LicenseGenerator-Interfaces-ILicensePart- 'T:Org.Reddragonit.LicenseGenerator.Interfaces.ILicensePart[]') | (Optional) Additional License parts that have been written and encoded into the license |


<a name="Org-Reddragonit-LicenseGenerator-SignedLicense-0"></a>
### StartDate `property`

##### Summary

Houses the Starting Date (if it was set during creation) that the license is valid from.

<a name="Org-Reddragonit-LicenseGenerator-SignedLicense-1"></a>
### EndDate `property`

##### Summary

Houses the Ending Date (if it was set during creation) that the license is valid until.

<a name="Org-Reddragonit-LicenseGenerator-SignedLicense-2"></a>
### Item `property`

##### Summary

Called to obtain property values that were set as additional properties within this license during its creation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| property | [T:m(System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:m(System.String 'T:m(System.String') | The name of the property in question |


<a name="Org-Reddragonit-LicenseGenerator-SignedLicense-3"></a>
### AdditionalParts `property`

##### Summary

Called to return all ILicenseParts that exist within the license

<a name="Org-Reddragonit-LicenseGenerator-SignedLicense-6"></a>
### HasApplication(applicationID) `method`

##### Summary

Called to see if a given application is within the license

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| applicationID | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The unique ID for the application that would have been added by the signable license |


<a name="Org-Reddragonit-LicenseGenerator-SignedLicense-7"></a>
### HasSerialNumber(serialNumber) `method`

##### Summary

Called to see if a license has a given serial number linked in it

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| serialNumber | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The serial number string (must be created from the SerialNumber class) |


<a name="Org-Reddragonit-LicenseGenerator-SignedLicense-8"></a>
### AddAdditionalPart(part) `method`

##### Summary

Called to add additional part classes to the license that is already loaded, this is done if they were not supplied in the constructor.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| part | [T:Org.Reddragonit.LicenseGenerator.Interfaces.ILicensePart](#Org-Reddragonit-LicenseGenerator-Interfaces-ILicensePart- 'T:Org.Reddragonit.LicenseGenerator.Interfaces.ILicensePart') | The implmentation of a ILicensePart |


<a name="Org-Reddragonit-LicenseGenerator-SignedLicense-9"></a>
### Validate(publicKey) `method`

##### Summary

Called to validate the license against the supplied public key, this is used for additional verification when desired

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| publicKey | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The public key that was used to sign the license |


