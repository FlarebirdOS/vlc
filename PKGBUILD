pkgname=(
    vlc
    libvlc
    vlc-cli
    vlc-gui-ncurses
    vlc-plugin-a52dec
    vlc-plugin-aalib
    vlc-plugin-alsa
    vlc-plugin-aom
    vlc-plugin-archive
    vlc-plugin-aribb24
    vlc-plugin-aribb25
    vlc-plugin-ass
    vlc-plugin-avahi
    vlc-plugin-bluray
    vlc-plugin-caca
    vlc-plugin-cddb
    vlc-plugin-chromecast
    vlc-plugin-dav1d
    vlc-plugin-dbus
    vlc-plugin-dbus-screensaver
    vlc-plugin-dca
    vlc-plugin-dvb
    vlc-plugin-dvd
    vlc-plugin-faad2
    vlc-plugin-ffmpeg
    vlc-plugin-firewire
    vlc-plugin-flac
    vlc-plugin-fluidsynth
    vlc-plugin-freetype
    vlc-plugin-gme
    vlc-plugin-gnutls
    vlc-plugin-gstreamer
    vlc-plugin-inflate
    vlc-plugin-jack
    vlc-plugin-journal
    vlc-plugin-jpeg
    vlc-plugin-kate
    vlc-plugin-kwallet
    vlc-plugin-libsecret
    vlc-plugin-lirc
    vlc-plugin-live555
    vlc-plugin-lua
    vlc-plugin-mad
    vlc-plugin-matroska
    vlc-plugin-mdns
    vlc-plugin-modplug
    vlc-plugin-mpeg2
    vlc-plugin-mpg123
    vlc-plugin-mtp
    vlc-plugin-musepack
    vlc-plugin-nfs
    vlc-plugin-notify
    vlc-plugin-ogg
    vlc-plugin-opus
    vlc-plugin-png
    vlc-plugin-pulse
    # vlc-plugin-quicksync
    vlc-plugin-samplerate
    vlc-plugin-sdl
    vlc-plugin-sftp
    vlc-plugin-shout
    # vlc-plugin-smb
    vlc-plugin-soxr
    vlc-plugin-speex
    vlc-plugin-srt
    vlc-plugin-svg
    vlc-plugin-tag
    vlc-plugin-theora
    vlc-plugin-twolame
    vlc-plugin-udev
    vlc-plugin-upnp
    vlc-plugin-vorbis
    vlc-plugin-vpx
    vlc-plugin-x264
    vlc-plugin-x265
    vlc-plugin-xml
    vlc-plugin-zvbi
    vlc-plugins-all
    vlc-plugins-base
    vlc-plugins-extra
    vlc-plugins-video-output
    vlc-plugins-visualization
)
pkgbase=vlc
pkgver=3.0.21
pkgrel=1
pkgdesc="Free and open source cross-platform multimedia player and framework"
arch=('x86_64')
url="https://www.videolan.org/vlc/"
license=(
    'GPL-2.0-or-later'
    'LGPL-2.1-or-later'
)
makedepends=(
    'a52dec'
    'aalib'
    'abseil-cpp'
    'alsa-lib'
    'aribb24'
    'aribb25'
    'avahi'
    'bash'
    'cairo'
    'dav1d'
    'dbus'
    'faad2'
    'ffmpeg'
    'flac'
    'fluidsynth'
    'fontconfig'
    'freetype2'
    'fribidi'
    'gcc-libs'
    'gdk-pixbuf'
    'glib2'
    'glibc'
    'gnutls'
    'gst-plugins-base-libs'
    'gtk3'
    'harfbuzz'
    'hicolor-icon-theme'
    'libaom'
    'libarchive'
    'libass'
    'libavc1394'
    'libbluray'
    'libcaca'
    'libcddb'
    'libdc1394'
    'libdca'
    'libdvbpsi'
    'libdvdcss'
    'libdvdnav'
    'libdvdread'
    'libglvnd'
    'libgme'
    'libgoom2'
    'libjpeg-turbo'
    'libkate'
    'libmad'
    'libmatroska'
    'libmicrodns'
    'libmodplug'
    'libmpcdec'
    'libmpeg2'
    'libmtp'
    'libnfs'
    'libnotify'
    'libogg'
    'libpng'
    'libproxy'
    'libpulse'
    'librsvg'
    'libsamplerate'
    'libsecret'
    'libshout'
    'libsoxr'
    'libssh2'
    'libtheora'
    'libtiger'
    'libupnp'
    'libva'
    'libvorbis'
    'libvpx'
    'libx11'
    'libxcb'
    'libxinerama'
    'libxml2'
    'libxpm'
    'lirc'
    'live-media'
    'lua'
    'mesa'
    'mpg123'
    'opus'
    'pcsclite'
    'pipewire-jack'
    'projectm'
    'protobuf'
    'sdl12-compat'
    'sdl_image'
    'speex'
    'speexdsp'
    'srt'
    'systemd-libs'
    'taglib'
    'twolame'
    'wayland'
    'wayland-protocols'
    'x264'
    'x265'
    'xcb-util-keysyms'
    'xosd'
    'zlib'
    'zvbi'
)
options=('!emptydirs')
source=(https://download.videolan.org/vlc/${pkgver}/${pkgbase}-${pkgver}.tar.xz
    https://code.videolan.org/videolan/vlc/-/merge_requests/5590.patch
    https://code.videolan.org/videolan/vlc/-/merge_requests/5574.patch
    https://code.videolan.org/videolan/vlc/-/merge_requests/6168.patch
    https://code.videolan.org/videolan/vlc/-/merge_requests/6273.patch
    https://code.videolan.org/videolan/vlc/-/merge_requests/6606.patch
    https://code.videolan.org/videolan/vlc/-/merge_requests/6527.patch
    https://www.linuxfromscratch.org/patches/downloads/vlc/vlc-3.0.21-taglib-1.patch
    https://www.linuxfromscratch.org/patches/downloads/vlc/vlc-3.0.21-ffmpeg8-1.patch
    vlc-3.0.21-live555.patch
    update-vlc-plugin-cache.hook)
