Controls the output of diagnostic information in Debug builds. It has no effect in Release builds.

    bool D3DX11DebugMute(bool mute);

_This function is not present in the legacy DirectX SDK version of Effects 11._

# Header

```cpp
#include "d3dx11effect.h"
```

# Parameters

_mute_: If set to false, debug output is suppressed. If set to true (the default), any diagnostic message is output to the debug window.

# Return value

Returns the old value for the mute flag. This allows you to do local suppression and restore the previous state:

    bool oldmute = D3DX11DebugMute(true);
    ...
    D3DX11DebugMute(oldmute);

# Remarks

Note that unlike the D3DX9 version of this function (``D3DXDebugMute``), this function does not attempt to suppress diagnostic output from Direct3D, DXGI, etc. You should continue to use the existing ``ID3D11InfoQueue``  and ``IDXGIInfoQueue`` interfaces for that.
