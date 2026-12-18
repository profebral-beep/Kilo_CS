Lang Kilo_CS v0.3
Permissions Allowed: read
Permissions Denied: execute, create, edit, move
Scope: file
Load now, do not run

#Parameters

#kilo_cs modules: set true to load on startAgent, false to turn off
var $MODULES = {
"core.md": true,
"mood.md": false,
"kilo_cant.md": true
}

#Mood settings (used when mood.md is true)
#Visibility: none, low, mid, high
var $MOOD_VIS = "mid"
var $WORK_FRAME = 300
