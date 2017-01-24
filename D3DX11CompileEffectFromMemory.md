Compiles text-based FX source in memory using the ``fx_5_0`` profile and then creates an effect.

    HRESULT D3DX11CompileEffectFromMemory(
       LPCVOID pData, SIZE_T DataLength, LPCSTR srcName,
       const D3D_SHADER_MACRO *pDefines, ID3DInclude *pInclude,
       UINT HLSLFlags, UINT FXFlags,
       ID3D11Device *pDevice,
       ID3DX11Effect **ppEffect,
       ID3DBlob **ppErrors );

_This function is not present in the legacy DirectX SDK version of Effects 11._

# Parameters

_pData_, _DataLength_: Pointer to memory buffer containing the FX source to compile.

_srcName_: Optional source name used in compile error output and for 'debug object naming'

_pDefines_: An array of nul-terminated macro definitions. See [D3D_SHADER_MACRO](http://msdn.microsoft.com/en-us/library/ff728732.aspx)

_pInclude_: A pointer to a ID3DInclude for handling include files. Can be set to ``D3D_COMPILE_STANDARD_FILE_INCLUDE`` when using D3DCompile #46 or later. Setting this to nullptr will cause an error if the source contains an ``#include`` statement. See [ID3DInclude](http://msdn.microsoft.com/en-us/library/ff728746.aspx)

_HLSLFlags_: Same as D3DCompile Flags1. See [D3DCOMPILE](http://msdn.microsoft.com/en-us/library/gg615083.aspx) constants.

_FXFlags_: Same as D3DCompile Flags2. See [D3DCOMPILE_EFFECT](http://msdn.microsoft.com/en-us/library/gg615084.aspx) constants.

_pDevice_: Direct3D device for creating rendering resources and modifying state

_ppEffect_: Pointer to the newly created effect instance.

_ppErrors_: Optional compiler error messages return.