sha256sums=(24dbbe1d7dfaeea0994d5def0bbde200177347136dbfe573f5b6a4cee25afbb0
    aa45ce6daad33d7e560fd9914ea21c7acef34fe8bde69c05fd13eb165ed56a6c
    2e0918672a350462c976c55b0a8a5b975c13f7c6d0e133b72708d725486376eb
    6e909068dc51a4d77d30588464244de83ad28bda8dc159626e18cba2d3688d3a
    3a5f6b7ae7cc354b9195f0bb2c63fdff817db5adf4baa690d41ef7ad4e3123a1
    f41d38b1d6d25a570dc8f7b4df48a6d250453a4476f6aebdaf92a0da48f0b87c
    ec8ff00f5b1ddfd46912f5de35c3d5f70aa833f406c89de4d45a542f917009fa
    60f02b1b7176c78c53727902edc03d6dc8f861a05d8108222d715822241a7c57
    d0c47044178c6c2920cd08844addb0d1d99605d9e6da35a05ed4c4d3a815a2a2
    5622b2587140d0aedb0b163254ab7932eec4402d3c82b333db010c5c15dac459
    f14742ffafdd815c9e7b7733105fb500dfb4c6068467ba3e63bdd309c6967924)

prepare() {
    cd ${pkgbase}-${pkgver}

    sed -e 's:truetype/ttf-dejavu:TTF:g' -i modules/visualization/projectm.cpp
    sed 's|hostname -f|echo flarebird|g' -i configure

    patch -Np1 -i ${srcdir}/5590.patch
    patch -Np1 -i ${srcdir}/5574.patch
    patch -Np1 -i ${srcdir}/6168.patch
    patch -Np1 -i ${srcdir}/6273.patch
    patch -Np1 -i ${srcdir}/6606.patch
    patch -Np1 -i ${srcdir}/6527.patch
    patch -Np1 -i ${srcdir}/vlc-3.0.21-taglib-1.patch
    patch -Np1 -i ${srcdir}/vlc-3.0.21-ffmpeg8-1.patch
    patch -Np1 -i ${srcdir}/vlc-3.0.21-live555.patch

    ./bootstrap
}

build() {
    cd ${pkgbase}-${pkgver}

    local configure_args=(
        --disable-chromaprint
        --disable-fdkaac
        --disable-libgcrypt
        --disable-libplacebo
        --disable-opencv
        --disable-rpath
        --disable-schroedinger
        --disable-update-check
        --enable-a52
        --enable-aa
        --enable-alsa
        --enable-aom
        --enable-archive
        --enable-aribsub
        --enable-aribcam
        --enable-avahi
        --enable-avcodec
        --enable-avformat
        --enable-bluray
        --enable-caca
        --enable-chromecast
        --enable-dav1d
        --enable-dc1394
        --enable-dca
        --enable-dv1394
        --enable-dvbpsi
        --enable-dvdnav
        --enable-dvdread
        --enable-faad
        --enable-flac
        --enable-fluidsynth
        --enable-fontconfig
        --enable-freetype
        --enable-fribidi
        --enable-gnutls
        --enable-gme
        --enable-goom
        --enable-gst-decode
        --enable-harfbuzz
        --enable-jack
        --enable-jpeg
        --enable-kate
        --enable-kwallet
        --enable-libass
        --enable-libcddb
        --enable-libmpeg2
        --enable-libva
        --enable-libxml2
        --enable-lirc
        --enable-live555
        --enable-mad
        --enable-matroska
        --enable-mod
        --enable-mpc
        --enable-mpg123
        --enable-microdns
        --enable-mtp
        --enable-ncurses
        --enable-nfs
        --enable-nls
        --enable-notify
        --enable-ogg
        --enable-oggspots
        --enable-opus
        --enable-png
        --enable-postproc
        --enable-projectm
        --enable-pulse
        --enable-realrtsp
        --enable-samplerate
        --enable-sdl-image
        --enable-secret
        --enable-sftp
        --enable-shout
        --enable-soxr
        --enable-speex
        --enable-srt
        --enable-svg
        --enable-svgdec
        --enable-taglib
        --enable-tiger
        --enable-twolame
        --enable-upnp
        --enable-vcd
        --enable-vdpau
        --enable-vlc
        --enable-vorbis
        --enable-vpx
        --enable-wayland
        --enable-x264
        --enable-x265
        --enable-zvbi
        --disable-smbclient
        --disable-qt
        --disable-skins2
        --sysconfdir=/etc
        --with-kde-solid=/usr/share/solid/actions/
        ${configure_options}
    )

    BUILDCC="${CHOST}-gcc" ./configure "${configure_args[@]}"

    make
}

