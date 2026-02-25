FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build

WORKDIR /src

COPY csharp-app.sln .
COPY csharp-app.csproj .
COPY WeatherService.UnitTests/WeatherService.UnitTests.csproj WeatherService.UnitTests/
RUN dotnet restore csharp-app.sln

COPY . .
RUN dotnet publish csharp-app.csproj -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime

WORKDIR /app
COPY --from=build /app/publish .

EXPOSE 8080

ENTRYPOINT ["dotnet", "csharp-app.dll"]
