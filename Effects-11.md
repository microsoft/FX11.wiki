The original Effects 11 library is documented on MSDN.

[Programming Guide](http://msdn.microsoft.com/en-us/library/windows/desktop/ff476136.aspx)

[Reference](http://msdn.microsoft.com/en-us/library/windows/desktop/ff728664.aspx)

# API Differences from the original Effects 11
* SetBool, GetBool, SetBoolArray, SetBoolArray, SetBoolVector, GetBoolVector, SetBoolVectorArray, and GetBoolVectorArray use the C++ bool type rather than the Windows BOOL type. Note sizeof(bool) == 1 and sizeof(BOOL) == 4.

* ID3DX11EffectMatrixVariable includes some additional methods: SetMatrixPointerArray, GetMatrixPointerArray, SetMatrixTransposePointerArray, and GetMatrixTransposePointerArray

* D3DX11CreateEffectFromMemory takes an optional parameter which is used in the DEBUG version for 'debug object naming'.

* D3DX11CreateEffectFromFile loads a binary shader blob and create an effect instance from it. This is the 'disk' version of the original D3DX11CreateEffectFromMemory function.

* D3DX11CompileEffectFromMemory will compile text-based FX shader source in memory using the D3DCompile APIs and then create an effect instance from it.

* D3DX11CompileEffectFromFile will compile a text-based FX shader file using the D3DCompile APIs and then create an effect instance from it.

* The following types are now derived from IUnknown: ID3DX11EffectType, ID3DX11EffectVariable, ID3DX11EffectPass, ID3DX11EffectTechnique, ID3DX11EffectGroup. Note that these objects do not follow standard COM reference-counting rules and they are released when the parent ID3DX11Effect is released. This is mostly to simplify use of Effects 11 from managed languages.

* The `#define D3DX11_EFFECTS_VERSION` indicates the release version as a decimal number.

# Building
This code is designed to build with Visual Studio 2010 or later. It requires d3dcompiler.h and other Direct3D 11 headers from either the Windows 8.x SDK or the legacy DirectX SDK. Visual Studio 2012 or later includes the Windows 8.x SDK. Visual Studio 2010 users must install the [standalone Windows 8.1 SDK]( http://go.microsoft.com/fwlink/?LinkID=323507). Details on using the Windows 8.x SDK with VS 2010 are described on the [Visual C++ Team Blog](http://blogs.msdn.com/b/vcblog/archive/2012/11/23/using-the-windows-8-sdk-with-visual-studio-2010-configuring-multiple-projects.aspx).

This library has been updated to work without requiring any content from the DirectX SDK. For details, see [Where is the DirectX SDK?](http://msdn.microsoft.com/en-us/library/ee663275.aspx) and [Where is the DirectX SDK (2013 Edition)?](http://blogs.msdn.com/b/chuckw/archive/2013/07/01/where-is-the-directx-sdk-2013-edition.aspx)
