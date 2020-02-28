Here's the complete list of the DaisyJS options with their default values and definition.

**minSpeedX** - defines the minimum speed of the horizontal movement.

default: ```0.1```

**maxSpeedX** - defines the maximum speed of the horizontal movement.

default: ```0.7```

**minSpeedY** - defines the minimum speed of the vertical movement.

default: ```0.1```

**maxSpeedY** - defines the maximum speed of the vertical movement.

default: ```0.7```

**directionX** - defines the direction of the dots in horizontal movement. If you define ```center``` it means the dots will bounce off the edges of the canvas.

default: ```center```

values: ```center```, ```left```, ```right```

**directionY** - defines the direction of the dots in a vertical movement. If you define ```center``` it means the dots will bounce off the edges of the canvas.

default: ```center```

values: ```center```, ```up```, ```down```

***density*** - defines how many dots will be generated.

default: ```10000```

**dotColor** - defines the color of dots in the canvas, RGB/RGBA values are acceptable.

defaultL ```#666666```

**lineColor** - defines the color of the line in the group of dots in the canvas, RGB/RGBA values are acceptable.

default: ```#666666```

**particleRadius** - defines the dots radius in pixels.

default: ```7```

**lineWidth** - defines the thickness of the lines between to dots in pixels.

default: ```1```

**curvedLines** - defines if you want to curve the dot lines in the canvas, disabled by default.

default: ```false```

**proximity** - defines the distance of dots before they join, measure in pixels.

default: ```100```

**parallax** - defines the parallax effects, enabled by default.

default: ```true```

**parallaxMultiplier** - defines the extremeness of the parallax effect.

default: ```5```

**onInit** - a callback executed after Particleground initializes.

**onDestroy** - a callback executed after Particleground is destroyed.