# <img src="icon.png" width="32" /> Maui.PDFView — PDF Viewer for .NET MAUI

**A free, open-source PDF viewer for .NET MAUI on Android, iOS, macOS (Mac Catalyst) and Windows.**

Embed PDF documents directly in your mobile and desktop apps with a shared XAML control. Display invoices, reports, manuals and other PDF files with zoom, page navigation and customizable page appearance.

Maui.PDFView uses native platform PDF APIs: Android's `PdfRenderer`, Apple's PDFKit on iOS and Mac Catalyst, and `Windows.Data.Pdf` on Windows. No WebView or JavaScript PDF viewer is required.

[![NuGet](https://img.shields.io/nuget/v/Vitvov.Maui.PDFView?style=for-the-badge)](https://www.nuget.org/packages/Vitvov.Maui.PDFView)
[![NuGet Downloads](https://img.shields.io/nuget/dt/Vitvov.Maui.PDFView?style=for-the-badge)](https://www.nuget.org/packages/Vitvov.Maui.PDFView)
[![License: MIT](https://img.shields.io/github/license/vitalii-vov/Maui.PDFView?style=for-the-badge)](LICENSE.txt)

![last commit](https://img.shields.io/github/last-commit/vitalii-vov/Maui.PDFView?style=for-the-badge)

[Features](#features) · [Installation](#installation) · [Usage](#usage) · [Personalization](#personalization) · [Sample app](Example)

## Features

- **Mobile and desktop support** — use the same `PdfView` API on Android, iOS, macOS via Mac Catalyst, and Windows.
- **Multiple PDF sources** — display local files, or use the included helper classes to prepare PDFs from URLs, embedded resources and byte arrays.
- **Zoom control** — let users zoom into documents and configure the maximum zoom with `MaxZoom`.
- **Page navigation and MVVM bindings** — navigate with the two-way `PageIndex` property and track page changes through `PageChangedCommand`.
- **Vertical or horizontal scrolling** — choose the document orientation with `IsHorizontal`.
- **Customizable page appearance** — configure page margins, shadows and cropping with `PageAppearance`.
- **MIT licensed** — use the library in personal and commercial projects.

The viewer's `Uri` property accepts a **local file path**. For URLs, embedded resources and byte arrays, call the appropriate helper's `GetFilePathAsync()` method first; see [PDF source helpers](#helper-classes-implementing-ipdfsource).

## Supported platforms and .NET versions

| Platform  | Android | iOS | macOS | Windows |
| :-------- | :-----  | :-- |:------| :------ |
| Supported | ✅      | ✅   | ✅     | ✅      |

| .NET 9 | .NET 10 |
|:-------|:--------|
| 1.7.3  | 1.8.0+  |

https://github.com/vitalii-vov/Maui.PDFView/assets/71486507/4977ede8-c8db-454f-930d-ba2ec704f16d


&nbsp;<br>
## Installation

Using the .NET CLI:

```sh
dotnet add package Vitvov.Maui.PDFView
```

Or the NuGet Package Manager Console:

```powershell
Install-Package Vitvov.Maui.PDFView
```

&nbsp;<br>
## Usage
Add `.UseMauiPdfView()` to MauiProgram
```C#
using Maui.PDFView;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder
            .UseMauiApp<App>()
            .UseMauiPdfView();   // <- Write this

        return builder.Build();
    }
}
```

&nbsp;<br>
Add `PdfView` to XAML
```xaml
<ContentPage
    x:Class="Example.Business.UI.Pages.MainPage"
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:pdf="clr-namespace:Maui.PDFView;assembly=Maui.PDFView">

    <!--
    IsHorizontal — display PDF horizontally
    Uri — path to the file on the device
    MaxZoom — max zoom level
    PageIndex — set the current page by index
    PageChangedCommand — event of changing the current page
    -->
    <pdf:PdfView
        IsHorizontal="{Binding IsHorizontal}"
        Uri="{Binding PdfSource}"
        MaxZoom="4"
        PageIndex="{Binding PageIndex}"
        PageChangedCommand="{Binding PageChangedCommand}">
    </pdf:PdfView>

</ContentPage>
```

&nbsp;<br>
Set `PdfSource` in ViewModel
```C#
internal partial class MainPageViewModel : ObservableObject
{
    [ObservableProperty] private string? _pdfSource;

    [RelayCommand] private void ChangeUri()
    {
        try 
        {
            //  See the example project to understand how to work with paths.
            PdfSource = "/path/to/file.pdf";

            //  You can set the Uri property to null to clear the component.
            //PdfSource = null;
        }
        catch(Exception ex)
        {
             // handle exceptions
        }
    }
}
```

&nbsp;<br>
## Personalization
You can customize the way pages are displayed by modifying the `PageAppearance` property in the `PdfView` component.
```xaml
<pdf:PdfView Uri="{Binding PdfSource}">

    <!--
    Margin — Adds indents around pages
    ShadowEnabled — Adds a shadow to each page
    Crop — crops out the part around the page
    -->
    <pdf:PdfView.PageAppearance>
        <pdf:PageAppearance 
            Margin="16,8" 
            ShadowEnabled="True"
            Crop="64,32"/>
    </pdf:PdfView.PageAppearance>

</pdf:PdfView>
```

&nbsp;<br>
## Helper classes implementing `IPdfSource`
The `PdfView` component works **only with file paths**. This is because the native platform components primarily operate with file paths, and handling different PDF data sources directly inside the component would significantly complicate the code.

Therefore, you must always provide a **file path** regardless of the form your PDF data takes—whether it’s a byte array, a stream, an asset, or a URL.

To simplify working with these data sources, the component includes helper classes that implement the `IPdfSource` interface:

- `AssetPdfSource`
- `ByteArrayPdfSource`
- `FilePdfSource`
- `HttpPdfSource`

Example of using PdfSource
```C#
[RelayCommand] private async Task UploadUri()
{      
    var source = new HttpPdfSource("https://www.adobe.com/support/products/enterprise/knowledgecenter/media/c4611_sample_explain.pdf");
    PdfSource = await source.GetFilePathAsync();
}

[RelayCommand] private async Task UploadAsset()
{
    var source = new AssetPdfSource("Example.Resources.PDF.pdf2.pdf");
    PdfSource = await source.GetFilePathAsync();
}
```

You can also create your own implementation of the `IPdfSource` interface to address your specific needs.
