# LineageAI Example Reference

Every Blueprint of the example (*Plugins → LineageAI Content → Example*): what it is for, its settings, components, functions and events, and the comments in its graphs, which explain each step. The same descriptions appear as tooltips in the editor.

- **Comment colours in the graphs:** blue = the part uses LineageAI nodes (the comment names them); white = the example's own logic; orange = a hook for your own logic.
- **How the parts work together** and how to build them yourself: the [Tutorial](Tutorial.md). The plugin's nodes: the [API Reference](ApiReference.md).

## How the example fits together

```
L_LineageExample (map)
├─ World Settings: GameMode Override = BP_LineageExampleGameMode (default pawn BP_LineageExamplePlayer)
├─ 8 × BP_LineageLocation (6 homes, Market Square, Leisure/tavern) ── place markers, linked to DA_GreekVillageWorld
├─ BP_PopulationSpawner ── spawns BP_LineageNPC at the homes
├─ BP_LineageDayNight ── sun, moon and lamps from the plugin's clock
└─ NavMeshBoundsVolume ── the walkable area for the NPCs

BP_LineageExampleGameMode
├─ BeginPlay: Start Backend (model) + start screen (WBP_ExampleHelp)
├─ Continue / New world → Load Simulation Async / Start New Simulation (Overrides)
├─ world + model ready → BP_PopulationSpawner.SpawnVillage, clock timer (Advance Clock every second)
└─ keys from the player: SkipYear (Advance Time Async), AdvanceClockWithLoading, options, messages

BP_LineageNPC (LineageAI Character Component, InteractionSphere, PortraitCamera)
├─ AIC_LineageNPC → BT_LineageNPC (BB_LineageNPC): Request LLM Goal → Move To → Arrive At Goal → Wait
└─ StartChat (player presses E) → WBP_SubtitleChat → Prepare Conversation, Request Chat with Character, Archive and Clear Conversation
```

---

## BP_LineageExampleGameMode

`/LineageAI/Example/Core/BP_LineageExampleGameMode` · *The game mode: the example's control centre.*

It starts the AI model, shows the start screen, creates or loads the world, spawns the NPCs once both the world and the model are ready, runs the clock (one game minute per real second), and shows every result in the message panel. Select it in **World Settings → GameMode Override**.

**Parent class:** GameModeBase

