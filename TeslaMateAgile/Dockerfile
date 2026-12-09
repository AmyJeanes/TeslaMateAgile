# CI's build job publishes the app for each architecture into the build context's amd64/, arm64/ and arm/, which
# Buildx picks with TARGETARCH. Visual Studio's container debugging builds only the base stage
ARG legacy_image_warning=""

FROM mcr.microsoft.com/dotnet/runtime:11.0@sha256:2aab48e9619381d996363a9cdfc23d7f3b3c33a4d86f79e8c5c5b9be716ed7ab AS base
ARG legacy_image_warning
ENV TESLAMATE_LEGACY_IMAGE_WARNING=${legacy_image_warning}
USER app
WORKDIR /app

FROM base AS final
ARG TARGETARCH
LABEL org.opencontainers.image.source="https://github.com/AmyJeanes/TeslaMateAgile" \
      org.opencontainers.image.licenses="MIT"
COPY ${TARGETARCH}/ .
ENTRYPOINT ["dotnet", "TeslaMateAgile.dll"]
