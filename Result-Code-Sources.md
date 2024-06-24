I couldn't find a definitive list of all possible result codes returned by the Windows API WinVerifyTrust function, because it seems to further forward requests to different so-called "trust providers" depending on the file type.

These are some pages containing result codes that I have actually gotten, and have therefore added to the tool:
* [WinVerifyTrust function (wintrust.h)](https://learn.microsoft.com/en-us/windows/win32/api/wintrust/nf-wintrust-winverifytrust)
* [Certificate and Trust Return Values](https://learn.microsoft.com/en-us/windows/win32/seccrypto/certificate-and-trust-return-values)
* [CERT_CHAIN_POLICY_STATUS structure (wincrypt.h)](https://learn.microsoft.com/en-us/windows/win32/api/wincrypt/ns-wincrypt-cert_chain_policy_status)
* [MsiGetFileSignatureInformationA function (msi.h)](https://learn.microsoft.com/en-us/windows/win32/api/msi/nf-msi-msigetfilesignatureinformationa)

If you get an error (Exit code -1), it's possible there is a result code I missed. Feel free to leave an [issue](https://github.com/ThioJoe/FastSigCheck/issues) with the result's error code so I can add it.