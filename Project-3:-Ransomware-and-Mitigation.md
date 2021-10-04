# [RANSOMWARE SCRIPT DEMO LINK](https://drive.google.com/file/d/1SdYJl0hS4JP8DNTZ-das6DfYoQwjZMxp/view?usp=sharing)

# [RANSOMWARE MITIGATION DEMO LINK](https://drive.google.com/file/d/1GEoIdrKR0n2Z873HGoW82WGZyZEhRVZa/view)

## Ransomware Scripts Creation:

The creation of the ransomware script involved using the script to download two tools from online, GNUPG and Posh-SSH. GNUPG was used for the encryption of the files within the script and Posh-SSH was used to send the Symmetric key and encrypted file list back over. Within the script, the original files are deleted and replaced with the encrypted ones. The victim then has to pay the attacker for them to scp the symmetric key and the encrypted file list back over. The script throws many errors but otherwise does run. The script was not able to be configured to use the public key to encrypt the symmetric key in the script, so the symmetric key is immediately scp'd back to the attacker and is deleted on the victim PC. The decryption script requires the symmetric key and the encrypted file list in order to function. When it has those, it deletes the encrypted files and replaces them with the unencrypted versions.