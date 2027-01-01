# The site's image (J1, D-127): the frontend built with Node, the backend published with the .NET SDK, both served by
# one ASP.NET Core process on the runtime image. Debian (glibc) on purpose: NetVips ships its native libvips for
# linux-x64 on glibc (D-108). Build from the repository root: docker build -f deploy/Dockerfile .

# ---- Frontend ----
# Base images pinned by digest (Dependabot keeps them fresh): a rebuild gives the same image
FROM node:24-bookworm-slim@sha256:57701ab7c5e907b8a28c043c4ae5dad66156fc2016bc05602f07d688cf2c0202 AS web
WORKDIR /src/web
COPY web/package.json web/package-lock.json ./
RUN npm ci --no-audit --no-fund
COPY web/ ./
RUN npm run build

# ---- Backend ----
FROM mcr.microsoft.com/dotnet/sdk:10.0@sha256:20ea3ff66cb468380b277c332b64cf816a385e44179a11f43fbd9385de4b0f60 AS build
WORKDIR /src
COPY global.json nuget.config Directory.Build.props Directory.Packages.props .editorconfig ./
# The engine carries the default rules inside it (docs/RULESET.md)
COPY docs/ruleset.default.json docs/
COPY src/GameEvent.Engine/GameEvent.Engine.csproj src/GameEvent.Engine/
COPY src/GameEvent.Infrastructure/GameEvent.Infrastructure.csproj src/GameEvent.Infrastructure/
COPY src/GameEvent.Web/GameEvent.Web.csproj src/GameEvent.Web/
RUN dotnet restore src/GameEvent.Web/GameEvent.Web.csproj
COPY src/GameEvent.Engine/ src/GameEvent.Engine/
COPY src/GameEvent.Infrastructure/ src/GameEvent.Infrastructure/
COPY src/GameEvent.Web/ src/GameEvent.Web/
RUN dotnet publish src/GameEvent.Web/GameEvent.Web.csproj -c Release --no-restore -o /app

# ---- Runtime ----
FROM mcr.microsoft.com/dotnet/aspnet:10.0@sha256:482bca7e7729e4a3231f67968b91a9ae167943e8d9f1c9b3e8f4ec0216c3afeb AS runtime
# The release tag (J4, D-201): the site reports it, a page that saw another one offers «Что нового». Without
# --build-arg VERSION=<tag> it stays empty and the site reports its assembly's version (D-771)
ARG VERSION=
WORKDIR /app
COPY --from=build /app ./
COPY --from=web /src/web/dist ./frontend

# Production unless the compose file says Staging: test endpoints and local cookies never switch on by accident (D-120)
ENV ASPNETCORE_ENVIRONMENT=Production
ENV ASPNETCORE_URLS=http://+:8080
ENV Frontend__DistPath=/app/frontend
ENV ConnectionStrings__Main="Data Source=/data/game-event.db"
ENV Files__Path=/data/files
# Multipart spool files belong on the private data volume so they can be reclaimed as file cache (D-945).
ENV ASPNETCORE_TEMP=/data
ENV Logging__File__Path=/data/logs/game-event-.log
ENV DataProtection__KeysPath=/data/keys
ENV Site__LockFile=/data/site.lock
ENV Backup__Path=/backups
ENV Site__Version=${VERSION}
# A 1-core, 1 GB server (CLAUDE.md «Эксплуатация», D-209): the workstation GC (one heap, no GC thread per core) and
# the GC's conserve-memory mode keep the live process within its 400 MB budget; `npm run test:memory` measures it
ENV DOTNET_gcServer=0
ENV DOTNET_GCConserveMemory=7

# deploy/backup.sh runs only an image that knows the backup commands: an older one would start a second site (D-214)
LABEL ivent.backup="1"

# Everything the site keeps lives in /data: the database, its maintenance flag, uploaded files, logs and the keys that
# sign sessions (a new container keeps everyone signed in). Backups go to a volume of their own (J3, D-210): a restore
# replaces /data, never the archives it restores from
RUN mkdir -p /data /backups && chown app:app /data /backups
USER app
# /backups is not declared a volume: every one-off container (migrate) would get an anonymous one; compose mounts it
VOLUME /data
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 CMD ["dotnet", "GameEvent.Web.dll", "healthcheck"]
ENTRYPOINT ["dotnet", "GameEvent.Web.dll"]
