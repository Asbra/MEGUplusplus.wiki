# engine/default_pc.cfg

## File explanation

`map = m_rhapsody_shell`\
The default level to launch into, for a list of level names see `Levels` folder or [List of Levels](wiki/Game-command-line#list-of-levels)

`language = os`\
Game language

`res = 1440x900`\
Game resolution

`fullscreen = 1`\
Set to `0` to run in windowed mode

`minwarn = 1`\
Log level

`playlicensemovie = 1`

`resmgrload = allassets.pak`


### Skip intro/logo videos and loading screen video
Add this to the bottom of your `engine/default_pc.cfg`
```
playlicensemovie = 0
allowgameskipmovie = 1
allowskipmovie = 1
## Disables the Loading.. screen
disablemovie = 1
```

### Specify black book pieces
This is mostly useful for when launching directly into a level\
As a side note, with this you can bring more pieces than the default 4.

The values you set must correspond to texture names found in `\engine\textures\tag_art`

Example:
```
## Aerosol Pieces for your Black Book
graff1				= AM_TraneM03_06
graff2				= AM_TraneM04_01
graff3				= AT_TraneM03_02
graff4				= AT_TraneM05_14
graff5				= AT_TraneM02_03
graff6				= AT_TraneM02_01
graff7				= AW_TraneM06_01
graff8				= AW_TraneM06_13

## Freeform Pieces for your Black Book
FreeformAerosol1	= FF_AerosolM02_15
FreeformAerosol2	= FF_AerosolM01_11
FreeformAerosol3	= FF_AerosolM07_31
FreeformAerosol4	= FF_AerosolM06_26
FreeformAerosol5	= FF_AerosolM07_30
FreeformAerosol6	= FF_AerosolM01_06
FreeformAerosol7	= FF_AerosolM07_33
FreeformAerosol8	= FF_AerosolM07_34
FreeformAerosol9	= FF_AerosolM08_38
FreeformAerosol10	= FF_AerosolM08_41
FreeformAerosol11	= FF_AerosolM10_46
FreeformAerosol12	= FF_AerosolM10_49
FreeformAerosol13	= FF_AerosolM11_56
FreeformAerosol14	= FF_AerosolM11_59
FreeformAerosol15	= FF_AerosolM01_12

# Marker tags
FreeformMarker1		= FF_MarkerM11_01
FreeformMarker2		= FF_MarkerM01_06
FreeformMarker3		= FF_MarkerM03_15
FreeformMarker4		= FF_MarkerM09_01
FreeformMarker5		= FF_MarkerM08_28
FreeformMarker6		= FF_MarkerM09_02

# Posters
FreeformPoster1		= FF_PosterB04_02
FreeformPoster2		= FF_PosterB06_01
FreeformPoster3		= FF_PosterB06_02
FreeformPoster4		= FF_PosterB06_03
FreeformPoster5		= FF_PosterM05_05
FreeformPoster6		= FF_PosterM07_01
FreeformPoster7		= FF_PosterM07_08
FreeformPoster8		= FF_PosterM10_01
FreeformPoster9		= FF_PosterM11_28

# Stickers
FreeformSticker1	= FF_StickerM03_20
FreeformSticker2	= FF_StickerM10_35
FreeformSticker3	= FF_StickerM10_33
FreeformSticker4	= FF_StickerM08_26
FreeformSticker5	= FF_StickerM04_23
FreeformSticker6	= FF_StickerM03_20
```