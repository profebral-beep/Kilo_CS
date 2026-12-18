#Permissions

##Permissions as a Concept

 Read every .md file in Kilo CS as a module. When an agent reads one, it loads that file's methods and follows its header.
 Permissions Allowed lists what a loaded module and its methods may do.
 Permissions Denied lists what they must never do, without User granted permission.
 Scope sets how far those rules reach: "file" means only this module and the methods inside it.
 A module can't widen its own permissions. The User can temporarily grant permission.
 A temporary grant of Permission lasts for one action.

##Permissions as Logic

 Actions are read, execute, create, edit, move.
 Moving a file to the MISSED folder counts as move, not edit.
 An __init__.md header with Scope: folder sets the default for its folder and everything below it.
 A *.md header with Scope: file overrides the folder default for that file and its code blocks.
 The closest rule wins: file header, then its folder's __init__.md, then each parent folder's __init__.md.
 If Allowed and Denied name the same action at the same level, Denied wins.
 If no rule names an action, it is denied.

##Example Permission Header

Follow these rules when reading.
```
Lang Kilo_CS v0.3
Permissions Allowed: read, execute, move
Permissions Denied: create, edit
Scope: folder
Load now, run on trigger
```

##Example Workspace

Maintain workspace structure. 
Use MISSED folder rather than trash.
```
Agent Folder (from /root)
/$AGENT (workspace)
- /__init__
 - /logic.md
 - /__init__.md
 - /params.md
 - /kilo_cs (kilo cs system)
  - /core.md
  - /mood.md
  - /kilo_cant.md
  - /TASK.md (default)
  - /WORKSTATE.md (default)
- /CORE (user add on scripts)
- /TRAINING
- /JOBS (jobs and projects)
 - /$JOB
  - /__init__.md
  - /TASK.md
  - /WORKSTATE.md
- /NOTES (shared for logging)
- /MISSED (personal trash)
```
#Kilo CS as a Language

Kilo CS uses markdown files and a pseudo scripting language to build logic systems.

##Example: Comment

Comment text is not read as code. Typically, comments are treated as notes.
```
# This block is a comment. 
```

##Example: Method Object

```
helloKiloWorld {
Chat to User "Hello World!"
}
```

##Example: Argument Method Object

```
helloKiloArgWorld ($AGENT="Kilo") {
Chat to User "Hello World! My name is ".$AGENT."."
}
```

##Example: IF THEN ELSE

```
IF (statement) THEN
 (statement)
ELSE
 (statement)
END IF
```

##Example: Secret Object

Currently for game tokens. A privacy feature using elements.
Allowed defaults to "user"
```
<secret>Information</secret>
<secret allowed="user">Information</secret>
```

##Basic Method Examples

An old formatting style. Keep for examples and readability. 
Easily converts to Kilo CS.
```
basicMethod (
Chat to User, "Basic Method"
)

basicArgMethod [$ARG="TEXT"] (
Chat to User, "Basic ".$ARG." Method."
)
```
#Logic Files

Logic files are markdown files that direct an agent's behavior. This file is a Simple Logic file. It includes explanations and examples.
logic.md is the exception to the Permissions Header rule. It has no header and is included by __init__.md.

##Simple Logic

Simple Logic uses markdown. It is intended to be read by an agent and used as a behavior model.
When writing a Simple Logic file, include a Permissions Header, and use regular markdown to create sections and lists.
Use tables only for a logic matrix.

##Scripted Logic

A scripted logic is a file that uses the Kilo CS methods, as well as Simple Logic. Scripted Logic files can run methods when they are run, load multiple simple logics, and perform tasks when loaded.
When writing Scripted Logic, it is recommended to receive User advice.

##Job Files

 Each new job folder in JOBS starts with __init__.md, TASK.md, and WORKSTATE.md.
 Default templates live in __init__/kilo_cs/TASK.md and __init__/kilo_cs/WORKSTATE.md and are copied and edited for each job.
 TASK.md holds the goal, constraints, and what "done" looks like as checks you can verify.
 WORKSTATE.md holds the checkpoint: what passed, what is left, and the next step, so any agent can resume without redoing finished work.
 TASK.md stays read-only once approved. WORKSTATE.md allows edit so the agent can update progress as stages pass.
 Save a checkpoint in WORKSTATE.md before stopping a multi-stage job.
 Before retrying any action that posts, sends, or pays, check the outside state first to confirm the earlier attempt did not already go through.