FROM eclipse-temurin:21-jre

WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends curl ffmpeg nodejs python3 python3-pip && rm -rf /var/lib/apt/lists/*

# YouTube changes its player often and only the newest yt-dlp keeps up, so this layer must never
# come from the build cache. deploy/release.sh passes a fresh YTDLP_REFRESH on every build, which
# invalidates the layer and installs the newest yt-dlp. "yt-dlp[default]" pulls exactly the
# yt-dlp-ejs challenge solver version that this yt-dlp release was tested with.
# Set YTDLP_CHANNEL=nightly to take the nightly build when a YouTube fix is not yet in a release.
# yt-dlp only enables Deno by default; /etc/yt-dlp.conf makes it use the installed Node
# for YouTube's n/sig challenges (yt-dlp-ejs provides the solver scripts).
ARG YTDLP_CHANNEL=stable
ARG YTDLP_REFRESH=unset
RUN echo "yt-dlp refresh: ${YTDLP_REFRESH} (${YTDLP_CHANNEL})" \
    && if [ "${YTDLP_CHANNEL}" = "nightly" ]; then PRE=--pre; else PRE=; fi \
    && python3 -m pip install --break-system-packages --no-cache-dir --upgrade ${PRE} 'yt-dlp[default]' 'bgutil-ytdlp-pot-provider==2.0.0' \
    && printf -- '--js-runtimes node\n' > /etc/yt-dlp.conf \
    && echo "Installed yt-dlp $(python3 -m yt_dlp --version)"

ARG JAR_FILE=target/fintube-server-*.jar
COPY ${JAR_FILE} app.jar

ENV SPRING_PROFILES_ACTIVE=prod
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 CMD curl --fail --silent http://localhost:8080/actuator/health || exit 1
# Do not keep per-thread NIO temporary direct buffers larger than 256 KiB. Without this cap every
# thread that once read or wrote a large heap array through a FileChannel pins a direct buffer of
# that size, until MaxDirectMemorySize runs out and H2 compaction fails with
# "OutOfMemoryError: Direct buffer memory". JAVA_OPTS comes last so it can still override this.
ENTRYPOINT ["sh", "-c", "java -Djdk.nio.maxCachedBufferSize=262144 $JAVA_OPTS -jar /app/app.jar"]
