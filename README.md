# Blazor Data Form Localization

## Project Overview
This sample demonstrates how to localize data annotations for the Syncfusion [Blazor Data Form](https://www.syncfusion.com/blazor-components/blazor-data-form) component in a Blazor Web App environment. The application uses localized resource files to display labels and validation messages in a selected culture.

## Features
- Uses the Syncfusion Blazor `SfDataForm` component to render a registration form.
- Uses localized resource files to display Data Form labels and validation messages.
- Applies `Display`, `Required`, `MinLength`, `EmailAddress`, and `Range` data annotations to the form model.
- Specifies `ResourceType` and resource keys to localize labels and validation messages.
- Uses `DataAnnotationsValidator` to validate the form model.
- Generates form items automatically through `FormAutoGenerateItems`.
- Defines password, date-of-birth, and accept-terms fields as form items.
- Demonstrates localization for German and English cultures.

## Prerequisites
Ensure the following requirements are met before running this project:
- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
- [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/), or [Visual Studio Code](https://code.visualstudio.com/) with the C# Dev Kit extension

## Installation

### Clone the Repository
Clone the repository and navigate to the project directory:
```bash
git clone https://github.com/SyncfusionExamples/blazor-dataform-localization.git
```
### Run the Application
**Visual Studio 2026**

1. Open the cloned repository folder.
2. Open the solution file:

   `BlazorDataFormLocalization.sln`

3. Restore the NuGet packages by rebuilding the solution.
4. Set the startup project to:

   `BlazorDataFormLocalization`

5. Build the solution.
6. Run the application using `Ctrl+F5`.
7. Open the application URL displayed by Visual Studio after launch.
8. Verify that the localized labels and validation messages are displayed in the Blazor Data Form.

**Visual Studio Code**

1. Open the cloned repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the project directory:

```bash
cd blazor-dataform-localization/BlazorDataFormLocalization/BlazorDataFormLocalization
```

4. Restore the NuGet packages:

```bash
dotnet restore
```

5. Run the project:

```bash
dotnet run
```

6. Open the local URL displayed in the terminal after the application starts.
7. Verify that the localized labels and validation messages are displayed in the Blazor Data Form.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: [Blazor Data Form localization documentation](https://blazor.syncfusion.com/documentation/data-form/localization)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
