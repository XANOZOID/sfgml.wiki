# Welcome to the unofficial SFGML wiki!



# Sample hxml for Version 2.3


```hxml
-debug 

# when targeting 2.3 you can point your source to *any* gml file instead of yyp extension.
# For gm 2.3  you also need to define sfgml_version to at least 2.3, and sfgml-next as usual.

-D sfgml-next
-D sfgml_version=2.3 

-lib sfhx 
-lib sfgml 

-cp src
-main Main

# notice the extension of hx_out.gml._  
# the underscore prevents Haxe from stealing the file from GameMaker
-js C:\Users\...\Documents\GameMakerStudio2\HaxeTest\scripts\hx_out\hx_out.gml._

# assets work for version 2.3 as usual.
-D sfgml-assets-path=C:\Users\...\Documents\GameMakerStudio2\HaxeTest23\HaxeTest23.yyp
```