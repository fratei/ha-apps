# Ollama's official image, pinned by version and by the digest of its
# multi-arch index. Docker builds from the digest and ignores the tag, so every
# host gets exactly the image CI tested, even if the tag is pushed again. The
# weekly update workflow moves both pins after a test build at the new digest.
ARG OLLAMA_VERSION=0.40.26
ARG OLLAMA_DIGEST=sha256:668c3d617fb5909328accbb74eb435e2fde5573a6b8227636c6d90fa0abf52b5
FROM ollama/ollama:${OLLAMA_VERSION}@${OLLAMA_DIGEST} AS official

# Remove the graphics-card parts, which are most of that image. The app runs on
# the processor only and never uses them: CUDA and JetPack (cuda_*), MLX
# (mlx_*, include) and Vulkan, with Ubuntu's Vulkan drivers and LLVM, which only
# those drivers need. CI checks that everything else is still there, unchanged.
RUN rm -rf \
    /usr/lib/ollama/cuda_* \
    /usr/lib/ollama/mlx_* \
    /usr/lib/ollama/include \
    /usr/lib/ollama/vulkan \
    /usr/lib/*-linux-gnu/libvulkan* \
    /usr/lib/*-linux-gnu/libVkLayer_* \
    /usr/lib/*-linux-gnu/libLLVM* \
    /usr/share/vulkan \
    /etc/vulkan

# Start from an empty image and copy what is left. Home Assistant puts every
# layer of the app's image in each backup, and a file that is only deleted in a
# later layer is still in the one below it.
FROM scratch
COPY --from=official / /

# An empty image has no settings, so these repeat the ones in Ollama's image.
# Its settings for NVIDIA cards are left out.
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
EXPOSE 11434

ARG BUILD_VERSION
ARG BUILD_ARCH

LABEL \
    io.hass.version="${BUILD_VERSION}" \
    io.hass.type="app" \
    io.hass.arch="${BUILD_ARCH}" \
    org.opencontainers.image.title="Ollama" \
    org.opencontainers.image.description="Local AI models for Home Assistant, with Ollama's cloud turned off" \
    org.opencontainers.image.version="${BUILD_VERSION}" \
    org.opencontainers.image.source="https://github.com/fratei/ha-apps"

ENV \
    OLLAMA_HOST=0.0.0.0:11434 \
    OLLAMA_MODELS=/data/models \
    OLLAMA_NO_CLOUD=1 \
    OLLAMA_KEEP_ALIVE=5m \
    OLLAMA_MAX_LOADED_MODELS=1 \
    OLLAMA_NUM_PARALLEL=1

# Each check adds two request lines to the log, so it runs every 5 minutes once
# the server is up. Supervisor shows the app as started after the first success.
HEALTHCHECK --interval=5m --timeout=30s --start-period=2m --start-interval=10s --retries=3 \
    CMD ["/usr/bin/ollama", "list"]

# Low CPU priority, so Home Assistant gets the CPU first when both are busy.
ENTRYPOINT ["/usr/bin/nice", "-n", "10", "/usr/bin/ollama"]
CMD ["serve"]
