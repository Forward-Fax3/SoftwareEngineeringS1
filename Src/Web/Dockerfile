# syntax=docker/dockerfile:1
# Build context is the repo root (see docker-compose.yml)

# ---------- build stage ----------
FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:11.0 AS build
WORKDIR /src

COPY Src/Web/Web.csproj .
RUN dotnet restore

COPY Src/Web/ .
RUN dotnet publish -c Release -o /app --no-restore

# ---------- runtime stage ----------
FROM nginx:alpine AS final
COPY Src/Web/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/wwwroot /usr/share/nginx/html
EXPOSE 80
