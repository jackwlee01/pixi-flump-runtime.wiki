### package pixi.flump

### extends pixi.core.display.Container

#### Constructor

~~~
new (symbolId:String, ?resourceId:String)
~~~

####Variables

animationSpeed:Float = 1.0

currentFrame:Int

independantControl:Bool

independantTimeline:Bool

labels:Iterator<Label>

loop:Bool

player:MoviePlayer

playing:Bool

symbolId:String

totalFrames:Int

onComplete:Void ‑> Void


### Methods

getChildDisplayObject (layerId:String, keyframeIndex:UInt = 0):DisplayObject

getChildMovie (layerId:String, keyframeIndex:UInt = 0):Movie

getLabelFrame (label:String):UInt

getLayer (layerId:String):Container

goto (frameNumber:Int):Void

gotoAndPlay (frameNumber:Int):Void

gotoAndPlayAtLabel (frameLabel:String):Void

gotoAndStop (frameNumber:Int):Void

gotoAndStopAtLabel (frameLabel:String):Void

gotoLabel (frameLabel:String):Void

hasLabel (label:String):Bool

play ():Void

stop ():Void