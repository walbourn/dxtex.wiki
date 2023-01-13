[![GitHub Release Date](https://img.shields.io/github/release-date/walbourn/dxtex?style=for-the-badge)](https://github.com/microsoft/DXUT/releases/latest) ![GitHub last commit](https://img.shields.io/github/last-commit/walbourn/dxtex?style=for-the-badge) ![Azure DevOps Win32](https://img.shields.io/azure-devops/build/mscodehub/514a36ae-ffa9-45c7-ad7b-e40d8c3f6ccf/2250?style=for-the-badge)

# DirectX Texture Tool

This repository contains source for the ``dxtex.exe`` tool that originally shipped in the legacy DirectX SDK.

This project has been cleaned up to build using the Windows SDK, and DOES NOT require the DirectX SDK to build. Projects for Visual Studio 2019 are provided.

* [DirectX SDK Tools Catalog](https://walbourn.github.io/directx-sdk-tools-catalog/)
* [Where is the DirectX SDK (2021 Edition)?](https://aka.ms/dxsdk)
* [The Zombie DirectX SDK](https://aka.ms/AA4gfea)

# Known Issues

This project is in development and currently represents the original state of the tool which supported all Direct3D 9 DDS formats. The original tool makes use of the Direct3D 9 "reference" device, so on Windows 10 or Windows 11 you must have the "Graphics Tools" Windows optional feature installed.

The tool currently lacks support for:

* "DX10" extension versions of DDS files which use ``DXGI_FORMAT``
* Direct3D 10 era block compression: BC4 (ATI1), BC5 (ATI2)
* Direct3D 11 era block compression: BC6, BC7

The image readers are currently using legacy D3DX9 #43 via the [NuGet](https://www.nuget.org/packages/Microsoft.DXSDK.D3DX) package, so have a number of known issues.

> All of these issues are being addressed by updating this tool to make use of [DirectXTex](https://github.com/microsoft/DirectXTex) instead of legacy D3DX9.

# Background

The ``dxtex.exe`` tool dates back to DirectX 7 SDK, and shipped up through the legacy DirectX SDK (June 2010) release.

See [Microsoft Docs](https://docs.microsoft.com/en-us/windows/win32/directx-sdk--august-2009-)

# Credits

This tool dates back to the DirectX 7 era, so a list of who contributed to this tool is lost to the mists of time.