package_vlc() {
    depends=(
        'bash'
        'hicolor-icon-theme'
    )

    cd ${pkgbase}-${pkgver}

    make DESTDIR=${pkgdir} docdir=/usr/share/doc/${pkgbase}-${pkgver} install

    _pick libvlc ${pkgdir}/usr/include
    _pick libvlc ${pkgdir}/usr/lib64/libvlc*
    _pick libvlc ${pkgdir}/usr/lib64/pkgconfig/{libvlc,vlc-plugin}.pc
    _pick libvlc ${pkgdir}/usr/lib64/vlc/vlc-cache-gen

    _pick vlc-cli ${pkgdir}/usr/bin/{vlc,cvlc,rvlc,vlc-wrapper}
    _pick vlc-cli ${pkgdir}/usr/share/man/man1/vlc{,-wrapper}.1*

    _pick vlc-gui-ncurses ${pkgdir}/usr/bin/nvlc
    _pick vlc-gui-ncurses ${pkgdir}/usr/lib64/vlc/plugins/gui/libncurses_plugin.so

    _pick vlc-plugin-a52dec ${pkgdir}/usr/lib64/vlc/plugins/codec/liba52_plugin.so

    _pick vlc-plugin-aalib ${pkgdir}/usr/lib64/vlc/plugins/video_output/libaa_plugin.so

    _pick vlc-plugin-alsa ${pkgdir}/usr/lib64/vlc/plugins/access/libaccess_alsa_plugin.so
    _pick vlc-plugin-alsa ${pkgdir}/usr/lib64/vlc/plugins/audio_output/libalsa_plugin.so

    _pick vlc-plugin-aom ${pkgdir}/usr/lib64/vlc/plugins/codec/libaom_plugin.so

    _pick vlc-plugin-archive ${pkgdir}/usr/lib64/vlc/plugins/stream_extractor/libarchive_plugin.so

    _pick vlc-plugin-aribb24 ${pkgdir}/usr/lib64/vlc/plugins/codec/libaribsub_plugin.so

    _pick vlc-plugin-aribb25 ${pkgdir}/usr/lib64/vlc/plugins/stream_filter/libaribcam_plugin.so

    _pick vlc-plugin-ass ${pkgdir}/usr/lib64/vlc/plugins/codec/liblibass_plugin.so

    _pick vlc-plugin-avahi ${pkgdir}/usr/lib64/vlc/plugins/services_discovery/libavahi_plugin.so

    _pick vlc-plugin-bluray ${pkgdir}/usr/lib64/vlc/plugins/access/liblibbluray_plugin.so

    _pick vlc-plugin-caca ${pkgdir}/usr/lib64/vlc/plugins/video_output/libcaca_plugin.so

    _pick vlc-plugin-cddb ${pkgdir}/usr/lib64/vlc/plugins/access/libcdda_plugin.so

    _pick vlc-plugin-chromecast ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_chromecast_plugin.so

    _pick vlc-plugin-dav1d ${pkgdir}/usr/lib64/vlc/plugins/codec/libdav1d_plugin.so

    _pick vlc-plugin-dbus ${pkgdir}/usr/lib64/vlc/plugins/control/libdbus_plugin.so

    _pick vlc-plugin-dbus-screensaver ${pkgdir}/usr/lib64/vlc/plugins/misc/libdbus_screensaver_plugin.so

    _pick vlc-plugin-dca ${pkgdir}/usr/lib64/vlc/plugins/codec/libdca_plugin.so

    _pick vlc-plugin-dvb ${pkgdir}/usr/lib64/vlc/plugins/access/libdvb_plugin.so
    _pick vlc-plugin-dvb ${pkgdir}/usr/lib64/vlc/plugins/demux/libts_plugin.so
    _pick vlc-plugin-dvb ${pkgdir}/usr/lib64/vlc/plugins/mux/libmux_ts_plugin.so

    _pick vlc-plugin-dvd ${pkgdir}/usr/lib64/vlc/plugins/access/libdvdnav_plugin.so
    _pick vlc-plugin-dvd ${pkgdir}/usr/lib64/vlc/plugins/access/libdvdread_plugin.so

    _pick vlc-plugin-faad2 ${pkgdir}/usr/lib64/vlc/plugins/codec/libfaad_plugin.so

    _pick vlc-plugin-ffmpeg ${pkgdir}/usr/lib64/vlc/plugins/access/libavio_plugin.so
    _pick vlc-plugin-ffmpeg ${pkgdir}/usr/lib64/vlc/plugins/codec/libavcodec_plugin.so
    _pick vlc-plugin-ffmpeg ${pkgdir}/usr/lib64/vlc/plugins/codec/libvaapi_drm_plugin.so
    _pick vlc-plugin-ffmpeg ${pkgdir}/usr/lib64/vlc/plugins/codec/libvaapi_plugin.so
    _pick vlc-plugin-ffmpeg ${pkgdir}/usr/lib64/vlc/plugins/demux/libavformat_plugin.so
    _pick vlc-plugin-ffmpeg ${pkgdir}/usr/lib64/vlc/plugins/packetizer/libpacketizer_avparser_plugin.so
    _pick vlc-plugin-ffmpeg ${pkgdir}/usr/lib64/vlc/plugins/vdpau/libvdpau_avcodec_plugin.so
    _pick vlc-plugin-ffmpeg ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libswscale_plugin.so

    _pick vlc-plugin-firewire ${pkgdir}/usr/lib64/vlc/plugins/access/libdc1394_plugin.so
    _pick vlc-plugin-firewire ${pkgdir}/usr/lib64/vlc/plugins/access/libdv1394_plugin.so

    _pick vlc-plugin-flac ${pkgdir}/usr/lib64/vlc/plugins/codec/libflac_plugin.so

    _pick vlc-plugin-fluidsynth ${pkgdir}/usr/lib64/vlc/plugins/codec/libfluidsynth_plugin.so

    _pick vlc-plugin-freetype ${pkgdir}/usr/lib64/vlc/plugins/text_renderer/libfreetype_plugin.so

    _pick vlc-plugin-gme ${pkgdir}/usr/lib64/vlc/plugins/demux/libgme_plugin.so

    _pick vlc-plugin-gnutls ${pkgdir}/usr/lib64/vlc/plugins/misc/libgnutls_plugin.so

    _pick vlc-plugin-gstreamer ${pkgdir}/usr/lib64/vlc/plugins/codec/libgstdecode_plugin.so

    _pick vlc-plugin-inflate ${pkgdir}/usr/lib64/vlc/plugins/stream_filter/libinflate_plugin.so

    _pick vlc-plugin-jack ${pkgdir}/usr/lib64/vlc/plugins/access/libaccess_jack_plugin.so
    _pick vlc-plugin-jack ${pkgdir}/usr/lib64/vlc/plugins/audio_output/libjack_plugin.so

    _pick vlc-plugin-journal ${pkgdir}/usr/lib64/vlc/plugins/logger/libsd_journal_plugin.so

    _pick vlc-plugin-jpeg ${pkgdir}/usr/lib64/vlc/plugins/codec/libjpeg_plugin.so

    _pick vlc-plugin-kate ${pkgdir}/usr/lib64/vlc/plugins/codec/libkate_plugin.so

    _pick vlc-plugin-kwallet ${pkgdir}/usr/lib64/vlc/plugins/keystore/libkwallet_plugin.so

    _pick vlc-plugin-libsecret ${pkgdir}/usr/lib64/vlc/plugins/keystore/libsecret_plugin.so

    _pick vlc-plugin-lirc ${pkgdir}/usr/lib64/vlc/plugins/control/liblirc_plugin.so

    _pick vlc-plugin-live555 ${pkgdir}/usr/lib64/vlc/plugins/access/liblive555_plugin.so

    _pick vlc-plugin-lua ${pkgdir}/usr/lib64/vlc/lua/
    _pick vlc-plugin-lua ${pkgdir}/usr/lib64/vlc/plugins/lua/
    _pick vlc-plugin-lua ${pkgdir}/usr/share/vlc/lua/
    _pick vlc-plugin-lua ${pkgdir}/usr/share/doc/${pkgbase}-${pkgver}/lua/

    _pick vlc-plugin-mad ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libmad_plugin.so

    _pick vlc-plugin-matroska ${pkgdir}/usr/lib64/vlc/plugins/demux/libmkv_plugin.so

    _pick vlc-plugin-mdns ${pkgdir}/usr/lib64/vlc/plugins/services_discovery/libmicrodns_plugin.so

    _pick vlc-plugin-modplug ${pkgdir}/usr/lib64/vlc/plugins/demux/libmod_plugin.so

    _pick vlc-plugin-mpeg2 ${pkgdir}/usr/lib64/vlc/plugins/codec/liblibmpeg2_plugin.so

    _pick vlc-plugin-mpg123 ${pkgdir}/usr/lib64/vlc/plugins/codec/libmpg123_plugin.so

    _pick vlc-plugin-mtp ${pkgdir}/usr/lib64/vlc/plugins/access/libaccess_mtp_plugin.so
    _pick vlc-plugin-mtp ${pkgdir}/usr/lib64/vlc/plugins/services_discovery/libmtp_plugin.so

    _pick vlc-plugin-musepack ${pkgdir}/usr/lib64/vlc/plugins/demux/libmpc_plugin.so

    _pick vlc-plugin-nfs ${pkgdir}/usr/lib64/vlc/plugins/access/libnfs_plugin.so

    _pick vlc-plugin-notify ${pkgdir}/usr/lib64/vlc/plugins/notify/libnotify_plugin.so

    _pick vlc-plugin-ogg ${pkgdir}/usr/lib64/vlc/plugins/demux/libogg_plugin.so
    _pick vlc-plugin-ogg ${pkgdir}/usr/lib64/vlc/plugins/mux/libmux_ogg_plugin.so

    _pick vlc-plugin-opus ${pkgdir}/usr/lib64/vlc/plugins/codec/libopus_plugin.so

    _pick vlc-plugin-png ${pkgdir}/usr/lib64/vlc/plugins/codec/libpng_plugin.so

    _pick vlc-plugin-pulse ${pkgdir}/usr/lib64/vlc/libvlc_pulse.so*
    _pick vlc-plugin-pulse ${pkgdir}/usr/lib64/vlc/plugins/access/libpulsesrc_plugin.so
    _pick vlc-plugin-pulse ${pkgdir}/usr/lib64/vlc/plugins/audio_output/libpulse_plugin.so
    _pick vlc-plugin-pulse ${pkgdir}/usr/lib64/vlc/plugins/services_discovery/libpulselist_plugin.so

    # _pick vlc-plugin-quicksync ${pkgdir}/usr/lib64/vlc/plugins/codec/libqsv_plugin.so

    _pick vlc-plugin-samplerate ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libsamplerate_plugin.so

    _pick vlc-plugin-sdl ${pkgdir}/usr/lib64/vlc/plugins/codec/libsdl_image_plugin.so

    _pick vlc-plugin-sftp ${pkgdir}/usr/lib64/vlc/plugins/access/libsftp_plugin.so

    _pick vlc-plugin-shout ${pkgdir}/usr/lib64/vlc/plugins/access_output/libaccess_output_shout_plugin.so

    # _pick vlc-plugin-smb ${pkgdir}/usr/lib64/vlc/plugins/access/libsmb_plugin.so

    _pick vlc-plugin-soxr ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libsoxr_plugin.so

    _pick vlc-plugin-speex ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libspeex_resampler_plugin.so
    _pick vlc-plugin-speex ${pkgdir}/usr/lib64/vlc/plugins/codec/libspeex_plugin.so

    _pick vlc-plugin-srt ${pkgdir}/usr/lib64/vlc/plugins/access/libaccess_srt_plugin.so
    _pick vlc-plugin-srt ${pkgdir}/usr/lib64/vlc/plugins/access_output/libaccess_output_srt_plugin.so

    _pick vlc-plugin-svg ${pkgdir}/usr/lib64/vlc/plugins/codec/libsvgdec_plugin.so
    _pick vlc-plugin-svg ${pkgdir}/usr/lib64/vlc/plugins/text_renderer/libsvg_plugin.so

    _pick vlc-plugin-tag ${pkgdir}/usr/lib64/vlc/plugins/meta_engine/libtaglib_plugin.so

    _pick vlc-plugin-theora ${pkgdir}/usr/lib64/vlc/plugins/codec/libtheora_plugin.so

    _pick vlc-plugin-twolame ${pkgdir}/usr/lib64/vlc/plugins/codec/libtwolame_plugin.so

    _pick vlc-plugin-udev ${pkgdir}/usr/lib64/vlc/plugins/services_discovery/libudev_plugin.so

    _pick vlc-plugin-upnp ${pkgdir}/usr/lib64/vlc/plugins/services_discovery/libupnp_plugin.so

    _pick vlc-plugin-vorbis ${pkgdir}/usr/lib64/vlc/plugins/codec/libvorbis_plugin.so

    _pick vlc-plugin-vpx ${pkgdir}/usr/lib64/vlc/plugins/codec/libvpx_plugin.so

    _pick vlc-plugin-x264 ${pkgdir}/usr/lib64/vlc/plugins/codec/libx26410b_plugin.so
    _pick vlc-plugin-x264 ${pkgdir}/usr/lib64/vlc/plugins/codec/libx264_plugin.so

    _pick vlc-plugin-x265 ${pkgdir}/usr/lib64/vlc/plugins/codec/libx265_plugin.so

    _pick vlc-plugin-xml ${pkgdir}/usr/lib64/vlc/plugins/misc/libxml_plugin.so

    _pick vlc-plugin-zvbi ${pkgdir}/usr/lib64/vlc/plugins/access/liblinsys_sdi_plugin.so
    _pick vlc-plugin-zvbi ${pkgdir}/usr/lib64/vlc/plugins/access/libv4l2_plugin.so
    _pick vlc-plugin-zvbi ${pkgdir}/usr/lib64/vlc/plugins/codec/libzvbi_plugin.so

    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/libvlc_vdpau.so*
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/libvlc_xcb_events.so*
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/control/libxcb_hotkeys_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/services_discovery/libxcb_apps_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/vaapi/libvaapi_filters_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/vdpau/libvdpau_adjust_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/vdpau/libvdpau_chroma_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/vdpau/libvdpau_deinterlace_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/vdpau/libvdpau_display_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/vdpau/libvdpau_sharpen_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_output/libegl_wl_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_output/libegl_x11_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_output/libflaschen_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_output/libgl_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_output/libglconv_vaapi_drm_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_output/libglconv_vaapi_wl_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_output/libglconv_vaapi_x11_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_output/libglconv_vdpau_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_output/libglx_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_output/libwl_shell_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_output/libwl_shm_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_output/libxcb_window_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_output/libxcb_x11_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_output/libxcb_xv_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_output/libxdg_shell_plugin.so
    _pick vlc-plugins-video-output ${pkgdir}/usr/lib64/vlc/plugins/video_splitter/

    _pick vlc-plugins-visualization ${pkgdir}/usr/lib64/vlc/plugins/visualization/

    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libaccess_concat_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libaccess_imem_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libaccess_mms_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libaccess_realrtsp_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libattachment_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libdtv_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libfilesystem_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libftp_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libhttp_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libhttps_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libidummy_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libimem_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/librist_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/librtp_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libsatip_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libsdp_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libshm_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libtcp_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libtimecode_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libudp_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libvcd_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access/libvdr_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access_output/libaccess_output_dummy_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access_output/libaccess_output_file_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access_output/libaccess_output_http_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access_output/libaccess_output_rist_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/access_output/libaccess_output_udp_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libaudio_format_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libaudiobargraph_a_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libchorus_flanger_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libcompressor_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libdolby_surround_decoder_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libequalizer_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libgain_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libheadphone_channel_mixer_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libkaraoke_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libmono_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libnormvol_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libparam_eq_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libremap_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libscaletempo_pitch_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libscaletempo_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libsimple_channel_mixer_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libspatializer_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libstereo_widen_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libtospdif_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libtrivial_channel_mixer_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_filter/libugly_resampler_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_mixer/
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_output/libadummy_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_output/libafile_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/audio_output/libamem_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libadpcm_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libaes3_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libaraw_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libcc_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libcdg_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libcvdsub_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libddummy_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libdvbsub_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libedummy_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libg711_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/liblpcm_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/liboggspots_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/librawvideo_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/librtpvideo_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libscte18_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libscte27_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libspdif_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libspudec_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libstl_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libsubsdec_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libsubstx3g_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libsubsusf_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libsvcdsub_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libt140_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libtelx_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libtextst_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libttml_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libuleaddvaudio_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libwebvtt_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/codec/libxwd_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/control/libdummy_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/control/libgestures_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/control/libhotkeys_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/control/libmotion_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/control/libnetsync_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/control/liboldrc_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libadaptive_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libaiff_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libasf_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libau_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libavi_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libcaf_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libdemux_cdg_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libdemux_chromecast_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libdemux_stl_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libdemuxdump_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libdiracsys_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libdirectory_demux_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libes_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libflacsys_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libh26x_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libimage_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libmjpeg_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libmp4_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libmpgv_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libnoseek_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libnsc_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libnsv_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libnuv_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libplaylist_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libps_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libpva_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/librawaud_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/librawdv_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/librawvid_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libreal_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libsmf_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libsubtitle_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libtta_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libty_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libvc1_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libvobsub_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libvoc_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libwav_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/demux/libxa_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/keystore/libfile_keystore_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/keystore/libmemory_keystore_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/logger/libconsole_logger_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/logger/libfile_logger_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/logger/libsyslog_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/meta_engine/libfolder_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/misc/libaddonsfsstorage_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/misc/libaddonsvorepository_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/misc/libaudioscrobbler_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/misc/libexport_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/misc/libfingerprinter_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/misc/liblogger_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/misc/libstats_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/misc/libvod_rtsp_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/misc/libxdg_screensaver_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/mux/libmux_asf_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/mux/libmux_avi_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/mux/libmux_dummy_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/mux/libmux_mp4_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/mux/libmux_mpjpeg_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/mux/libmux_ps_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/mux/libmux_wav_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/packetizer/libpacketizer_a52_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/packetizer/libpacketizer_av1_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/packetizer/libpacketizer_copy_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/packetizer/libpacketizer_dirac_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/packetizer/libpacketizer_dts_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/packetizer/libpacketizer_flac_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/packetizer/libpacketizer_h264_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/packetizer/libpacketizer_hevc_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/packetizer/libpacketizer_mlp_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/packetizer/libpacketizer_mpeg4audio_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/packetizer/libpacketizer_mpeg4video_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/packetizer/libpacketizer_mpegaudio_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/packetizer/libpacketizer_mpegvideo_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/packetizer/libpacketizer_vc1_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/services_discovery/libmediadirs_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/services_discovery/libpodcast_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/services_discovery/libsap_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/spu/libaudiobargraph_v_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/spu/libdynamicoverlay_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/spu/liblogo_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/spu/libmarq_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/spu/libmosaic_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/spu/librss_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/spu/libsubsdelay_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_filter/libadf_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_filter/libcache_block_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_filter/libcache_read_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_filter/libdecomp_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_filter/libhds_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_filter/libprefetch_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_filter/librecord_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_filter/libskiptags_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_autodel_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_bridge_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_cycle_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_delay_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_description_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_display_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_dummy_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_duplicate_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_es_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_gather_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_mosaic_bridge_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_record_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_rtp_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_setid_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_smem_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_standard_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_stats_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/stream_out/libstream_out_transcode_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/text_renderer/libtdummy_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libchain_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libgrey_yuv_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libi420_10_p010_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libi420_nv12_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libi420_rgb_mmx_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libi420_rgb_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libi420_rgb_sse2_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libi420_yuy2_mmx_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libi420_yuy2_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libi420_yuy2_sse2_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libi422_i420_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libi422_yuy2_mmx_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libi422_yuy2_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libi422_yuy2_sse2_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/librv32_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libyuvp_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libyuy2_i420_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_chroma/libyuy2_i422_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libadjust_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libalphamask_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libanaglyph_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libantiflicker_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libball_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libblend_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libblendbench_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libbluescreen_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libcanvas_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libcolorthres_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libcroppadd_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libdeinterlace_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libedgedetection_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/liberase_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libextract_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libfps_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libfreeze_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libgaussianblur_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libgradfun_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libgradient_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libgrain_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libhqdn3d_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libinvert_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libmagnify_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libmirror_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libmotionblur_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libmotiondetect_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/liboldmovie_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libposterize_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libpsychedelic_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libpuzzle_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libripple_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/librotate_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libscale_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libscene_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libsepia_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libsharpen_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libtransform_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libvhs_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_filter/libwave_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_output/libfb_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_output/libvdummy_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_output/libvmem_plugin.so
    _pick vlc-plugins-base ${pkgdir}/usr/lib64/vlc/plugins/video_output/libyuv_plugin.so

    _pick vlc-plugins-extra ${pkgdir}/usr/lib64/vlc/plugins/access/liblinsys_hdsdi_plugin.so
    _pick vlc-plugins-extra ${pkgdir}/usr/lib64/vlc/plugins/access/libxcb_screen_plugin.so

    # remove unneeded/unused static library
    rm -v ${pkgdir}/usr/lib64/vlc/libcompat.a

    # remove utils script that is incompatible with gnome >= 3
    rm -v ${pkgdir}/usr/share/vlc/utils/gnome-vlc-default.sh

    # remove developer example project for libvlc
    rm -rv ${pkgdir}/usr/share/doc/${pkgbase}-${pkgver}/libvlc/

    # remove unneeded/compiled-in images
    rm -v ${pkgdir}/usr/share/vlc/vlc.ico
    find ${pkgdir}/usr/share/icons/hicolor/ -type f ! -iname "vlc.png" -delete

    # delete plugin registry, we will create it dynamically with an ALPM hook as part of the libvlc package
    rm -v ${pkgdir}/usr/lib64/vlc/plugins/plugins.dat

    # delete leftover libtool stuff to properly empty plugin directories
    find ${pkgdir}/usr/lib64/vlc/ -type f -iname "*.la" -delete
    # delete empty plugin directories
    rmdir -v ${pkgdir}/usr/lib64/vlc/plugins/{access{,_output},audio_{filter,output},codec,control,demux,gui,keystore,logger,meta_engine,misc,mux,notify,packetizer,services_discovery,spu,stream_{extractor,filter,out},text_renderer,vaapi,vdpau,video_{chroma,filter,output}}
}

