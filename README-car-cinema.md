# libVLC as built into Car Cinema

This fork holds the exact libVLC source inside the iOS app **Car Cinema** (BlinovLab), as the
GNU Lesser General Public License 2.1 asks of a modified library.

**Tag `car-cinema-1.0.9`** is the source built into Car Cinema 1.0.9:

1. VideoLAN's `f7caf7922478f6cb7f1654b813d0c462d3e86f4a` (master, 2026-11-07) — the libVLC commit that
   VLCKit `e596c19` is tested with;
2. VLCKit's own libVLC patches (`libvlc/patches/0001`–`0012` in VLCKit), as VLCKit's build applies them;
3. Car Cinema's twelve patches, on top:
   - ours: `transcode: pcr_sync: keep PCR event entries indexed by ES id`;
     `contrib: dvbpsi: reset the PSI decoder on a section too long`;
     `videotoolbox: decoder: do not read the frame info after handing it to VT`;
     `apple: build.sh: compile with NDEBUG for a release build, the contribs too`;
     `input: start-time honours input-fast-seek`;
     `avformat: mux: let FFmpeg work out the pictures' decoding stamps`;
   - fixes VideoLAN merged into master after `f7caf7922`, cherry-picked (`git cherry-pick -x`):
     four `codec/videotoolbox` changes for in-band SPS/PPS changes and two `vout/vsbd` rotation-pool fixes
     (Felix Paul Kühne).

**Branch `car-cinema`, after 1.0.9** — for Car Cinema's next release (tagged `car-cinema-<version>` when it
ships), seven more of ours on top:

- `demux: mkv: guess a video track's frame duration when it has no DefaultDuration`;
- `input_clock: a paced input's stream running ahead of the system clock is no clock gap below a minute`.
- `contrib: ffmpeg: update to 9.0.3` and `contrib: libxml2: update to 2.15.4` — their security fixes
  (FFmpeg's DXVA HEVC RExt patch, for Windows only, is applied there only: it does not apply to 9.0.3).
- `contrib: freetype2: update to 2.15.0` — its security fixes, with its new HVF driver off (on iOS it
  left symbols a static FreeType cannot give);
- `demux: mkv: say when a video track's frame duration is guessed` — once a track, for Car Cinema's
  support record.
- `input_clock: the gap of a paced input is the item's to ask for` — the minute above becomes an input
  option, `clock-paced-gap` (milliseconds, 300 by default as for any input). libVLC takes every HTTP
  source for a paced input, a live channel too, and one whose clock leapt a few seconds ahead stood for
  the leap; Car Cinema asks for the minute for a film's file only.

Together they stop an MKV whose video track has no DefaultDuration from running ahead by minutes: every
frame of a GOP got the key frame's decoding stamp, the stream's clock leapt by whole GOPs, and each leap
was taken for a clock gap that dropped what was decoded.

The library is built with VLCKit from <https://github.com/Serhii-Blinov/vlckit>, branch `car-cinema`
(tag `car-cinema-1.0.9`): its `compileAndBuildVLCKit.sh` resets libVLC to `f7caf7922` and applies the
patches in `libvlc/patches` — VideoLAN's, then ours (`9xxxx-*.patch`, the same changes as the commits
here). Release build, arm64 device and arm64 simulator:

    ./compileAndBuildVLCKit.sh -f -r

Car Cinema loads VLCKit as a dynamic framework (`VLCKit.framework` inside the app), so it can be replaced
by one built from this source.

Contact: s.blinov@outlook.com
