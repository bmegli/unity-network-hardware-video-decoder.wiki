Library depends on:
- [unhvd-native](https://github.com/bmegli/unhvd-native) (used as Unity native plugin)
   - [NHVD Network Hardware Video Decoder](https://github.com/bmegli/network-hardware-video-decoder)
      - [MLSP Minimal Latency Streaming Protocol](https://github.com/bmegli/minimal-latency-streaming-protocol)
      - [HVD Hardware Video Decoder](https://github.com/bmegli/hardware-video-decoder)
         - FFmpeg `avcodec` and `avutil` (at least 3.4 version)
   - [HDU Hardware Depth Unprojector](https://github.com/bmegli/hardware-depth-unprojector)

unhvd-native and its dependencies are included as submodules apart from FFmpeg.
