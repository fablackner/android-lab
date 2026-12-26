# Everything to build, run and test Android apps. The stages build in parallel.
# Add new tools right above "USER ubuntu": the layers before stay cached and the rebuild takes seconds.
FROM ubuntu:26.04 AS base
RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl unzip xz-utils openjdk-21-jdk-headless \
 && rm -rf /var/lib/apt/lists/*

FROM base AS sdkmanager
ARG CMDLINE_TOOLS=17093898
ENV PATH=/opt/android-sdk/cmdline-tools/latest/bin:$PATH
RUN curl -fsSL -o /tmp/clt.zip https://dl.google.com/android/repository/commandlinetools-linux-${CMDLINE_TOOLS}_latest.zip \
 && mkdir -p /opt/android-sdk/cmdline-tools \
 && unzip -q /tmp/clt.zip -d /tmp \
 && mv /tmp/cmdline-tools /opt/android-sdk/cmdline-tools/latest \
 && rm /tmp/clt.zip \
 && yes | sdkmanager --licenses >/dev/null

FROM sdkmanager AS sdk
RUN sdkmanager "platform-tools" "build-tools;36.0.0" \
    "platforms;android-35" "platforms;android-36" "platforms;android-37.2" "sources;android-36"

FROM sdkmanager AS emulator
RUN sdkmanager "emulator" "system-images;android-36;google_apis;x86_64"

FROM base AS tools
ARG GRADLE=9.9.4
ARG SCRCPY=5.2
RUN curl -fsSL -o /tmp/gradle.zip https://services.gradle.org/distributions/gradle-${GRADLE}-bin.zip \
 && unzip -q /tmp/gradle.zip -d /opt && mv /opt/gradle-${GRADLE} /opt/gradle \
 && mkdir /opt/scrcpy \
 && curl -fsSL https://github.com/Genymobile/scrcpy/releases/download/v${SCRCPY}/scrcpy-linux-x86_64-v${SCRCPY}.tar.gz \
    | tar -xz --strip-components=1 -C /opt/scrcpy

FROM base
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
    sudo git gh jq ripgrep fd-find sqlite3 file zip xxd usbutils openssh-client make \
    python3-venv python3-pil ffmpeg imagemagick librsvg2-bin fonts-hack fonts-jetbrains-mono \
    libpulse0 libnss3 libxcb-cursor0 libx11-6 libxkbfile1 libgl1 \
 && rm -rf /var/lib/apt/lists/*
# The user in the lab gets your uid, so files in your projects stay yours.
ARG UID=1000
ARG GID=1000
RUN groupmod -o -g $GID ubuntu && usermod -o -u $UID -g $GID ubuntu \
 && install -d -o ubuntu -g ubuntu /home/ubuntu/.android /opt/android-sdk \
 && chown -R ubuntu:ubuntu /home/ubuntu \
 && echo 'ubuntu ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/lab
ENV ANDROID_HOME=/opt/android-sdk \
    ANDROID_AVD_HOME=/home/ubuntu/avd \
    LANG=C.UTF-8
ENV PATH=$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools:$ANDROID_HOME/build-tools/36.0.0:$ANDROID_HOME/emulator:/opt/gradle/bin:/opt/scrcpy:$PATH
COPY --from=emulator --chown=ubuntu:ubuntu /opt/android-sdk /opt/android-sdk
COPY --from=sdk --chown=ubuntu:ubuntu /opt/android-sdk /opt/android-sdk
COPY --from=tools /opt/gradle /opt/gradle
COPY --from=tools /opt/scrcpy /opt/scrcpy
COPY --chmod=755 emu /usr/local/bin/emu
USER ubuntu
CMD ["sleep", "infinity"]
