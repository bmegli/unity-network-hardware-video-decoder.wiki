# Glass-to-glass latency

## Video

[Video](https://github.com/bmegli/unity-network-hardware-video-decoder/issues/2#issuecomment-524561538) (LoadRaw)

## Point Clouds

[Point Clouds](https://github.com/bmegli/unity-network-hardware-video-decoder/issues/9#issuecomment-580900262)

Notes:
- current implementation forces highest GPU [effort](https://github.com/bmegli/realsense-network-hardware-video-encoder/issues/7#issuecomment-607953458) for depth encoding which adds a few ms
- streaming infrared textured
   - requires additional texture encoding
   - which adds delay of [10 ms order](https://github.com/bmegli/realsense-network-hardware-video-encoder/issues/12#issuecomment-621357898)
   - which is [mitigated](https://github.com/bmegli/minimal-latency-streaming-protocol/issues/12) by sending depth data during texture encoding
- streaming colored textured
   - requires additional alignment
   - which adds delay of [10 ms order](https://github.com/bmegli/realsense-network-hardware-video-encoder/issues/18#issuecomment-641513329)


