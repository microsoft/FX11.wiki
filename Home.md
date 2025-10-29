http://go.microsoft.com/fwlink/?LinkId=271568

:warning: *This project is 'archived'. It is still available for use for legacy projects or when using older developer education materials, but use of it for new projects is not recommended.*

[![GitHub Release Date](https://img.shields.io/github/release-date/Microsoft/FX11?style=for-the-badge)](https://github.com/microsoft/FX11/releases/latest) ![GitHub last commit](https://img.shields.io/github/last-commit/Microsoft/FX11?style=for-the-badge)

[![Nuget](https://img.shields.io/nuget/dt/fx11_desktop_2019?label=NuGet%20%28Win32%29&style=for-the-badge)](https://www.nuget.org/packages/fx11_desktop_2019/) [![Nuget VS 2017](https://img.shields.io/nuget/dt/fx11_desktop_2017?label=NuGet%20%28VS%202017%29&style=for-the-badge)](https://www.nuget.org/packages/fx11_desktop_2017/)

![Azure DevOps Win32](https://img.shields.io/azure-devops/build/mscodehub/514a36ae-ffa9-45c7-ad7b-e40d8c3f6ccf/2215?label=BUILD%20%28Win32%29&style=for-the-badge) ![Azure DevOps VS 2022](https://img.shields.io/azure-devops/build/mscodehub/514a36ae-ffa9-45c7-ad7b-e40d8c3f6ccf/2216?label=BUILD%20%28VS%202022%29&style=for-the-badge)

![Azure DevOps CMake](https://img.shields.io/azure-devops/build/mscodehub/514a36ae-ffa9-45c7-ad7b-e40d8c3f6ccf/2217?label=BUILD%20%28CMake%29&style=for-the-badge) ![Azure DevOps CMake VS2022](https://img.shields.io/azure-devops/build/mscodehub/514a36ae-ffa9-45c7-ad7b-e40d8c3f6ccf/2218?label=BUILD%20%28CMake%20VS%202022%29&style=for-the-badge)

![DirectX Logo](https://github.com/Microsoft/UVAtlas/wiki/Dx_logo.GIF) **Effects for Direct3D 11 (FX11)** is a management runtime for authoring HLSL shaders, render state, and runtime variables together in C++.

See this [blog post](https://walbourn.github.io/effects-for-direct3d-11-update/) for an overview.

[[Effects 11]] library

[[Samples]]

[[Resources]]

# Disclaimer

Effects 11 is being provided as a porting aid for older code that makes use of the Effects 10 (FX10) API or Effects 9 (FX9) API in the deprecated D3DX9 library. See [Microsoft Docs](https://docs.microsoft.com/en-us/windows/win32/direct3d11/d3d11-graphics-programming-guide-effects-differences) for a list of differences compared to the Effects 10 (FX10) library.

* The Effects 11 library is for use in *Win32 desktop applications*. FX11 requires the D3DCompiler API be available at runtime to provide shader reflection functionality, and this API is not deployable for Windows Store apps on Windows 8.0, Windows RT, or Windows phone 8.0.

* The `fx_5_0` profile support in the HLSL compiler is deprecated, and does not fully support DirectX 11.1 HLSL features such as minimum precision types.  It is supported in the Windows 8.x/Windows 10 SDK version of the HLSL compiler (``FXC.EXE``) and D3DCompile API (#46). It generates a deprecation warning with D3DCompile API (#47). It is *not supported* by the Shader Model 6 (``DXC.EXE``) or later [DXIL](https://github.com/Microsoft/DirectXShaderCompiler) compiler.

# NuGet
FX11 is also available on NuGet
* [Windows desktop apps using VS 2019/VS 2022](https://www.nuget.org/packages/fx11_desktop_2019/)

# vcpkg C++ Package Manager

Effects for Direct3D 11 has a vcpkg installation [port](https://github.com/microsoft/vcpkg/tree/master/ports/effects11) as well.

# Porting from D3DX
See [this post](https://aka.ms/Kfsdiu) for a complete listing of D3DX equivalents.

# Support

For questions, consider using [Stack Overflow](https://stackoverflow.com/questions/tagged/d3dx) with the *d3dx* tag.

# Contributing

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

# Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft trademarks or logos is subject to and must follow [Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general). Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship. Any use of third-party trademarks or logos are subject to those third-party's policies.

# Credits

The Effects library for Direct3D 9 (FX9) was the work of Loren McQuade with contributions from Relja Markovic.

The Effects library for Direct3D 10 (FX10) was the work of John Rapp and Kutta Srinivasan as a rewrite of the FX9 library with contributions from Anuj Gosalia, Kev Gee, Sam Glassenberg, Relja Markovic, and Ian McIntyre.

The Effects library for Direct3D 11 (FX11) is the work of Ian McIntyre based on FX10 with contributions from Michael Oneppo and Chuck Walbourn.