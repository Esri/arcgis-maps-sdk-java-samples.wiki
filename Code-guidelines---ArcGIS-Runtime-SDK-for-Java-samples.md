The Java samples follow the [Runtime code guidelines](https://devtopia.esri.com/runtime/java-common-api/wiki/Java-and-Android-code-guidelines), which elaborate on class structure, imports, variable naming, annotations, etc.
This guide provides additional sample-specific guidelines for contributing to the samples repository.

## Variables and arguments

* If only used once, arguments should be used in-place, and not be saved to variables beforehand. i.e.:

  `
  TileCache sanFranciscoTileCache = new TileCache("samples-data/sanfrancisco/SanFrancisco.tpk");
  `

  as opposed to:

  ~~`String url = "samples-data/sanfrancisco/SanFrancisco.tpk";`~~

  ~~`TileCache sanFranciscoTileCache = new TileCache(url);`~~

## Try/catch blocks & alerts

* Alerts for end-users should generally not include the contents of the exception.

* Alerts should generally be displayed with `new Alert(Alert.AlertType.ERROR, "Alert message").show();`.

## User interfaces

* The default position for user interfaces should be the top left corner, with 10px indentation from the window margin:

  `StackPane.setAlignment(userInterface, Pos.TOP_LEFT);`

  `StackPane.setMargin(userInterface, new Insets(10, 0, 0, 10));`

* For code simplicity, do not include a 'reset' button on samples that only demonstrate a single procedure (e.g. solving a route). They should be a 'single use' sample, meaning once the results are displayed they cannot be reset (only through restarting the sample).

## Screenshots

Screenshots should be in .png format, with dimensions of 800x400 px.

## READMEs

* Readme files should be written in HTML. This is to allow the sample viewer to parse and display the readmes.

* Second-order lists in the readmes should be formatted as unordered lists `<ul>`, as there is an [issue with displaying nested ordered lists](https://github.com/Esri/arcgis-runtime-samples-java/pull/303)
