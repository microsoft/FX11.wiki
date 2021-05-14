Creates an effect from a complied shader blob in memory.

    HRESULT WINAPI D3DX11CreateEffectFromMemory(
       LPCVOID pData, SIZE_T DataLength,
       UINT FXFlags,
       ID3D11Device *pDevice,
       ID3DX11Effect **ppEffect, LPCSTR srcName = nullptr );

# Headers

```cpp
#include <d3dcompiler.h>
#include "d3dx11effect.h"
```

# Parameters

_pData_, _DataLength_: Pointer to memory buffer containing the compiled shader blob (should have been compiled using the ``fx_5_0`` profile).

_FXFlags_: Same as D3DCompile Flags2. See [D3DCOMPILE_EFFECT](https://docs.microsoft.com/en-us/windows/win32/direct3dhlsl/d3dcompile-effect-constants)
 constants.

_pDevice_: Direct3D device for creating rendering resources and modifying state

_ppEffect_: Pointer to the newly created effect instance.

_srcName_: Optional source name used for 'debug object naming'

# Remark
This is signature compatible with the original [D3DX11CreateEffectFromMemory](https://docs.microsoft.com/en-us/windows/win32/direct3d11/d3dx11createeffectfrommemory).
