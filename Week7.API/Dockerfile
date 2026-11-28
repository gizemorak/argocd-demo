FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS base
USER $APP_UID
WORKDIR /app
EXPOSE 8080


FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src
COPY ["Week7.API.csproj", "Week7.API/"]
RUN dotnet restore "Week7.API/Week7.API.csproj"
COPY . ./Week7.API
WORKDIR "/src/Week7.API"
RUN dotnet build "./Week7.API.csproj" -c $BUILD_CONFIGURATION -o /app/build

FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "./Week7.API.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false

FROM base AS final
# Image'ı GitHub reposuna bağlar. GHCR paketi repo sayfasında görünür.
LABEL org.opencontainers.image.source="https://github.com/gizemorak/argocd-demo"
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Week7.API.dll"]
