This expands upon [Converting a Simple Skin (SKN) to glTF](https://github.com/Crauzer/lol2gltf/wiki/Converting-a-Simple-Skin-(SKN)-to-glTF).

To bundle textures into the glTF file you can use both the `convert-simple-skin` and `convert-skinned-model` commands.

You will need to pass material names to which you want to assign a texture using the `--material-names` parameter.

You will also need to specify the textures to use for the materials using the `--texture-paths` parameter;

**[How to dump info about SKN and get material names](https://github.com/Crauzer/lol2gltf/wiki/Dumping-info-about-a-Simple-Skin-(SKN))**

Example usage:

`lol2gltf convert-simple-skin --simple-skin "aatrox.skn" -o "aatrox.glb" --material-names Body Wings Sword --texture-paths "aatrox_base_tx_cm.dds" "aatrox_wings_tx_cm.dds" "aatrox_base_sword_tx_cm.dds"`

This will assign the textures to the material as such:

Body - `aatrox_base_tx_cm.dds`

Wings - `aatrox_wings_tx_cm.dds`

Sword - `aatrox_base_sword_tx_cm.dds`

