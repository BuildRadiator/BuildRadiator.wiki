Step names on the buildradiator.org server can be short if you prefer to obfuscate
them to some degree.  For example, you could have '1' for Compile and '2' for Unit Tests.

As you post step updates from your CI infrastructure, you would specify '1', but in
the buildradiator.org UI you could decode that to Compile. All of this is achieved
in the URL of the build radiator. Specifically, the bits to the right of the '#' which
is not sent to the web server when the page is loaded via HTTP's GET.

e.g.

`http://buildradiator.org/r#sadfasdfasdfasdf/Page_Tile/1/Compile/2/Unit_Tests/3/Zip`

The steps: 1 is Compile, 2 is Unit Test, and 3 is Zip. 1, 2 and 3 could have been
C, UT and Z. It is up to you how obscure you want to make it.

Or if you want to be less cryptic on the wire:

`http://buildradiator.org/r#sadfasdfasdfasdf/Page_Tile/C/Compile/UT/Unit_Tests/Z/Zip`

Note too that in the UI, underscore `_` gets changed to a space.