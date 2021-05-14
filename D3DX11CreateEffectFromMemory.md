Creates an effect from a complied shader blob in memory.

    HRESULT WINAPI D3DX11CreateEffectFromMemory(
       LPCVOID pData, SIZE_T DataLength,
       UINT FXFlags,
       ID3D11Device *pDevice,
       ID3DX11Effect **ppEffect, LPCSTR srcName = nullptr );

# Parameters

_pData_, _DataLength_: Pointer to memory buffer containing the compiled shader blob (should have been compiled using the ``fx_5_0`` profile).

_FXFlags_: Same as D3DCompile Flags2. See [D3DCOMPILE_EFFECT](http://msdn.microsoft.com/en-us/library/gg615084.aspx) constants. Include the ``<d3dcompiler.h>`` header for these values.

_pDevice_: Direct3D device for creating rendering resources and modifying state

_ppEffect_: Pointer to the newly created effect instance.

_srcName_: Optional source name used for 'debug object naming'

# Remark
This is signature compatible with the original [D3DX11CreateEffectFromMemory](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476273.aspx)