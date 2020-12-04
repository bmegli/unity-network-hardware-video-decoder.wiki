## Overview

Native plugin [unhvd-native](https://github.com/bmegli/unhvd-native) is responsible for:
- receiving video/depth data on UDP port and hardware decoding ([NHVD](https://github.com/bmegli/network-hardware-video-decoder) library)
- optionally unprojecting depth map to point cloud ([HDU](https://github.com/bmegli/hardware-depth-unprojector) library)
- serving latest video frames/point cloud through easy interface

Unity side:
- `UNHVD` script is a wrapper around native [unhvd-native](https://github.com/bmegli/unhvd-native) library
- `RawImageVideoRenderer` script may be used for streaming to UI
- `VideoRenderer` script may be used for streaming to scene object
- `PointCloudRenderer` script may be used for streaming point clouds
- `GPUPointCloudRenderer` script does above with accelerated unprojection
	
## Workflow

### Video

Native library has a worker thread that collects frames from network, pushes frames to hardware for decoding.

Native library has functions that share frame data under mutex.

Example:
- `unhvd_frame_begin` function shares data under mutex
- `unhvd_frame_end` function releases the mutex

Unity side in `LateUpdate` script calls `begin` and `end` function. Between those calls it fills Texture data with native memory (never touched from managed side).

Data is never copied on native library side and managed Unity side.

### Point Clouds

Point clouds are streamed as depth maps with optional color.

See [depth encoding](https://github.com/bmegli/realsense-depth-to-vaapi-hevc10/wiki/How-it-works#the-encoding) and [infrared encoding](https://github.com/bmegli/realsense-ir-to-vaapi-h264/wiki/How-it-works#the-encoding) explanations.

#### PointCloudRenderer

After hardware decoding there is additional step with [unprojection](https://github.com/bmegli/realsense-depth-to-vaapi-hevc10/wiki/Decoding) and color mapping.\
The data is unprojected to Unity compatible `float3` and `color32` arrays. \
Same internal mesh data layout is set in Unity with [`Mesh.SetVertexBufferParams`](https://docs.unity3d.com/2019.3/Documentation/ScriptReference/Mesh.SetVertexBufferParams.html) (Unity 2019.3)

The arrays are:
- shared between `begin` and `end` functions
- wrapped with [`NativeArrayUnsafeUtility.ConvertExistingDataToNativeArray`](https://docs.unity3d.com/2019.3/Documentation/ScriptReference/Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.ConvertExistingDataToNativeArray.html)
- used for filling Mesh with [`Mesh.SetVertexBufferData(NativeArray<T>, ... )`](https://docs.unity3d.com/2019.3/Documentation/ScriptReference/Mesh.SetVertexBufferData.html) (Unity 2019.3)

This never touches or copies data from managed side. 

#### GPUPointCloudRenderer

There is no unprojection step on the native library side. \
Depth and color frames are shared like in Video workflow for filling textures. \
Unity side LateUpdate consumes textures with compute shader. \
Compute shader performs unprojection on GPU.\
The output is used by classic shaders to render the point cloud. 

Data is never copied on native library side and managed Unity side.\
After filling textures data is not touched by CPU again.

-------------------------------------------

All Video and PointCloud pipelines are graphics API agnostic (OpenGL, DirectX, Vulkan, etc.). This is left as responsibility of Unity.