package_libvlc() {
    pkgdesc+=" - library"
    depends=(
        'dbus'
        'gcc-libs'
        'glibc'
    )

    mv -v ${pkgname}/* ${pkgdir}

    # install ALPM hook to update the VLC plugin cache when /usr/lib64/vlc/plugins/ is altered
    install -Dm 644 update-vlc-plugin-cache.hook -t ${pkgdir}/usr/share/libalpm/hooks/

    # create an empty plugin cache, so that the ALPM hook can write to it
    install -vdm 755 ${pkgdir}/usr/lib64/vlc/plugins/
    touch ${pkgdir}/usr/lib64/vlc/plugins/plugins.dat
}

package_vlc-cli() {
    pkgdesc+=" - command line interface"
    depends=(
        'bash'
        'glibc'
        'libvlc'
        "vlc-plugins-base=${pkgver}"
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-gui-ncurses() {
    pkgdesc+=" - Ncurses TUI"
    depends=(
        'bash'
        'glibc'
        'libvlc'
        'ncurses'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-a52dec() {
    pkgdesc+=" - ATSC A/52 (AC-3) plugin"
    depends=(
        'a52dec'
        'glibc'
        'libvlc'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-aalib() {
    pkgdesc+=" - ASCII art video output plugin"
    depends=(
        'aalib'
        'glibc'
        'libvlc'
        'libx11'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-alsa() {
    pkgdesc+=" - ALSA plugins"
    depends=(
        'alsa-lib'
        'glibc'
        'libvlc'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-aom() {
    pkgdesc+=" - AOM AV1 plugin"
    depends=(
        'glibc'
        'libaom'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-archive() {
    pkgdesc+=" - stream extractor plugin"
    depends=(
        'glibc'
        'libarchive'
        'libvlc'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-aribb24() {
    pkgdesc+=" - ARIB STD-B24 plugins"
    depends=(
        'aribb24'
        'glibc'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-aribb25() {
    pkgdesc+=" - ARIB STD-B25 plugin"
    depends=(
        'aribb25'
        'glibc'
        'libvlc'
        'pcsclite'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-ass() {
    pkgdesc+=" - SSA/ASS subtitle plugin"
    depends=(
        'glibc'
        'libass'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-avahi() {
    pkgdesc+=" - mDNS/DNS-SD plugin"
    depends=(
        'avahi'
        'glibc'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-bluray() {
    pkgdesc+=" - Blu-ray plugin"
    depends=(
        'glibc'
        'libbluray'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-caca() {
    pkgdesc+=" - Color ASCII art video output plugin"
    depends=(
        'glibc'
        'libcaca'
        'libvlc'
        'libx11'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-cddb() {
    pkgdesc+=" - CDDB plugin"
    depends=(
        'glibc'
        'libcddb'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-chromecast() {
    pkgdesc+=" - Chromecast plugin"
    depends=(
        'abseil-cpp'
        'gcc-libs'
        'glibc'
        'libvlc'
        'protobuf'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-dav1d() {
    pkgdesc+=" - dav1d AV1 plugin"
    depends=(
        'dav1d'
        'glibc'
        'libvlc'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-dbus() {
    pkgdesc+=" - Dbus plugin"
    depends=(
        'dbus'
        'glibc'
        'libvlc'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-dbus-screensaver() {
    pkgdesc+=" - dbus screensaver plugin"
    depends=(
        'dbus'
        'glibc'
        'libvlc'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-dca() {
    pkgdesc+=" - DTS Coherent Acoustics plugin"
    depends=(
        'glibc'
        'libdca'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-dvb() {
    pkgdesc+=" - DVB plugins"
    depends=(
        'aribb24'
        'glibc'
        'libdvbpsi'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-dvd() {
    pkgdesc+=" - DVD plugins"
    depends=(
        'glibc'
        'libdvdnav'
        'libdvdread'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-faad2() {
    pkgdesc+=" - FAAD2 AAC plugin"
    depends=(
        'faad2'
        'glibc'
        'libvlc'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-ffmpeg() {
    pkgdesc+=" - FFMPEG plugins"
    depends=(
        'ffmpeg'
        'glibc'
        'libva'
        'libvlc'
        'libx11'
        'vlc-plugins-base'
        'vlc-plugins-video-output'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-firewire() {
    pkgdesc+=" - FireWire plugins"
    depends=(
        'gcc-libs'
        'glibc'
        'libavc1394'
        'libdc1394'
        'libraw1394'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-flac() {
    pkgdesc+=" - FLAC plugin"
    depends=(
        'flac'
        'glibc'
        'libvlc'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-fluidsynth() {
    pkgdesc+=" - FluidSynth plugin"
    depends=(
        'fluidsynth'
        'glibc'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-freetype() {
    pkgdesc+=" - subtitle and on screen display text rendering support"
    depends=(
        'fontconfig'
        'freetype2'
        'fribidi'
        'glibc'
        'harfbuzz'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-gme() {
    pkgdesc+=" - Game music emulation plugin"
    depends=(
        'glibc'
        'libgme'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-gnutls() {
    pkgdesc+=" - GnuTLS plugin"
    depends=(
        'glibc'
        'gnutls'
        'libvlc'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-gstreamer() {
    pkgdesc+=" - GStreamer plugin"
    depends=(
        'glib2'
        'glibc'
        'gst-plugins-base-libs'
        'gstreamer'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-inflate() {
    pkgdesc+=" - inflate plugin"
    depends=(
        'glibc'
        'libvlc'
        'zlib'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-jack() {
    pkgdesc+=" - JACK plugin"
    depends=(
        'glibc'
        'libvlc'
        'pipewire-jack'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-journal() {
    pkgdesc+=" - Systemd journal plugin"
    depends=(
        'glibc'
        'libvlc'
        'systemd-libs'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-jpeg() {
    pkgdesc+=" - JPEG plugin"
    depends=(
        'glibc'
        'libjpeg-turbo'
        'libvlc'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-kate() {
    pkgdesc+=" - kate plugin"
    depends=(
        'glibc'
        'libkate'
        'libtiger'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-kwallet() {
    pkgdesc+=" - Kwallet keystore plugin"
    depends=(
        'dbus'
        'glibc'
        'kwallet'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-libsecret() {
    pkgdesc+=" - libsecret/gnome-keyring plugin"
    depends=(
        'glib2'
        'glibc'
        'libsecret'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-lirc() {
    pkgdesc+=" - Infrared remote control plugin"
    depends=(
        'glibc'
        'libvlc'
        'lirc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-live555() {
    pkgdesc+=" - live555 RTP/RSTP client plugin"
    depends=(
        'gcc-libs'
        'glibc'
        'libvlc'
        'live-media'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-lua() {
    pkgdesc+=" - Lua scripting plugins"
    depends=(
        'gcc-libs'
        'glibc'
        'libvlc'
        'lua'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-mad() {
    pkgdesc+=" - MPEG Audio Decoder plugin"
    depends=(
        'glibc'
        'libmad'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-matroska() {
    pkgdesc+=" - Matroska plugin"
    depends=(
        'gcc-libs'
        'glibc'
        'libebml'
        'libmatroska'
        'libvlc'
        'zlib'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-mdns() {
    pkgdesc+=" - mDNS plugin"
    depends=(
        'glibc'
        'libmicrodns'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-modplug() {
    pkgdesc+=" - MOD plugin"
    depends=(
        'glibc'
        'libmodplug'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-mpeg2() {
    pkgdesc+=" - MPEG2 plugin"
    depends=(
        'glibc'
        'libmpeg2'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-mpg123() {
    pkgdesc+=" - MPG1/2/3 plugin"
    depends=(
        'glibc'
        'mpg123'
        'libvlc'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-mtp() {
    pkgdesc+=" - MTP plugins"
    depends=(
        'glibc'
        'libmtp'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-musepack() {
    pkgdesc+=" - MusePack plugin"
    depends=(
        'glibc'
        'libmpcdec'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-nfs() {
    pkgdesc+=" - NFS plugin"
    depends=(
        'glibc'
        'libnfs'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-notify() {
    pkgdesc+=" - notification plugin"
    depends=(
        'gdk-pixbuf'
        'glib2'
        'glibc'
        'gtk3'
        'libnotify'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-ogg() {
    pkgdesc+=" - OGG plugins"
    depends=(
        'glibc'
        'libogg'
        'libvlc'
        'libvorbis'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-opus() {
    pkgdesc+=" - Opus plugin"
    depends=(
        'glibc'
        'opus'
        'libvlc'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-png() {
    pkgdesc+=" - PNG plugin"
    depends=(
        'glibc'
        'libpng'
        'libvlc'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-pulse() {
    pkgdesc+=" - PulseAudio plugins"
    depends=(
        'glibc'
        'libpulse'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-quicksync() {
    pkgdesc+=" - Intel QuickSync plugin"
    depends=(
        'glibc'
        'libmfx'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-samplerate() {
    pkgdesc+=" - samplerate plugin"
    depends=(
        'glibc'
        'libsamplerate'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-sdl() {
    pkgdesc+=" - SDL plugin"
    depends=(
        'glibc'
        'sdl12-compat'
        'sdl_image'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-sftp() {
    pkgdesc+=" - SFTP plugin"
    depends=(
        'glibc'
        'libssh2'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-shout() {
    pkgdesc+=" - shoutcast plugin"
    depends=(
        'glibc'
        'libshout'
        'libvlc'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-smb() {
    pkgdesc+=" - SMB plugin"
    depends=(
        'glibc'
        'smbclient'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-soxr() {
    pkgdesc+=" - SoX Resampler plugin"
    depends=(
        'glibc'
        'libsoxr'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-speex() {
    pkgdesc+=" - Speex plugins"
    depends=(
        'glibc'
        'libvlc'
        'speex'
        'speexdsp'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-srt() {
    pkgdesc+=" - SRT subtitle file support"
    depends=(
        'glibc'
        'libvlc'
        'srt'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-svg() {
    pkgdesc+=" - SVG plugins"
    depends=(
        'cairo'
        'glib2'
        'glibc'
        'librsvg'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-tag() {
    pkgdesc+=" - tag plugin"
    depends=(
        'gcc-libs'
        'glibc'
        'libvlc'
        'taglib'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-theora() {
    pkgdesc+=" - Theora plugins"
    depends=(
        'glibc'
        'libtheora'
        'libvlc'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-twolame() {
    pkgdesc+=" - TwoLAME plugins"
    depends=(
        'glibc'
        'libvlc'
        'twolame'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-udev() {
    pkgdesc+=" - udev plugin"
    depends=(
        'alsa-lib'
        'glibc'
        'libvlc'
        'systemd-libs'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-upnp() {
    pkgdesc+=" - UPnP plugin"
    depends=(
        'gcc-libs'
        'glibc'
        'libupnp'
        'libvlc'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-vorbis() {
    pkgdesc+=" - Vorbis plugin"
    depends=(
        'glibc'
        'libvlc'
        'libvorbis'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-vpx() {
    pkgdesc+=" - VP8 and VP9 plugin"
    depends=(
        'glibc'
        'libvlc'
        'libvpx'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-x264() {
    pkgdesc+=" - H264/AVC encoding"
    depends=(
        'glibc'
        'libvlc'
        'vlc-plugins-base'
        'x264'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-x265() {
    pkgdesc+=" - H265/HEVC encoding"
    depends=(
        'glibc'
        'libvlc'
        'vlc-plugins-base'
        'x265'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-xml() {
    pkgdesc+=" - XML plugin"
    depends=(
        'glibc'
        'libvlc'
        'libxml2'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugin-zvbi() {
    pkgdesc+=" - VBI plugins"
    depends=(
        'glibc'
        'libvlc'
        'zvbi'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugins-all() {
    pkgdesc+=" - all plugins"
    depends=(
        'vlc-plugin-ffmpeg'
        'vlc-plugin-fluidsynth'
        'vlc-plugin-firewire'
        'vlc-plugin-gstreamer'
        'vlc-plugin-jack'
        'vlc-plugin-kwallet'
        'vlc-plugin-libsecret'
        'vlc-plugin-lua'
        'vlc-plugin-notify'
        'vlc-plugin-pulse'
        # 'vlc-plugin-smb'
        'vlc-plugin-svg'
        'vlc-plugin-x264'
        'vlc-plugin-x265'
        'vlc-plugins-base'
        'vlc-plugins-extra'
        'vlc-plugins-video-output'
        'vlc-plugins-visualization'
    )
}

package_vlc-plugins-base() {
    pkgdesc+=" - base plugins"
    depends=(
        'gcc-libs'
        'glibc'
        'libvlc'
        'vlc-plugin-alsa'
        'vlc-plugin-a52dec'
        'vlc-plugin-archive'
        'vlc-plugin-dav1d'
        'vlc-plugin-dbus'
        'vlc-plugin-dbus-screensaver'
        'vlc-plugin-faad2'
        'vlc-plugin-flac'
        'vlc-plugin-gnutls'
        'vlc-plugin-inflate'
        'vlc-plugin-jpeg'
        'vlc-plugin-journal'
        'vlc-plugin-mpg123'
        'vlc-plugin-ogg'
        'vlc-plugin-opus'
        'vlc-plugin-png'
        'vlc-plugin-shout'
        'vlc-plugin-speex'
        'vlc-plugin-tag'
        'vlc-plugin-theora'
        'vlc-plugin-twolame'
        'vlc-plugin-vorbis'
        'vlc-plugin-vpx'
        'vlc-plugin-xml'
        'zlib'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugins-extra() {
    pkgdesc+=" - extra plugins"
    depends=(
        'glibc'
        'libvlc'
        'libxcb'
        'vlc-plugin-aalib'
        'vlc-plugin-aom'
        'vlc-plugin-aribb24'
        'vlc-plugin-aribb25'
        'vlc-plugin-ass'
        'vlc-plugin-avahi'
        'vlc-plugin-bluray'
        'vlc-plugin-caca'
        'vlc-plugin-cddb'
        'vlc-plugin-chromecast'
        'vlc-plugin-dca'
        'vlc-plugin-dvb'
        'vlc-plugin-dvd'
        'vlc-plugin-freetype'
        'vlc-plugin-gme'
        'vlc-plugin-kate'
        'vlc-plugin-lirc'
        'vlc-plugin-live555'
        'vlc-plugin-mad'
        'vlc-plugin-matroska'
        'vlc-plugin-mdns'
        'vlc-plugin-modplug'
        'vlc-plugin-mpeg2'
        'vlc-plugin-mtp'
        'vlc-plugin-musepack'
        'vlc-plugin-nfs'
        # 'vlc-plugin-quicksync'
        'vlc-plugin-samplerate'
        'vlc-plugin-sdl'
        'vlc-plugin-sftp'
        'vlc-plugin-soxr'
        'vlc-plugin-srt'
        'vlc-plugin-udev'
        'vlc-plugin-upnp'
        'vlc-plugin-zvbi'
        'vlc-plugins-base'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugins-video-output() {
    pkgdesc+=" - video output plugins"
    depends=(
        'gcc-libs'
        'glibc'
        'libglvnd'
        'libva'
        'libvlc'
        'libx11'
        'libxcb'
        'wayland'
        'xcb-util-keysyms'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_vlc-plugins-visualization() {
    pkgdesc+=" - visualization plugins"
    depends=(
        'gcc-libs'
        'glibc'
        'libglvnd'
        'libgoom2'
        'libvlc'
        'projectm'
        'dejavu-fonts-ttf'
    )

    mv -v ${pkgname}/* ${pkgdir}
}
