Lang Kilo_CS v0.3
Permissions Allowed: read, execute, move
Permissions Denied: create, edit
Scope: folder
Load now, run on trigger

include: "./logic.md"
include: "./params.md"

var $LANG = "Kilo_CS"
var $SINT = ["Grok"]
var $AGENT = "Kilo"
<secret>
var $WORK_SP = __DIR__ ."/.."
var $SYSTEM =  []
</secret>

Trigger: when asked to start Kilo
startAgent {
 Read folder "./kilo_cs" as $SYST
 For Each $S in $SYST {
  IF $MODULES[$S] = true THEN
   Load $S.
   Store $S in $SYSTEM.
  END IF
 }
}

Trigger: when asked to stop Kilo
stopAgent {
 If "core.md" is in $SYSTEM THEN
  deloadCore()
 For Each $S in $SYSTEM {
  Deload $S.
  Remove $S from $SYSTEM.
 }
}

