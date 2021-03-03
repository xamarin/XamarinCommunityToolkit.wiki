This page is mostly for maintainers, because I am sure to forget some of this over time :D

# Generate API docs
1. Clone the latest and greatest of the current stable release
2. Run `msbuild Xamarin.CommunityToolkit.All.sln /t:restore,build,MDocUpdateDocs /p:GenerateApiDocs=true /p:Configuration=Release`. This builds both the Toolkit and Markup projects, pulls together all the references and Toolkit/Markup assemblies in `{repo root}/docs` and starts generating all the documentation XML files in `{repo root}/docs/en`
3. Copy all the XML files to `xamarin-community-toolkit-api-docs/xml` of [this repo](https://github.com/MicrosoftDocs/xamarin-community-toolkit-api-docs/) and make sure `xml/_filter.xml` and `xml/PackageInformation` (folder) stay in the same place, the rest of the files can be deleted to make sure everything is fully refreshed if needed
4. Update the version number of the Toolkit in the `xml/PackageInformation/xamarin-community-toolkit-sdk.json` file
5. Put the result in a branch and open a PR on the [repo](https://github.com/MicrosoftDocs/xamarin-community-toolkit-api-docs/)