# Generating this fixture

This app was generated using `dotnet` CLI v10:
```
dotnet new mvc -o fdd_dotnet_10

dotnet publish fdd_dotnet_10 --configuration Release --runtime linux-x64 --self-contained false --output ./fdd_10.0

rm -rf fdd_dotnet_10
```