**Settings** (instance editable; select the actor in the level, or open the Blueprint's Class Defaults):

| Variable | Type | Default | Description |
|---|---|---|---|
| WorldData | Lineage AI World Data Asset | DA_GreekVillageWorld | The World Data Asset the example creates and loads its world from: names, traits, places and simulation rules. |
| SaveName | String | LineageExample.db | The save the example continues, creates and saves to (key P). |

**Class defaults changed from the parent:** DefaultPawnClass = BP_LineageExamplePlayer_C.

**Components added here:**

- **DefaultSceneRoot** (SceneComponent)

**Other variables:**

| Variable | Type | Description |
|---|---|---|
| HelpWidget | WBP Example Help | The help overlay (WBP_ExampleHelp): clock, keys, loading panel, start screen and options. |
| bModelReady | Boolean | The AI model has loaded. |
| bDataReady | Boolean | The world has been created or loaded. |
| bLoading | Boolean | A job is running: the loading panel is visible and the player's input is blocked. |
| bChoosingWorld | Boolean | The start screen is open. |
| PendingClockMinutes | Integer | Minutes AdvanceClockWithLoading hands to RunPendingClockAdvance. |
| OperationStart | Float | Real time when the running job started; used to show how long it took. |
| ResultIntro | String | First sentence of the result message, for example 'One year has passed.' |
| ResultMessage | String | Result of the first world job. Shown once the AI model is ready too. |
| bModelFailed | Boolean | The AI model could not be loaded; the loading panel shows why. |
| bOptionsOpen | Boolean | The options panel is open: the clock pauses and the cursor is shown. |
| bMessageOpen | Boolean | The message panel is open: the game is paused and the cursor is shown. |

**Functions:**

| Function | Description |
|---|---|
| UpdateClock *(private)* | Writes the game date and time (Get Timestamp) to the help overlay. |
| HandleDataResult *(private)* | Shows the result of a world job (new world, load, time skip). The first successful job sets bDataReady and calls CheckReady; a failed job shows its error. |
| CheckReady *(private)* | Runs after the world job and after the model loaded. When both are ready: spawns the NPCs, starts the clock timer and shows the result. When only the world is ready: shows that the model is still loading, or the model error. |
| TickClock | Timer, every real second: advances the game clock by one minute (Advance Clock). Paused while a job runs or the options are open. |
| StartExample | Called by BeginPlay. Adds the help overlay, starts loading the AI model (Start Backend) and shows the start screen. Continue is offered when the save SaveName exists. Nothing is simulated until the player picks Continue or Create. |
| HandleModelState *(private)* | Reacts to On Backend State Changed. Ready: sets bModelReady and calls CheckReady. Failed: shows the reason from Get Model Error. |
| ApplyInputBlock *(private)* | Disables the player's input while bLoading, enables it otherwise, and sets the cursor with ApplyCursorMode. |
| ShowLoading | Shows the loading panel with Message and blocks the player's input until HideLoading. |
| SkipYear | Key T. Simulates one year with Advance Time Async: births, deaths, marriages and new memories. Shows the loading panel until the job finishes. |
| ApplyCursorMode *(private)* | Start screen or options open: mouse cursor and UI-only input. Otherwise: game-only input without cursor. |
| ContinueWorld | Start screen > Continue. Loads the save SaveName with Load Simulation Async. The result arrives in OnAsyncOperationFinished_Event. |
| NewWorld | Start screen > Create. Creates a new world from WorldData with Start New Simulation (Overrides): the overrides come from the start screen. Generates the founding families and simulates their history. The result arrives in OnAsyncOperationFinished_Event. |
| AdvanceClockWithLoading | Keys 1 and 2. Shows the loading panel, then advances the clock by Minutes on the next frame (RunPendingClockAdvance). A whole day can take a moment because every character lives through it. |
| RunPendingClockAdvance | Timer target of AdvanceClockWithLoading. Calls Advance Clock with PendingClockMinutes, updates the clock and shows how long it took. |
| MakeResultText *(private)* | Builds the result message: ResultIntro, the people alive and dead (Get Population Stats) and the seconds the job took. |
| OpenOptions | Key O and the start screen's Options button. Shows the options panel and the cursor; in the village it also pauses the game. |
| CloseOptions | The options panel's Close button. Hides the panel, unpauses the game and gives the game input back. |
| ShowMessage | Shows Message (and optional Details, a table in a monospaced font) in the message panel with a Close button (results of world jobs, time skips, saving, events, statistics). Pauses the game and shows the cursor until the player closes it. |
| CloseMessage | The message panel's Close button (or Enter / Space). Hides the panel, unpauses the game and gives the game input back. |
| ReturnToStartScreen *(private)* | A Continue or New world failed before a world was loaded: shows the start screen again (Continue only while the save still exists) and the reason in the message panel. |

**Custom events:**

| Event | Description |
|---|---|
| OnBackendStateChanged_Event | Bound in BeginPlay to the LLM subsystem's On Backend State Changed. Passes the state on to HandleModelState. |
| OnAsyncOperationFinished_Event | Bound in BeginPlay to the population subsystem's On Async Operation Finished. World jobs (Generation, Load, Simulation) go to HandleDataResult; Save shows 'Game saved.' or the error. |

**Comments in the graphs** (in order):

- *UpdateClock:* Get Timestamp: game date and time for the overlay.
- *HandleDataResult:* Show the job's result in the message panel. The first successful job marks the world as ready (CheckReady). A failed Continue or New world before that goes back to the start screen.
- *CheckReady:* World and model ready: spawn the NPCs, start the clock, show the result. Only the world ready: say that the model is still loading, or why it failed.
- *TickClock:* One game minute per real second (Advance Clock). NPCs follow their daily schedules. Paused while loading or in the options.
- *StartExample:* Start Backend loads the AI model in the background; On Backend State Changed fires when it is ready. Get Save Files: Continue only when the save exists.
- *HandleModelState:* Ready: remember it and try to start. Failed: Get Model Error says why (model file missing, out of memory...).
- *ApplyInputBlock:* No walking or keys while the loading panel is up.
- *ShowLoading:* Loading panel on, input off.
- *SkipYear:* Advance Time Async simulates a whole year in the background: births, deaths, marriages and new memories.
- *ApplyCursorMode:* Start screen or options open: cursor and UI input. Otherwise game input without cursor.
- *ContinueWorld:* Load Simulation Async opens the save and loads the population. The result arrives in OnAsyncOperationFinished_Event.
- *NewWorld:* Start New Simulation (Overrides): the World Data Asset plus the start screen's overrides. Generates the founding families and their history. The result arrives in OnAsyncOperationFinished_Event.
- *AdvanceClockWithLoading:* Show the loading panel first; advance on the next frame, so the panel is on screen while the NPCs live through the time.
- *RunPendingClockAdvance:* Advance Clock by an hour or a day: every NPC lives through it (meals, work, new memories).
- *MakeResultText:* Get Population Stats: living and dead for the result message.
- *OpenOptions:* Options open: show the cursor and pause the game (not on the start screen, where the model is still loading).
- *CloseOptions:* Options closed: unpause, game input again.
- *ShowMessage:* Results go to the message panel: loading panel off, cursor on, game paused until the player closes it (CloseMessage).
- *CloseMessage:* Message closed: unpause (unless the options are open), game input again.
- *ReturnToStartScreen:* Back to the start screen after a failed Continue or New world. Get Save Files: Continue only while the save still exists (an unfinished world's save was deleted when it was refused).
- *EventGraph:* BeginPlay: listen to the plugin, then start the example. On Backend State Changed (LLM subsystem): the AI model finished loading. On Async Operation Finished (population subsystem): a world job finished.
- *EventGraph:* The AI model is loaded or failed to load. HandleModelState reads Get Model Error.
- *EventGraph:* A world job finished. JobType tells which one. Generation, Load, Simulation: show the result. Save: 'Game saved.' or the error.
- *EventGraph:* Respawn: keep the input blocked while loading.
- *EventGraph:* EndPlay: unbind both plugin events. The subsystems live longer than this actor.

---

## BP_LineageExamplePlayer

`/LineageAI/Example/Core/BP_LineageExamplePlayer` · *The player character.*

Third-person movement with Enhanced Input, plus the example keys. Talking (E) finds the NPC whose interaction sphere overlaps the player and calls its Start Chat.

**Parent class:** Character

**Class defaults changed from the parent:** bUseControllerRotationYaw = False.

**Components added here:**

- **CameraBoom** (SpringArmComponent): TargetArmLength = 400; bUsePawnControlRotation = True
- **FollowCamera** (CameraComponent)

**Functions:**

| Function | Description |
|---|---|
| MoveInput | IA_LineageMove: moves the character relative to the camera. |
| LookInput | IA_LineageLook: turns the camera. |
| FindNearbyNPC | Returns the first BP_LineageNPC that overlaps the player, or None. |
| TalkToNearbyNPC | Key E. Starts a conversation with the nearby NPC (BP_LineageNPC > Start Chat). |
| SkipYear | Key T. Asks the game mode to simulate one year. |
| AdvanceClockMinutes | Keys 1 (one hour) and 2 (one day). Asks the game mode to advance the clock by Minutes. |
| OpenDatabaseBrowser | Key G. Opens the database browser (WBP_DatabaseBrowser): every character with family, traits and memories. Spawn and despawn NPCs from there. |
| SaveGame | Key P. Saves the world with Save Simulation Async under the active save name. |
| OpenOptions | Key O. Asks the game mode to open the options panel. |
| ShowNearbyEventResult | Keys 3 and 4, second half. Shows the new event, or why there is none, in the message panel. |
| ShowPopulation | Key I. Shows Get Population Summary (the living, married, women and men, the dead, ages, common traits) in the message panel. |
| StartNearbyEvent | Keys 3 and 4, first half. Finds the NPC in front of the player and shows what the model is asked; returns the NPC's CharacterID and name. bFound is false (with a hint on screen) when nobody is near; every path sets the outputs, so the key events never see an earlier result. |

**Comments in the graphs** (in order):

- *MoveInput:* Move relative to the camera's direction.
- *FindNearbyNPC:* The first NPC that overlaps the player.
- *TalkToNearbyNPC:* Start Chat on the NPC: it opens WBP_SubtitleChat.
- *OpenDatabaseBrowser:* The database browser, with the mouse cursor.
- *SaveGame:* Save Simulation Async writes the world to the active save. Not while loading.
- *ShowNearbyEventResult:* 'Tomas Rigas, everyday event: I ...' or why there is none. The NPC remembers the event and can talk about it.
- *ShowPopulation:* Get Population Summary: readable numbers, ages and traits, in the message panel.
- *StartNearbyEvent:* The NPC in front of the player: Get Character Data and Get Character Full Name for the message; its CharacterID goes to the event request.
- *EventGraph:* Add the example's input mapping (IMC_LineageExample).
- *EventGraph:* Walk, look and jump (Enhanced Input).
- *EventGraph:* Example keys; each calls a function below. E talk, T one year, 1 one hour, 2 one day, G database, I statistics, P save, O options.
- *EventGraph:* Keys 3 and 4: the model writes an event for the NPC in front of the player. Request Daily Event / Major Life Event And Wait continue with the event text (On Success) or the reason (On Failure); ShowNearbyEventResult shows it.

---

## WBP_ExampleHelp

`/LineageAI/Example/Core/WBP_ExampleHelp` · *The on-screen overlay.*

One widget for the clock, the key list, the start screen, the New world panel, the loading panel, the message panel and the Options panel. It holds no LineageAI logic of its own except the AI model option (Set GPU Layer Count, Save Settings, Get Model Placement Text); the game mode drives it.

**Parent class:** UserWidget

**Widgets** (Designer tab; *variable* = usable in the graph):

```
Root (CanvasPanel)
  InfoPanel (Border)
    InfoBox (VerticalBox)
      ClockText (TextBlock) — variable — "Day 1, 08:00"
  KeysPanel (Border)
    KeysText (TextBlock) — "WASD  move     Mouse  look     Space  jump
E  talk to the villager next to you
3  daily event     4  major life event   (for that villager)
T  skip a year     1  +1 hour     2  +1 day
G  database browser     I  population stats     P  save     O  options"
  LoadingPanel (Border) — variable
    LoadingText (TextBlock) — variable — "Loading the model and the village..."
  StartPanel (Border) — variable
    StartBox (VerticalBox)
      StartTitle (TextBlock) — "LineageAI Example"
      StartInfo (TextBlock) — "Continue the saved village, or create a new one.
For a new village you choose its size, history and traits."
      ContinueButton (Button) — variable
        ContinueText (TextBlock) — "Continue"
      NewWorldButton (Button) — variable
        NewWorldText (TextBlock) — "New world"
      OptionsButton (Button) — variable
        OptionsText (TextBlock) — "Options"
      QuitButton (Button) — variable
        QuitText (TextBlock) — "Quit"
      StartNote (TextBlock) — "New world replaces the saved village."
  WorldPanel (Border) — variable
    WorldBox (VerticalBox)
      WorldTitle (TextBlock) — "New world"
      PresetRow (HorizontalBox)
        VillageButton (Button) — variable
          VillageBox (VerticalBox)
            VillageTitle (TextBlock) — "Village"
            VillageSize (TextBlock) — "about 1,000 people"
        TownButton (Button) — variable
          TownBox (VerticalBox)
            TownTitle (TextBlock) — "Town"
            TownSize (TextBlock) — "about 10,000 people"
        CityButton (Button) — variable
          CityBox (VerticalBox)
            CityTitle (TextBlock) — "City"
            CitySize (TextBlock) — "about 100,000 people"
      WorldMain (VerticalBox)
        Row_Families (HorizontalBox)
          FamiliesLabel (TextBlock) — "Founder families"
          FamiliesInput (SpinBox) — variable
        Row_Years (HorizontalBox)
          YearsLabel (TextBlock) — "Years of history"
          YearsInput (SpinBox) — variable
      AdvancedButton (Button) — variable
        AdvancedText (TextBlock) — variable — "Show advanced settings"
      WorldColumns (HorizontalBox) — variable
        WorldLeft (VerticalBox)
          PopulationHeader (TextBlock) — "Population"
          Row_Limit (HorizontalBox)
            LimitLabel (TextBlock) — "Soft population limit (births slow down above it)"
            LimitInput (SpinBox) — variable
          Row_MinTraits (HorizontalBox)
            MinTraitsLabel (TextBlock) — "Traits per person, at least"
            MinTraitsInput (SpinBox) — variable
          Row_MaxTraits (HorizontalBox)
            MaxTraitsLabel (TextBlock) — "Traits per person, at most"
            MaxTraitsInput (SpinBox) — variable
          Row_Marriage (HorizontalBox)
            MarriageLabel (TextBlock) — "Yearly marriage chance"
            MarriageInput (SpinBox) — variable
          Row_MarriageGap (HorizontalBox)
            MarriageGapLabel (TextBlock) — "Largest age gap between spouses (years)"
            MarriageGapInput (SpinBox) — variable
        WorldRight (VerticalBox)
          LifeHeader (TextBlock) — "Births and deaths"
          Row_Birth (HorizontalBox)
            BirthLabel (TextBlock) — "Yearly birth chance (married women)"
            BirthInput (SpinBox) — variable
          Row_FertileFrom (HorizontalBox)
            FertileFromLabel (TextBlock) — "Women fertile from age"
            FertileFromInput (SpinBox) — variable
          Row_FertileUntil (HorizontalBox)
            FertileUntilLabel (TextBlock) — "Women fertile until age"
            FertileUntilInput (SpinBox) — variable
          Row_InfantDeath (HorizontalBox)
            InfantDeathLabel (TextBlock) — "Chance a baby dies in its first year"
            InfantDeathInput (SpinBox) — variable
          Row_AccidentDeath (HorizontalBox)
            AccidentDeathLabel (TextBlock) — "Yearly chance of a fatal accident"
            AccidentDeathInput (SpinBox) — variable
      WorldHint (TextBlock) — "A preset fills in the founder families, the years of history and the soft population limit.
With the default rates each founder family grows to about 11 living people in 50 years."
      WorldButtons (HorizontalBox)
        BackButton (Button) — variable
          BackText (TextBlock) — "Back"
        CreateButton (Button) — variable
          CreateText (TextBlock) — "Create world"
  OptionsPanel (Border) — variable
    OptionsBox (VerticalBox)
      OptionsTitle (TextBlock) — "Options"
      QualityLabel (TextBlock) — "Graphics quality"
      QualityRow (HorizontalBox)
        LowButton (Button) — variable
          LowText (TextBlock) — "Low"
        MediumButton (Button) — variable
          MediumText (TextBlock) — "Medium"
        HighButton (Button) — variable
          HighText (TextBlock) — "High"
        EpicButton (Button) — variable
          EpicText (TextBlock) — "Epic"
        AutoDetectButton (Button) — variable
          AutoDetectText (TextBlock) — "Auto-detect"
      QualityNow (TextBlock) — variable
      ScaleLabel (TextBlock) — "Resolution scale"
      ScaleRow (HorizontalBox)
        ScaleSlider (Slider) — variable
        ScaleValue (TextBlock) — variable — "100 %"
      WindowLabel (TextBlock) — "Window and resolution"
      WindowRow (HorizontalBox)
        FullscreenButton (Button) — variable
          FullscreenText (TextBlock) — "Fullscreen"
        BorderlessButton (Button) — variable
          BorderlessText (TextBlock) — "Windowed fullscreen"
        WindowedButton (Button) — variable
          WindowedText (TextBlock) — "Windowed"
      ResolutionRow (HorizontalBox)
        ResolutionPrevButton (Button) — variable
          ResolutionPrevText (TextBlock) — "<"
        ResolutionValue (TextBlock) — variable — "1920 x 1080"
        ResolutionNextButton (Button) — variable
          ResolutionNextText (TextBlock) — ">"
      FpsRow (HorizontalBox)
        FpsCheck (CheckBox) — variable
        FpsLabel (TextBlock) — "Show frames per second"
      AILabel (TextBlock) — "AI model"
      AIRow (HorizontalBox)
        AIAutoButton (Button) — variable
          AIAutoText (TextBlock) — "Auto"
        AICpuButton (Button) — variable
          AICpuText (TextBlock) — "CPU only"
      AINow (TextBlock) — variable
      OptionsHint (TextBlock) — "Lower settings run faster and leave more video memory for the AI model.
The model decides between GPU and CPU when it loads, so restart the game
after lowering the quality to give it the freed memory.
Main menu and Quit game do not save the world: press P first."
      OptionsButtons (HorizontalBox)
        CloseOptionsButton (Button) — variable
          CloseOptionsText (TextBlock) — "Close"
        MainMenuButton (Button) — variable
          MainMenuText (TextBlock) — "Main menu"
        QuitGameButton (Button) — variable
          QuitGameText (TextBlock) — "Quit game"
  MessagePanel (Border) — variable
    MessageBox (VerticalBox)
      MessageText (TextBlock) — variable
      MessageDetails (TextBlock) — variable
      CloseMessageButton (Button) — variable
        CloseMessageText (TextBlock) — "Close"
```

**Other variables:**

| Variable | Type | Description |
|---|---|---|
| bFpsShown | Boolean | The frame rate counter is visible. |

**Functions:**

| Function | Description |
|---|---|
| SetClock | Shows the game date and time. |
| SetStatus | Shows Message on the loading panel. An empty message hides the panel. |
| ShowStartScreen | Shows the start screen. Continue is enabled only when a save exists. |
| HideStartScreen | Hides the start screen and the world settings. |
| OnContinueClicked | Continue: tells the game mode to load the saved world (ContinueWorld). |
| OnNewWorldClicked | New world: shows the world settings. |
| OnBackClicked | Back: returns from the world settings to the start screen. |
| OnCreateClicked | Create: copies the settings into the override structs and calls the game mode's NewWorld. Only the overrides switched on here replace the World Data Asset's values. |
| ApplyPreset *(private)* | Fills families, years of history and population limit. |
| OnVillageClicked | Preset Village: 90 families, 50 years of history, at most 2,000 people. |
| OnTownClicked | Preset Town: 900 families, 50 years of history, at most 20,000 people. |
| OnCityClicked | Preset City: 9,000 families, 50 years of history, at most 200,000 people. |
| OnAdvancedClicked | Shows or hides the advanced world settings. |
| RefreshOptions *(private)* | Shows the current quality level and resolution scale. |
| SetQuality | Sets the overall graphics quality: 0 Low, 1 Medium, 2 High, 3 Epic. Saved in GameUserSettings.ini and kept for the next start. |
| AutoDetectQuality | Runs the hardware benchmark and applies the quality it recommends. |
| SetResolutionScale | Sets the 3D resolution in percent of the window. Lower values help slow graphics cards; the UI stays sharp. |
| SetWindowMode | 0 Fullscreen and 1 Borderless window at the monitor's resolution; 2 Window at the largest size that fits the screen (or the current size). Saved in GameUserSettings.ini. |
| ShowOptions | Shows the options panel with the current settings. |
| HideOptions | Hides the options panel. |
| SetFpsVisible | Shows or hides the frame rate counter (stat fps). |
| QuitExample | Quits the game. |
| ApplyAndSaveSettings *(private)* | Applies the Game User Settings and saves them to GameUserSettings.ini. |
| OnOptionsClicked | Options (start screen). Opens the panel through the game mode, so the clock and the cursor follow. |
| OnCloseOptionsClicked | Close (options panel). Closes the panel through the game mode. |
| ShowMessagePanel | Shows Message in the message panel and puts the keyboard focus on Close, so Enter or Space closes it. Called by the game mode's ShowMessage. |
| HideMessagePanel | Hides the message panel. |
| OnCloseMessageClicked | Close (message panel). Closes it through the game mode, which unpauses the game. |
| SetMessageDetails | Shows Details (a table, e.g. Get Population Summary) under the message in a monospaced font; hides that text when Details is empty. |
| RefreshAIOptions | Shows where the model runs now (Get Model Placement Text) and what the next start uses (GPU Layer Count 0 = CPU only). |
| SetAIMode | Auto (-1: as many layers on the GPU as fit) or CPU only (0). Saved with Save Settings; applies the next time the game starts. |
| RefreshResolution *(private)* | Shows the current screen resolution. The < and > buttons are off in Borderless, which always uses the monitor's resolution. |
| PickResolution *(private)* | Sets the screen resolution to the entry of Resolutions next to the current one (Direction -1 smaller, 1 larger, 0 the current one); one that is not in the list becomes the largest entry. Does not apply it. |
| StepResolution | The < and > buttons: the next smaller (-1) or larger (1) resolution. Fullscreen steps through the monitor's resolutions, Window through the window sizes that fit the screen. Saved in GameUserSettings.ini. |
| RefreshMainMenuButton *(private)* | Shows Main menu only in the village; on the start screen it is hidden. |
| ReturnToMainMenu | Main menu: reloads the level, so the example starts again at the start screen. The AI model stays loaded. The world is not saved (P saves). |

**Comments in the graphs** (in order):

- *OnCreateClicked:* Only the overrides switched on (bOverride...) replace the World Data Asset's values. The game mode passes them to Start New Simulation (Overrides).
- *RefreshOptions:* The current quality and resolution scale (Game User Settings).
- *SetQuality:* Scalability 0 Low to 3 Epic. Saved in GameUserSettings.ini.
- *AutoDetectQuality:* Hardware benchmark, then the quality it recommends.
- *SetResolutionScale:* Render the 3D scene at fewer pixels. The UI stays sharp.
- *SetWindowMode:* 0 Fullscreen and 1 Borderless use the monitor's resolution (fullscreen below it looks blurry). 2 Window: the largest window size that fits the screen.
- *SetFpsVisible:* 'stat fps' toggles; only call it when the check box changes.
- *OnOptionsClicked:* Through the game mode: the clock pauses and the cursor shows.
- *OnCloseOptionsClicked:* Through the game mode: game input again.
- *ShowMessagePanel:* Text, panel on, keyboard focus on Close (Enter or Space closes it).
- *OnCloseMessageClicked:* Through the game mode: unpause, game input again.
- *SetMessageDetails:* A table under the message, in a monospaced font; hidden when there is none.
- *RefreshAIOptions:* Get Model Placement Text: where the AI runs now. GPU Layer Count 0 means CPU only at the next start.
- *SetAIMode:* Set GPU Layer Count (0 = CPU only, -1 = Auto) and Save Settings: used at the next start.
- *RefreshResolution:* The current screen resolution (Game User Settings). Borderless always uses the monitor's resolution, so the arrows are off there.
- *PickResolution:* The neighbour of the current resolution in Resolutions (sorted from small to large). Not in the list: the largest entry.
- *StepResolution:* Window: the sizes that fit the screen. Fullscreen: the monitor's own resolutions.
- *RefreshMainMenuButton:* Main menu only in the village: the start screen is the main menu.
- *ReturnToMainMenu:* Reload the level: the game mode starts again with the start screen. The AI model stays loaded (Start Backend keeps a loaded model). The world is not saved.
- *EventGraph:* Start screen buttons: Continue, New world, presets, Create, Options, Quit.
- *EventGraph:* Options panel buttons: quality, resolution, window, FPS, AI model, Close, Quit.
- *EventGraph:* Message panel: Close button.
- *EventGraph:* Options panel: resolution < and >, Main menu.

---

## WBP_SubtitleChat

`/LineageAI/Example/UI/WBP_SubtitleChat` · *The conversation window.*

Created by BP_LineageNPC when a chat starts. It shows the NPC's portrait, name, age, gender and traits, sends the player's lines with Request Chat with Character, writes the reply word by word as it streams in, and archives the conversation when it closes.

**Parent class:** UserWidget

**Settings** (instance editable; select the actor in the level, or open the Blueprint's Class Defaults):

| Variable | Type | Default | Description |
|---|---|---|---|
| NPC_Component | Lineage AI Character Component | None | The LineageAI Character Component of the NPC the player talks to. Set by BP_LineageNPC when it creates this widget. |

**Widgets** (Designer tab; *variable* = usable in the graph):

```
CanvasPanel_34 (CanvasPanel)
  IDCard_Container (SizeBox)
    Overlay_ID (Overlay)
      BackgroundBlur_ID (BackgroundBlur)
      Border_ID (Border)
        VerticalBox_ID (VerticalBox)
          Portrait_Image (Image) — variable
          Spacer_231 (Spacer)
          Name_Text (TextBlock) — variable
          HorizontalBox_310 (HorizontalBox)
            Age (TextBlock) — variable
            Gender (TextBlock) — variable
          Trait_ScrollBox (ScrollBox)
            Trait_WrapBox (WrapBox) — variable
  Dialogue_Container (SizeBox)
    Overlay_Chat (Overlay)
      BackgroundBlur_Chat (BackgroundBlur)
      Border_Chat (Border)
        VerticalBox_Chat (VerticalBox)
          ScrollBox (ScrollBox) — variable
            HorizontalBox_312 (HorizontalBox)
              CharNameChatBox (TextBlock) — variable
              ResponseText (TextBlock) — variable
          Input_HorizontalBox (HorizontalBox)
            InputBox (EditableText) — variable
            LoadingIndicator (Throbber) — variable
            CloseButton (Button) — variable
              TextBlock_549 (TextBlock) — "Close"
```

**Other variables:**

| Variable | Type | Description |
|---|---|---|
| CurrentResponseBuffer | String | The reply received so far while it streams in. |

**Custom events:**

| Event | Description |
|---|---|
| HandleTokenGenerationStateChanged | Bound on Construct to the LLM subsystem's On Token Generation State Changed. While the model writes, the input box is disabled and the thinking indicator is shown. |
| OnStreamUpdate_Event | Request Chat with Character > On Stream Update. Adds the newly written words to the subtitle, so the reply appears word by word. |
| OnFailure_Event | Request Chat with Character > On Failure. Shows the error in the subtitle. |
| OnSuccess_Event | Request Chat with Character > On Success. Shows the complete reply. |

**Comments in the graphs** (in order):

- *EventGraph:* Construct: fill the panel from the plugin. Get Character: name, age and traits (one WBP_TraitPill each). Get Trait Display Name: the readable name of each trait ("Balding", not HairColor_Bald). Get Conversation History: show the NPC's last reply when the chat reopens. Prepare Conversation: loads the NPC's prompt into the model, so the first reply is fast.
- *EventGraph:* The model starts or stops writing: lock the input box and show the thinking indicator while it writes.
- *EventGraph:* The player pressed Enter: Request Chat with Character sends the line. The reply streams in through On Stream Update; On Success or On Failure ends it. Get Current Time Context tells the NPC the date and time.
- *EventGraph:* On Stream Update: append the new words. After Set Text, a typing sound or a text-to-speech plugin could take each new piece.
- *EventGraph:* On Success: Reply is the complete answer. On Failure: show the error (for example, the model is not loaded).
- *EventGraph:* Close: back to game input; End Chat lets the NPC walk again.
- *EventGraph:* Destruct: Archive and Clear Conversation stores the talk in the NPC's memory and summarizes it.

---

## WBP_TraitPill

`/LineageAI/Example/UI/WBP_TraitPill` · *One trait label in the chat window.*

A border with a text; WBP_SubtitleChat creates one per trait.

**Parent class:** UserWidget

**Settings** (instance editable; select the actor in the level, or open the Blueprint's Class Defaults):

| Variable | Type | Default | Description |
|---|---|---|---|
| InTraitName | String |  | The trait shown on the pill. Set by WBP_SubtitleChat when it lists the NPC's traits. |

**Widgets** (Designer tab; *variable* = usable in the graph):

```
Border_35 (Border)
  Trait_Text (TextBlock) — variable
```

---

## WBP_DatabaseBrowser

`/LineageAI/Example/UI/WBP_DatabaseBrowser` · *The database browser (key G).*

A widget that contains the plugin's *LineageAI Database Browser*. Its Spawn / Despawn button uses the level's BP_PopulationSpawner.

**Parent class:** UserWidget

**Widgets** (Designer tab; *variable* = usable in the graph):

```
CanvasPanel_37 (CanvasPanel)
  LineageAIDatabaseWidget_62 (LineageAIDatabaseWidget) — variable
```

**Other variables:**

| Variable | Type | Description |
|---|---|---|
| SpawnerReference | BP Population Spawner | The BP_PopulationSpawner in the level, found on Construct. Spawns and despawns the character selected in the browser. |

**Comments in the graphs** (in order):

- *EventGraph:* Find the spawner in the level.
- *EventGraph:* The browser's Spawn button (LineageAI Database Browser widget): spawn the selected character as an NPC, or despawn it if it is in the level. Only living characters, and only below the spawner's MaxPopulationSize.
- *EventGraph:* A character was selected: the button shows Spawn or Despawn.
- *EventGraph:* Closed: remove the browser, back to game input.

---

## BP_LineageNPC

`/LineageAI/Example/NPC/BP_LineageNPC` · *The NPC.*

A Character with a *LineageAI Character Component*, an interaction sphere (150 cm) the player must overlap to talk, and a portrait camera for the chat window. Its AI Controller Class is AIC_LineageNPC. The spawner sets *InitialID*; the construction script hands it to the component and picks the body for the character's gender.

**Parent class:** Character

**Settings** (instance editable; select the actor in the level, or open the Blueprint's Class Defaults):

| Variable | Type | Default | Description |
|---|---|---|---|
| InitialID | Guid | 00000000000000000000000000000000 | The character this NPC plays. Set by the spawner when it spawns the NPC; the construction script hands it to the LineageAI Character Component. |
| MaleBody | Skeletal Mesh | SKM_Manny_Simple | Skeletal mesh for male characters (and for Diverse). |
| FemaleBody | Skeletal Mesh | SKM_Quinn_Simple | Skeletal mesh for female characters. |

**Class defaults changed from the parent:** bUseControllerRotationYaw = False; AutoPossessAI = PlacedInWorldOrSpawned; AIControllerClass = AIC_LineageNPC_C.

**Components added here:**

- **LineageAICharacter** (LineageAICharacterComponent)
- **InteractionSphere** (SphereComponent): SphereRadius = 150
- **PortraitCamera** (SceneCaptureComponent2D): TextureTarget = RT_NPCPortrait; RelativeLocation = (X=50.000000,Y=-0.000001,Z=70.000000)

**Other variables:**

| Variable | Type | Description |
|---|---|---|
| IsTalkingKey | Name | Blackboard key (Bool) that pauses the behaviour tree while the NPC talks. |

**Functions:**

| Function | Description |
|---|---|
| ApplyBodyForGender | Reads the character's gender (Get Character Data) and sets MaleBody or FemaleBody as the mesh. Called by the construction script. |

**Custom events:**

| Event | Description |
|---|---|
| StartChat | Opens the conversation: portrait camera on, creates WBP_SubtitleChat for this NPC, UI input with cursor, stops the NPC, pauses its behaviour tree (IsTalkingKey) and turns it to the player. Calls OnChatStarted at the end. |
| EndChat | Closes the conversation and reverses StartChat: game input, behaviour tree resumes, portrait camera off. Calls OnChatEnded at the end. |
| OnChatStarted | Empty hook: add your own reaction when a conversation starts (animation, camera, sound). |
| OnChatEnded | Empty hook: add your own reaction when a conversation ends. |

**Comments in the graphs** (in order):

- *UserConstructionScript:* InitialID (set by the spawner) becomes the component's CharacterID; then pick the body.
- *ApplyBodyForGender:* Get Character Data: the character's gender picks the mesh.
- *EventGraph:* StartChat (the player's E key): portrait camera on, WBP_SubtitleChat for this NPC's LineageAI Character Component, UI input, stop and face the player. IsTalking on the blackboard pauses the behaviour tree. Then OnChatStarted.
- *EventGraph:* Your own logic when a chat starts.
- *EventGraph:* EndChat (the chat's Close button): undo StartChat, the behaviour tree runs again. Then OnChatEnded.
- *EventGraph:* Your own logic when a chat ends.

---

## AIC_LineageNPC

`/LineageAI/Example/NPC/AIC_LineageNPC` · *The NPC's AI controller.*

A Detour Crowd AI Controller (NPCs avoid each other) that runs BT_LineageNPC when it possesses the NPC.

**Parent class:** DetourCrowdAIController

**Comments in the graphs** (in order):

- *EventGraph:* On Possess: run BT_LineageNPC. Its Request LLM Goal picks where to go.

---

## BT_LineageNPC

`/LineageAI/Example/NPC/BT_LineageNPC` · *The NPC's behaviour tree.*

Decides where the NPC goes, walks there and idles. Pauses while the NPC talks.

Children run left to right; ◆ marks a decorator (a condition) on the node above it.

```
ROOT
    Selector
        Active NPC Behavior
          ◆ Blackboard Based Condition  (BasicOperation = NotSet; BlackboardKey = IsTalking; FlowAbortMode = Self)
            Travel
              ◆ Blackboard Based Condition  (BlackboardKey = TargetLocation)
                Move To  (AcceptableRadius = (DefaultValue=50.000000); BlackboardKey = RandomizedTargetPoint)
                Arrive At Goal  (CurrentGoalBlackboardKey = CurrentGoal; TargetLocationBlackboardKey = TargetLocation)
                Wait  (WaitTime = (DefaultValue=180.000000); RandomDeviation = (DefaultValue=60.000000))
            Idle
              ◆ Blackboard Based Condition  (StringValue = Idle; BlackboardKey = CurrentGoal)
                Wait Blackboard Time  (BlackboardKey = IdleSeconds; WaitTime = (DefaultValue=5.000000,Key="IdleSeconds"))
                Set String Key  (BlackboardKey = CurrentGoal)
            Pick New Goal
                Request LLM Goal  (GoalBlackboardKey = CurrentGoal; TargetLocationBlackboardKey = TargetLocation; TargetVectorBlackboardKey = RandomizedTargetPoint; IdleSecondsBlackboardKey = IdleSeconds)
        Wait
```

> Active NPC Behavior runs while IsTalking is not set; during a chat the Wait on the right runs.  
> Pick New Goal: Request LLM Goal lets the model choose the next place, or to stay.  
> Travel: Move To the target, Arrive At Goal records the visit. Idle: wait IdleSeconds.

---

## BB_LineageNPC

`/LineageAI/Example/NPC/BB_LineageNPC` · *The behaviour tree's blackboard.*

The keys the behaviour tree and the LineageAI tasks read and write.

| Key | Type |
|---|---|
| SelfActor | Object |
| CurrentGoal | String |
| IsTalking | Bool |
| TargetLocation | Object |
| RandomizedTargetPoint | Vector |
| IdleSeconds | Float |

---

## BP_PopulationSpawner

`/LineageAI/Example/World/BP_PopulationSpawner` · *Puts NPCs into the level.*

Spawns a number of living adult characters at the Home markers, gives each its home (custom data HomeID) and removes the NPCs of characters who die.

**Parent class:** Actor

**Settings** (instance editable; select the actor in the level, or open the Blueprint's Class Defaults):

| Variable | Type | Default | Description |
|---|---|---|---|
| MaxPopulationSize | Integer | 150 | Most NPCs in the level at once. Every NPC costs frame time; the rest of the population lives on in the simulation. |
| InitialPopulationSize | Integer | 32 | How many NPCs SpawnVillage spawns when the world is ready. |
| NPCClass | BP Lineage NPC class | BP_LineageNPC_C | The NPC Blueprint to spawn: BP_LineageNPC or your own child of it. |
| MinSpawnAge | Integer | 18 | Characters younger than this are not spawned (the example has no child meshes). |

**Components added here:**

- **DefaultSceneRoot** (SceneComponent)

**Other variables:**

| Variable | Type | Description |
|---|---|---|
| ActiveCharacters | Set of Guids | The characters that have an NPC in the level. |
| Homes | Array of BP Lineage Locations | The BP_LineageLocation actors with the category Home, collected on BeginPlay. |
| CurHomeObj | BP Lineage Location | The home picked for the NPC being spawned. |
| HomeIdx | Integer | Index of the next home; new NPCs are spread over the homes in turn. |

**Functions:**

| Function | Description |
|---|---|
| IsCharacterSpawned | True if the character already has an NPC in the level. |
| CanAddCharacter | True while fewer than MaxPopulationSize NPCs are in the level. |
| DespawnDeadCharacters | After a time skip: removes the NPCs whose characters died or no longer exist. |

**Custom events:**

| Event | Description |
|---|---|
| SpawnCharacterFromDB | Spawns an NPC for one character: picks the next home, stores it as the character's HomeID, spawns NPCClass there with InitialID set and marks the character as spawned. Skips dead characters and stops at MaxPopulationSize. |
| SpawnVillage | Spawns InitialPopulationSize random living characters who are at least MinSpawnAge years old (Get Random Alive Character IDs). |
| DespawnVillage | Destroys every NPC in the level. |
| DespawnSingleCharacter | Destroys the NPC of one character and marks the character as not spawned. |
| OnCharacterDied_Event | Bound on BeginPlay to On Character Died: removes the NPC of a character who just died. |
| OnAsyncOperationFinished_Event | Bound on BeginPlay to On Async Operation Finished: after a time skip, removes the NPCs of characters who died. |

**Comments in the graphs** (in order):

- *DespawnDeadCharacters:* Get Character for each spawned ID: dead or gone, then despawn.
- *EventGraph:* BeginPlay: collect the Home markers (Get Location Category = Home) and listen to On Character Died and On Async Operation Finished.
- *EventGraph:* SpawnVillage: Get Random Alive Character IDs picks InitialPopulationSize characters aged MinSpawnAge or more; each gets an NPC.
- *EventGraph:* SpawnCharacterFromDB: one NPC for one character. Get Character From Database, the next home becomes the character's HomeID (custom data), spawn NPCClass with InitialID, Initialize Spawn Location, then Update Character marks it as spawned.
- *EventGraph:* DespawnVillage: destroy every NPC. The characters live on in the simulation.
- *EventGraph:* DespawnSingleCharacter: destroy the NPC with this CharacterID and mark the character as not spawned (Update Character).
- *EventGraph:* A character died: remove its NPC.
- *EventGraph:* After a time skip (Simulation job): remove the NPCs of characters who died.
- *EventGraph:* EndPlay: unbind the plugin events.

---

## BP_LineageLocation

`/LineageAI/Example/World/BP_LineageLocation` · *A place marker.*

A child of the plugin's *Lineage Location Actor* with nothing added; the map places one per house, the market and the tavern.

**Parent class:** LineageLocationActor

---

## BP_LineageDayNight

`/LineageAI/Example/World/BP_LineageDayNight` · *Day and night.*

Moves the map's directional light like a sun (and a dim moon at night) from the plugin's clock, and switches on a lamp above every place marker from dusk to dawn.

**Parent class:** Actor

**Settings** (instance editable; select the actor in the level, or open the Blueprint's Class Defaults):

| Variable | Type | Default | Description |
|---|---|---|---|
| Sun | Directional Light | None | The level's Directional Light (Atmosphere Sun Light on, Movable). Empty: the first Directional Light in the level. |
| MoonIntensity | Float | 0.2 | Brightness of the moonlight at night, in the same units as the sun's intensity. Also the least light at dawn and dusk. |
| LampIntensity | Float | 16000 | Brightness of each lamp at night (unitless, like a placed Point Light). |
| LampRadius | Float | 1600 | How far each lamp shines, in cm. |
| LampHeight | Float | 280 | Height of each lamp above its place marker, in cm. |
| LampColor | Linear Color | (R=1.000000,G=0.600000,B=0.300000,A=1.000000) | Colour of the lamps. |
| SunMaxElevation | Float | 60 | How high the sun climbs in the middle of the day, in degrees. 90 is straight overhead (walls get no light); 60 looks natural. |
| SunriseAt | Float | 0.25 | Sunrise as a fraction of the day: 0.25 is 6:00 in a 24-hour day. |
| SunsetAt | Float | 0.8333 | Sunset as a fraction of the day: 0.833 is 20:00 in a 24-hour day. |

**Components added here:**

- **DefaultSceneRoot** (SceneComponent)

**Other variables:**

| Variable | Type | Description |
|---|---|---|
| Lamps | Array of Point Lights | The lamps spawned at BeginPlay. |
| CurrentFraction | Float | The time of day shown now (0 to 1); follows GetTimeOfDay smoothly. |
| DaySunIntensity | Float | The sun's intensity by day, taken from the light at BeginPlay. |
| SunYaw | Float | The direction of the sun's path, taken from the light at BeginPlay. |
| bLampsOn | Boolean | The lamps are on. |

**Functions:**

| Function | Description |
|---|---|
| FindSun | Uses Sun, or the first Directional Light in the level when Sun is empty. |
| CaptureSun | Remembers the sun's intensity (used by day) and its yaw (the direction of its path). |
| SpawnLamps | BeginPlay: one point light above every place marker (LineageAI Location Actor), without shadows so it stays cheap. |
| NextFraction | Moves the shown time smoothly towards GetTimeOfDay; jumps when the clock moved by more than an hour (a time skip). |
| GetTimeOfDay | The time of day from 0 (midnight) to 1: World Hour and World Minute of the population subsystem over the day length of the world data asset's calendar (24 x 60 when there is none). |
| GetSunAngle | Where the sun is on its circle: 0 at SunriseAt, 90 at the middle of the day, 180 at SunsetAt, 270 in the middle of the night. |
| PlaceSunAndMoon | By day: the sun on its arc (rising in the east, at most SunMaxElevation high), warmer and dimmer near the horizon, never darker than the moon. By night: the same light as a dim bluish moon. |
| SetLampsForTime | Switches the lamps on from dusk to dawn (the sun less than about 6 degrees high), off otherwise. |

**Comments in the graphs** (in order):

- *SpawnLamps:* One lamp above every LineageAI Location Actor (houses, market, tavern), no shadows.
- *NextFraction:* Smooth while the clock runs; a jump after a time skip.
- *GetTimeOfDay:* World Hour and World Minute (population subsystem) over the calendar's day length: 0 midnight, 0.5 noon.
- *GetSunAngle:* Sunrise 0, sunset 180: the day between SunriseAt and SunsetAt, the night over the rest.
- *PlaceSunAndMoon:* Day: the sun on its arc, warmer near the horizon. Night: the same light as a dim bluish moon.
- *SetLampsForTime:* Lamps on from dusk to dawn.
- *EventGraph:* BeginPlay: find the sun, remember its intensity and direction, put a lamp above every place marker.
- *EventGraph:* Every frame: follow the plugin's clock (World Hour / World Minute), move the sun or moon, switch the lamps at dusk and dawn.

---

## DA_GreekVillageWorld

`/LineageAI/Example/World/DA_GreekVillageWorld` · *The world data asset.*

The places, the simulation's tables and rates, the goal settings and the occupations of the example's Greek village.

**Locations** (*Locations → Available Locations*):

| Place | Public | Hours | Occupations drawn to it | Arrival radius | Description |
|---|---|---|---|---|---|
| Home | no (each NPC's own) | 19–7 | Blacksmith, Potter, Healer, Scholar | 0 | Their own house. They eat, rest and sleep here and spend time with family; craftspeople often keep their workshop here. |
| Market Square | yes | 7–17 | Merchant, Baker, Fisherman, Farmer, Goatherd, Guard, Philosopher | 450 cm | The village agora. Busiest from morning to afternoon: people buy and sell goods, run errands, hear news and gossip, and debate. |
| Leisure | yes | 16–0 | Tavern Keeper | 350 cm | The village gathering place. People drink wine, talk, play dice and relax here, mostly in the evening after work. |

**Simulation Defaults** (the most important values):

- **Traits table:** DT_TraitTable
- **Trait groups table:** DT_TraitGroups
- **Male names:** DT_MaleNames
- **Female names:** DT_FemaleNames
- **Surnames:** DT_Surnames
- **Infant mortality:** 0.02
- **Yearly accident death chance:** 0.001
- **Mortality curve:** Curve_HumanMortality
- **Fertile from age:** 18
- **Fertile until age:** 45
- **Yearly birth chance:** 0.2
- **Yearly marriage chance:** 0.25
- **Largest age gap of spouses:** 10
- **Traits per person, at least:** 3
- **Traits per person, at most:** 5
- **Population carrying capacity:** 10000
- **World description (in every NPC's prompt):** A small village in ancient Greece. Villagers rise at dawn, work and trade at the agora during the day, gather to drink wine and talk in the evening, and sleep at home at night.
- **Negative constraints:** Do not mention modern technology.

**Goal Selection** (how NPCs choose where to go): bUseLLM = True, Temperature = 0.7, PriorStrength = 0.5, MinSecondsBetweenLLMDecisions = 15, StayPriorWeight = 0.75, OffHoursFactor = 0.15, OccupationAffinityFactor = 2, RecentVisitPenalty = 0.2, MinTravelDistance = 200.

**Occupations:** Blacksmith, Potter, Merchant, Stonemason, Baker, Farmer, Fisherman, Goatherd, Guard, Philosopher, Priest, Healer, Scholar, Tavern Keeper.

---

## L_LineageExample

`/LineageAI/Example/Maps/L_LineageExample` · *The example map.*

What is placed in the level.

| Actor | Class | Settings |
|---|---|---|
| WorldSettings1 | WorldSettings | DefaultGameMode = BP_LineageExampleGameMode_C |
| DirectionalLight | DirectionalLight |  |
| SkyAtmosphere | SkyAtmosphere |  |
| SkyLight | SkyLight |  |
| ExponentialHeightFog | ExponentialHeightFog |  |
| VolumetricCloud | VolumetricCloud |  |
| PlayerStart | PlayerStart |  |
| Home_01 | BP_LineageLocation | CategorySource = DA_GreekVillageWorld; LocationCategory = Home; LocationID = House_01 |
| Home_02 | BP_LineageLocation | CategorySource = DA_GreekVillageWorld; LocationCategory = Home; LocationID = House_02 |
| Home_03 | BP_LineageLocation | CategorySource = DA_GreekVillageWorld; LocationCategory = Home; LocationID = House_03 |
| Home_04 | BP_LineageLocation | CategorySource = DA_GreekVillageWorld; LocationCategory = Home; LocationID = House_04 |
| Home_05 | BP_LineageLocation | CategorySource = DA_GreekVillageWorld; LocationCategory = Home; LocationID = House_05 |
| Home_06 | BP_LineageLocation | CategorySource = DA_GreekVillageWorld; LocationCategory = Home; LocationID = House_06 |
| MarketSquare | BP_LineageLocation | CategorySource = DA_GreekVillageWorld; LocationCategory = Market Square; LocationID = MarketSquare |
| Leisure | BP_LineageLocation | CategorySource = DA_GreekVillageWorld; LocationCategory = Leisure; LocationID = Tavern |
| NavMeshBounds | NavMeshBoundsVolume |  |
| RecastNavMesh-Default | RecastNavMesh |  |
| PopulationSpawner | BP_PopulationSpawner | InitialPopulationSize = 12 |
| NightExposure | PostProcessVolume |  |
| DayNight | BP_LineageDayNight | Sun = DirectionalLight_0 |

Plus 42 static meshes and text labels (houses, market stalls, signs).
