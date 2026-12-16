# syntax=docker/dockerfile:1

# ---------- dev stage (used by compose.dev.yaml for hot reload) ----------
FROM mcr.microsoft.com/dotnet/sdk:11.0 AS dev
WORKDIR /src
ENV DOTNET_USE_POLLING_FILE_WATCHER=true \
    ASPNETCORE_URLS=http://+:8080
ENTRYPOINT ["dotnet", "watch", "run", "--no-launch-profile", "--non-interactive"]

# ---------- build stage ----------
FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:11.0 AS build
ARG TARGETARCH
WORKDIR /src

# Restore first so this layer is cached until the .csproj changes
COPY Src/API/TestApi.csproj .
RUN dotnet restore -a $TARGETARCH

COPY Src/API/ .
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish -a $TARGETARCH -c $BUILD_CONFIGURATION -o /app --no-restore

# ---------- runtime stage ----------
FROM mcr.microsoft.com/dotnet/aspnet:11.0 AS final
WORKDIR /app
COPY --from=build /app .
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "TestApi.dll"]
