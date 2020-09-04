Converting an SKN file to glTF is very simple with lol2gltf.

You can easily convert an SKN file to glTF using the `convert-simple-skin` command.

You will have to specify an input SKN with the `--simple-skin` argument and an output path with either `-o` or `--output-path`.

The output path needs to have either a `.gltf` or `.glb` extension. `.gltf` will write a JSON file alongside with a resource file which contains all the data. `.glb` will write a single binary file.

Example arguments:

`lol2gltf convert-simple-skin --simple-skin "aatrox.skn" -o "aatrox.glb"`