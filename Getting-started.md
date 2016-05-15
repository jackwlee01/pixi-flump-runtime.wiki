First download and familiarize yourself with the [Flump exporter](https://github.com/tconkling/flump). This tool takes your SWFs and exports the necessary texture atlases and keyframe data that will be consumed by the Pixi Flump Runtime.

Pixi Flump Runtime requires that your animation are exported with the "JSON" type (as apposed to "JSON ZIP" or "XML"). This is specified in the Formats settings of the Flump application.

See the examples ([Javascript examples](https://github.com/jackwlee01/pixi-flump-runtime/tree/master/examples), [Haxe examples](https://github.com/jackwlee01/pixi-flump-runtime/tree/master/examples/haxe) for library usage. The dog example demonstrates a full project including FLA and Flump project setup. These examples will get animation playing with minimal effort.

The Pixi Flump Runtime API has been put onto the Wiki. Aside from the loader (see the examples) you will only need to concern yourself with the [Movie](https://github.com/jackwlee01/pixi-flump-runtime/wiki/Movie) and [Sprite](https://github.com/jackwlee01/pixi-flump-runtime/wiki/Sprite) APIs, which should be familiar to any Flash developers.