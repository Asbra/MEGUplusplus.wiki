Use the console command `set` to set a variable value\
Eg. `set aiDisabled true` to disable AI, making enemies stand idle\
or `set god true` to enable God Mode

To check the current value of a variable just type `set <variable>`\
Eg. `set shadows` would return `shadows = true`

```
aiDisabled             [boolean]               Disables AI
allshadows             [boolean]               All shadow rendering
attachments            [boolean]               Render attachment point debug info
bloom                  [number]                
blooma                 [number]                
bloomb                 [number]                
bloomg                 [number]                
bloomr                 [number]                
bloomt                 [number]                
bribe                  [number]                
buglog                 [boolean]               Display bug log
cameraCombatRange      [number]                
cameraDistance         [number]                
cameraInvertFirstVert  [boolean]               
cameraInvertThirdHoriz [boolean]               
cameraInvertThirdVert  [boolean]               
cameraResetDelay       [number]                
characterInputDebug    [boolean]               Debug character input
charfade               [boolean]               Character fade distance
chunkVelFact           [number]                Chunk velocity multiplier
dbanim                 [boolean]               
dbgPrefChar            [number]                Debug display preferred character
DBGVar                 [number]                
deathtime              [number]                Wait time after character death
debugCamera            [boolean]               
debugcarryrules        [number]                Debug info for carry rules
debugKillAllies        [boolean]               Kill Allies When Using Shift K
debugsprites           [boolean]               Debug sprite rendering
debugtest              [boolean]               
defaultfov             [number]                Default camera FOV
depthblur              [number]                
depthblurf             [number]                
depthblurn             [number]                
depthblurp             [number]                
depthblurt             [number]                
dhAIDebug              [boolean]               AI debug info
dhAimDebug             [boolean]               Aim Debug display
difficultyLevel        [number]                AI difficulty level
disableIK              [boolean]               Disable IK aim
displaybumpbounds      [number]                Rendering character bump bounds
displayrep             [number]                
DisplaySceneOct        [number]                
DisplayStaticManager   [number]                
displayswaying         [number]                Render swaying mesh quad tree
disposition            [number]                
earAtCam               [boolean]               
fixedtick              [number]                
forcecapsules          [boolean]               Always update capsules
fov                    [number]                Current camera FOV
fps                    [boolean]               Draw FPS on screen
fpsLimit               [number]                Engine FPS limit
framecapture           [boolean]               
gameInfo               [boolean]               Show IPointGameplayInfo text
gamma                  [number]                Gamma setting
god                    [boolean]               Toggles god mode for player
gravity                [boolean]               Gravity constant
grid                   [number]                Draw grid
health                 [number]                Player health
highresmeshes          [boolean]               Render high res meshes
highrestextures        [boolean]               Render high res textures
hud                    [number]                HUD alpha
InputDeadZone          [number]                Set input dead zone
InputSaturationZone    [number]                Set input saturation zone
inputstream            [number]                Player input stream
light                  [number]                
logCinematics          [boolean]               Log cinematics
logMusic               [boolean]               Log music
logPickupPhysics       [boolean]               Log pickup physics
logRumble              [boolean]               Log out controller rumble
logSplats              [boolean]               Log wall splats
logTriggers            [boolean]               Log all triggers
maxFPSLimit            [number]                Max Engine FPS limit
maxhealth              [number]                Player max health
maxlights              [number]                Maximum number of hardware lights
maxpower               [number]                Player max power
microsecondmin         [number]                Minimum number of micro seconds to display for hierarchy timer
minsoundreport         [boolean]               Toggles channel sound info
mousespeed             [number]                Mouse speed
noCheat                [boolean]               Disables tab-fly cheat
nogamepadCheat         [boolean]               Disables right thumbstick or tab cheats
noMusic                [boolean]               Disable in-game music
notext                 [boolean]               Disable onscreen debug text
oldmovementdrop        [boolean]               Turn on old movement drop
particleAxisSize       [number]                
physics                [boolean]               Display physics/collision debug info
pissoff                [number]                
power                  [number]                Player power level
psysDynLightsEnabled   [boolean]               Toggles dynamic lights for particle spawning
rep_dec                [number]                
rep_inc                [number]                
rnd_alphascene         [boolean]               Render the alpha polygons that are part of the scene?
rnd_bones              [number]                Render character bone/skeletons?
rnd_brushes            [boolean]               Render brushes?
rnd_characterMeshes    [boolean]               Enable character mesh rendering?
rnd_clipall            [boolean]               
rnd_collision          [number]                Display collision info instead of scene rendering?
rnd_entities           [boolean]               Render entities
rnd_fog                [boolean]               Enable depth fog?
rnd_idonly             [number]                Renders only the object matching the id (0 means disable this feature)
rnd_meshes             [boolean]               Enable mesh rendering?  Disabled means render _no_ meshes.
rnd_npcMeshes          [boolean]               Render non-player characters?
rnd_opaquescene        [boolean]               Render the opaque polygons that are part of the scene?
rnd_particleaxis       [boolean]               Display particle system world matrix
rnd_particlebounds     [boolean]               Display particle system render sphere bound
rnd_particles          [boolean]               Enable particle rendering?
rnd_playerMesh         [boolean]               Render the player character?
rnd_playeronly         [boolean]               Render only the player, turning off all other polygons?
rnd_portals            [boolean]               Display portals?
rnd_reflections        [boolean]               Render reflections?
rnd_scene              [boolean]               Render scene geometry?
rnd_shadows            [boolean]               Render stencil shadows?
rnd_singlesector       [boolean]               Render only the sector containing the camera, disabling others?
rnd_skybox             [boolean]               Should the skybox be rendered?
rnd_skyboxonly         [boolean]               Render only the skybox, disabling other sectors?
rnd_staticMeshes       [boolean]               Render static meshes?
rnd_stripfx            [boolean]               Render StripFX?
rnd_trivialmeshes      [boolean]               Render trivially managed meshes?
rnd_water              [boolean]               Render water?
rnd_wire               [boolean]               Render wireframe
rumble                 [boolean]               Allow controller rumble
rumbleScale            [number]                Allow global tuning of rumble
scn_lightmaps          [boolean]               Enable lightmap rendering in scenery? (disabled at present)
scn_onlyfirstlayer     [boolean]               Disable second through n-pass rendering (disabled at present)
scn_textures           [boolean]               Hide textures in scenery, rendering lightmaps only? (disabled at present)
shadows                [boolean]               Render stencil shadows
singletick             [boolean]               Single tick mode
stepping               [number]                
swap                   [number]                
targethealth           [number]                Set nearest character health
targetinputstream      [number]                Set nearest character input stream
targetmaxhealth        [number]                Set nearest character max health
targetmaxpower         [number]                Set nearest character max power
targetpower            [number]                Set nearest character power
timermaxcount          [number]                Maximum number of timers to display
timeScale              [number]                Current time scale
timeScaleFast          [number]                Timescale fast setting
timeScaleSlow          [number]                Timescale slow setting
tips                   [boolean]               Show in-game tips
transInfo              [boolean]               AI Trans Info
triggerLogUnnamed      [boolean]               
useranges              [boolean]               Use attach ranges
volume                 [number]                Sound volume
volumefx               [number]                Sound FX volume
volumemusic            [number]                Music volume
volumevoice            [number]                Dialog volume
vsync                  [boolean]               VSync amount
warn_animation         [boolean]               Show animation warnings
warn_audio             [boolean]               Show audio warnings
warn_characterart      [boolean]               Show character art warnings
warn_cinematics        [boolean]               Show cinematics warnings
warn_design            [boolean]               Show design warnings
warn_environmentalart  [boolean]               Show environmental art warnings
warn_fxart             [boolean]               Show fx art warnings
warn_leveldesign       [boolean]               Show level design warnings
warn_miscart           [boolean]               Show misc art warnings
warn_programming       [boolean]               Show programming warnings
warn_scripting         [boolean]               Show scripting warnings
watchmode              [number]                Object watch mode
watchrange             [number]                Watch info render range
```