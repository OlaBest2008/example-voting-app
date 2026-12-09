FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:8.0.404-bookworm-slim AS build
ARG TARGETARCH
WORKDIR /source

COPY *.csproj .
RUN dotnet restore -a $TARGETARCH

COPY . .
RUN dotnet publish -c release -o /app -a $TARGETARCH --self-contained false --no-restore

FROM mcr.microsoft.com/dotnet/runtime:8.0.11-bookworm-slim
WORKDIR /app

COPY --from=build --chown=1654:1654 /app .

USER 1654:1654

ENTRYPOINT ["dotnet", "Worker.dll"]
