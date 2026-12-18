This app was generated using `dotnet` CLI v10:
```
dotnet new webapp -o fde_dotnet_10

sed -i 's|<h1 class="display-4">Welcome</h1>|<h1 class="display-4">Welcome to .NET 10</h1>|' fde_dotnet_10/Pages/Index.cshtml

dotnet publish fde_dotnet_10 --configuration Release --runtime linux-x64 --self-contained false --output ./fde_10.0

rm -rf fde_dotnet_10
```
