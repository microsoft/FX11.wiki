Creates an effect from a complied shader blob on disk.

    HRESULT WINAPI D3DX11CreateEffectFromFile(
       LPCWSTR pFileName,
       UINT FXFlags,
       ID3D11Device *pDevice,
       ID3DX11Effect **ppEffect );

_This function is not present in the legacy DirectX SDK version of Effects 11._

# Headers

```cpp
#include <d3dcompiler.h>
#include "d3dx11effect.h"
```

# Parameters
_pFileName_: Pointer to filename of compiled shader blob (should have been compiled using the ``fx_5_0`` profile).

_FXFlags_: Same as D3DCompile Flags2. See [D3DCOMPILE_EFFECT](https://docs.microsoft.com/en-us/windows/win32/direct3dhlsl/d3dcompile-effect-constants).


_pDevice_: Direct3D device for creating rendering resources and modifying state.

_ppEffect_: Pointer to the newly created effect instance.

# Remark
This is the 'disk file' version of the original [D3DX11CreateEffectFromMemory](https://docs.microsoft.com/en-us/windows/win32/direct3d11/d3dx11createeffectfrommemory)
