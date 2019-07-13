### Constructor
* newBox(title.s,*color,x,y)
    * title -> String -> Title
    * color -> [Instance of Colors](https://github.com/microdevweb/VISUAL_BOARD/wiki/Colors)
    * x -> Integer -> position X
    * y -> Integer -> position Y
### Destructor
* free()
### Getters
* getColors() return -> [Instance of Colors](https://github.com/microdevweb/VISUAL_BOARD/wiki/Colors)
* getPosX() return -> Integer -> position X
* getPosY() return -> Integer -> position X
* getWidht() return -> Integer -> width
* getHeight() return -> Integer -> height
* getSelectedColor() return -> Integer -> color used when it's selected
* getData() return -> your personal data (Integer or Pointer)
* getTitle() return -> [Instance of Title](https://github.com/microdevweb/VISUAL_BOARD/wiki/Title)
* getLeftIcon() return -> [Instance of Icon](https://github.com/microdevweb/VISUAL_BOARD/wiki/Icon)
* getRightIcon() return -> [Instance of Icon](https://github.com/microdevweb/VISUAL_BOARD/wiki/Icon)
* getMargins() return -> [Instance of Margins](https://github.com/microdevweb/VISUAL_BOARD/wiki/Margins)
### Setters
* setPosX(x)
    * x -> Integer -> position x
* setPosY(y)
    * y -> Integer -> position y
* setSelectedColor(color)
    * color -> Integer -> color with alpha
* setData(myData)
    * myData -> Integer -> data as you want
* setLeftIcon(icon)
    * icon -> [Instance of Icon](https://github.com/microdevweb/VISUAL_BOARD/wiki/Icon)
* setRightIcon(icon)
    * icon -> [Instance of Icon](https://github.com/microdevweb/VISUAL_BOARD/wiki/Icon)
### Public methods
* addLeftContent(content)
    * instance of Content child
* addRightContent(content)
    * instance of Content child