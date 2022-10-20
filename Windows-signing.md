# Create a self-signed pfx certificate

```cmd
yarn electron-builder create-self-signed-cert -p Tanatloc
```

# Convert pfx certificate to base64

```powershell
[Convert]::TOBase64String([IO.File]::ReadAllBytes("Tanatloc.pfx"))
```