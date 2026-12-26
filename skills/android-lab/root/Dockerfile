# Everything below the app layer: boot images, firmware, kernels, native root tools, reverse engineering.
# The stages build in parallel. Add new tools right above "USER ubuntu": the layers before stay cached.
FROM ubuntu:26.04 AS base
RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl unzip xz-utils python3-venv openjdk-25-jdk-headless \
 && rm -rf /var/lib/apt/lists/*

FROM base AS ndk
RUN curl -fsSL -o /tmp/ndk.zip https://dl.google.com/android/repository/android-ndk-r30-linux.zip \
 && unzip -q /tmp/ndk.zip -d /opt && mv /opt/android-ndk-* /opt/ndk

FROM base AS ghidra
RUN curl -fsSL -o /tmp/ghidra.zip https://github.com/NationalSecurityAgency/ghidra/releases/download/Ghidra_12.2_build/ghidra_12.2_PUBLIC_20261016.zip \
 && unzip -q /tmp/ghidra.zip -d /opt && mv /opt/ghidra_* /opt/ghidra

# The frida on the phone has to have the same version as the frida here.
FROM base AS frida
ARG FRIDA=17.32.3
RUN python3 -m venv /opt/frida \
 && /opt/frida/bin/pip install -q --no-cache-dir frida==${FRIDA} frida-tools objection \
 && for abi in arm64 x86_64; do \
      curl -fsSL https://github.com/frida/frida/releases/download/${FRIDA}/frida-server-${FRIDA}-android-$abi.xz \
      | xz -d > /opt/frida/frida-server-$abi || exit 1; \
    done \
 && chmod +x /opt/frida/frida-server-*

FROM base AS tools
ARG APKTOOL=3.0.3
ARG JADX=1.5.7
ARG MAGISK=31.1
ARG PAYLOAD_DUMPER=2.1.0
ARG SAMLOADER=3.0.0
WORKDIR /opt/tools
RUN curl -fsSL -o /tmp/platform-tools.zip https://dl.google.com/android/repository/platform-tools-latest-linux.zip \
 && unzip -q /tmp/platform-tools.zip
RUN curl -fsSL -o apktool.jar https://github.com/iBotPeaches/Apktool/releases/download/v${APKTOOL}/apktool_${APKTOOL}.jar \
 && curl -fsSL -o /tmp/jadx.zip https://github.com/skylot/jadx/releases/download/v${JADX}/jadx-${JADX}.zip \
 && unzip -q /tmp/jadx.zip -d jadx
RUN mkdir bin \
 && printf '#!/bin/sh\nexec java -jar /opt/tools/apktool.jar "$@"\n' > bin/apktool \
 && curl -fsSL -o magisk.apk https://github.com/topjohnwu/Magisk/releases/download/v${MAGISK}/Magisk-v${MAGISK}.apk \
 && unzip -p magisk.apk lib/x86_64/libmagiskboot.so > bin/magiskboot \
 && curl -fsSL https://github.com/ssut/payload-dumper-go/releases/download/${PAYLOAD_DUMPER}/payload-dumper-go_${PAYLOAD_DUMPER}_linux_amd64.tar.gz \
    | tar -xz -C bin payload-dumper-go \
 && curl -fsSL -o /tmp/samloader.zip https://github.com/topjohnwu/samloader-rs/releases/download/${SAMLOADER}/samloader-v${SAMLOADER}-linux-x86_64.zip \
 && unzip -q /tmp/samloader.zip -d bin \
 && curl -fsSL -o /tmp/avbtool "https://android.googlesource.com/platform/external/avb/+/refs/heads/main/avbtool.py?format=TEXT" \
 && base64 -d /tmp/avbtool > bin/avbtool \
 && chmod +x bin/*

FROM base
ARG RADARE2=6.2.6
RUN curl -fsSL -o /tmp/r2.deb https://github.com/radareorg/radare2/releases/download/${RADARE2}/radare2_${RADARE2}_amd64.deb \
 && apt-get update \
 && apt-get install -y --no-install-recommends /tmp/r2.deb \
    sudo git gh jq ripgrep fd-find sqlite3 file zip xxd usbutils openssh-client patchelf \
    heimdall-flash mkbootimg android-sdk-libsparse-utils erofs-utils e2fsprogs f2fs-tools \
    device-tree-compiler binwalk cpio lz4 zstd \
    build-essential bc bison flex libssl-dev libelf-dev kmod clang lld llvm golang-go rustup cmake ninja-build \
    gcc-aarch64-linux-gnu g++-aarch64-linux-gnu qemu-user gdb-multiarch strace \
    nmap tcpdump tshark mitmproxy socat \
 && rm -rf /var/lib/apt/lists/* /tmp/r2.deb
# The user in the lab gets your uid, so files in your projects stay yours.
ARG UID=1000
ARG GID=1000
RUN groupmod -o -g $GID ubuntu && usermod -o -u $UID -g $GID ubuntu \
 && install -d -o ubuntu -g ubuntu /home/ubuntu/.android \
 && chown -R ubuntu:ubuntu /home/ubuntu \
 && echo 'ubuntu ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/lab
ENV ANDROID_NDK_HOME=/opt/ndk \
    LANG=C.UTF-8
ENV PATH=/opt/tools/bin:/opt/tools/platform-tools:/opt/tools/jadx/bin:/opt/ghidra/support:$PATH:/opt/frida/bin:/opt/ndk:/opt/ndk/toolchains/llvm/prebuilt/linux-x86_64/bin:/home/ubuntu/go/bin:/home/ubuntu/.cargo/bin
COPY --from=ndk /opt/ndk /opt/ndk
COPY --from=ghidra /opt/ghidra /opt/ghidra
COPY --from=frida /opt/frida /opt/frida
COPY --from=tools /opt/tools /opt/tools
USER ubuntu
CMD ["sleep", "infinity"]
