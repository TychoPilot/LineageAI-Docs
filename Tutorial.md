# LineageAI Tutorial: a living village, step by step

This tutorial builds a small village of NPCs in a project of your own, from an empty level to NPCs who walk around, talk with the player and remember them.

It rebuilds the core of the example that comes with the plugin (*Plugins → LineageAI Content → Example*), one Blueprint at a time. Every step says which example asset does the same thing, so you can compare when something does not work. You need no C++.

**What you will build:**
- a world data asset with your village's places and story;
- a level with place markers and a walkable area;
- NPCs that choose where to go with the language model and walk there;
- a chat window: walk up to an NPC, press **E**, type, and the NPC answers word by word;
- saving, a one-year time skip, and NPCs who disappear when their character dies.

**Time:** about two hours.

**Other documents:**
- the [User Guide](UserGuide.md) explains each system in depth (read §1 *Installation* first);
- the [API Reference](ApiReference.md) lists every node with its inputs and outputs;
- the [Example Reference](ExampleReference.md) lists every function and comment of the example's Blueprints.

---

## Contents

0. [Unreal basics used in this tutorial](#0-unreal-basics-used-in-this-tutorial)
1. [Project, plugin and models](#1-project-plugin-and-models)
2. [Your world data asset](#2-your-world-data-asset)
3. [The level: ground, navigation, place markers](#3-the-level-ground-navigation-place-markers)
4. [The NPC Blueprint](#4-the-npc-blueprint)
5. [The NPC's brain: blackboard, behaviour tree, AI controller](#5-the-npcs-brain-blackboard-behaviour-tree-ai-controller)
6. [The game mode: model, world and clock](#6-the-game-mode-model-world-and-clock)
7. [Spawning the villagers](#7-spawning-the-villagers)
8. [Talking: the chat window](#8-talking-the-chat-window)
9. [Saving, time skips and deaths](#9-saving-time-skips-and-deaths)
10. [Test checklist](#10-test-checklist)
11. [Next steps](#11-next-steps)
12. [When something does not work](#12-when-something-does-not-work)

---

## 0. Unreal basics used in this tutorial

If you have built Blueprints before, skip to §1.

| Term | What it means and how to do it |
|---|---|
| **Content Browser** | The asset panel at the bottom (**Ctrl + Space** opens it). Right-click an empty area to create assets. |
| **Blueprint Class** | Right-click in the Content Browser → **Blueprint Class** → pick a parent (*Actor*, *Character*, *Game Mode Base*…). For a parent that is not in the list, open **All Classes** and search. |
| **Components panel** | Top left in a Blueprint editor. **+ Add** adds a component (a mesh, a collision sphere, the LineageAI Character Component). |
| **Details panel** | Right side. Shows the settings of whatever is selected: a component, a variable, a node, an actor in the level. |
| **Class Defaults** | The button in the Blueprint editor's toolbar. Shows the Blueprint's own settings (for a Character: *AI Controller Class*, *Auto Possess AI*). |
| **My Blueprint panel** | Bottom left in a Blueprint editor. **+** next to *Variables*, *Functions* or *Event Dispatchers* adds one. |
| **Variable** | Click **+** next to *Variables*, name it, set its type in the Details panel (**Variable Type**). Drag it into the graph and pick **Get** or **Set**. **Instance Editable** (the eye icon) shows it in the Details panel of placed actors; **Expose on Spawn** shows it as a pin on *Spawn Actor from Class* and *Create Widget*. |
| **Adding a node** | Right-click in the graph and type the node's name. The plugin's nodes are under **LineageAI**. If a node is missing, untick **Context Sensitive** at the top right of the menu, or drag from a pin first (the menu then shows what fits that pin). |
| **Pins and wires** | White triangle pins are *execution*: they set the order. Coloured round pins are *data*. Drag from an output pin to an input pin to connect them. |
| **Subsystem nodes** | The plugin's systems are subsystems. Right-click and type *LineageAI Population Subsystem* (or *LLM*, *Database*, *Memory*, *Location Registry*): you get a node with the subsystem as output. Drag from it to find its functions. |
| **Custom Event** | Right-click → **Add Custom Event**. A named entry point you can call or bind. |
| **Bind Event to …** | Connects a function of yours to an event of the plugin (for example *On Backend State Changed*). Drag from the subsystem node, type *Bind Event to On Backend State Changed*, then drag from its red **Event** pin and choose **Add Custom Event**. |
| **Compile and Save** | The toolbar buttons. Compile after every change; a green tick means no errors. **Ctrl + S** saves. **File → Save All** saves everything. |
| **Print String** | Shows a text on screen and in the Output Log. Use it to check what happens. |
| **Output Log** | **Window → Output Log**. The plugin writes its messages there (`LogLineageAI…`). |

**How the node chains in this tutorial read:**

```
Event BeginPlay
  → Start Backend            (Target: LineageAI LLM Subsystem)
  → Print String             (In String: "Model loading")
```

- Each line is a node. The arrow `→` means: connect the white execution pin of the line above to this node.
- *(Target: …)* is the node's blue Target pin: connect the named subsystem or component to it.
- Other input pins are named with their value: *(In String: "Model loading")* means type `Model loading` into that pin.
- Indented lines under a node belong to one of its outputs, which is named first: `On Success:`.

---

## 1. Project, plugin and models

1. **Create a project.** In the Unreal Project Browser choose **Games → Third Person**, **Blueprint**, and a name, for example `MyVillage`. The template gives you a player character with a camera, movement and Enhanced Input.
2. **Install and enable LineageAI** (User Guide §1, *Installation*): **Edit → Plugins**, search *LineageAI*, tick it, restart the editor.
3. **Download the models** and put them in `<your project>/Saved/LineageAI/Models/` (User Guide §1, the table of models). You need at least the chat model and EmbeddingGemma.
4. **Set the chat model:** **Edit → Project Settings → Plugins → LineageAI Settings → Model → Chat Model** = `gemma-4-12b-it-IQ4_XS.gguf` (the file name; no path needed).
5. **Check that everything works with the example:**
   - In the Content Browser, click the **Settings** button (gear, top right of the panel) and tick **Show Plugin Content**.
   - Open **Plugins → LineageAI Content → Example → Maps → L_LineageExample** and press **Play**.
   - Choose **New world → Village → Create world**, walk to someone, press **E** and say hello.
   - If an NPC answers, your installation is complete. If not, see User Guide §13 *Troubleshooting* before you continue.
6. **Make a folder for your own work:** in the Content Browser, right-click **Content** → **New Folder** → `MyVillage`. All assets of this tutorial go there.

---

## 2. Your world data asset

The world data asset holds everything the plugin knows about your world: its places, the tables of names and traits, the simulation's rates, and the world description every NPC reads. Starting from a copy of the example's asset is the quickest way.

1. In the Content Browser, open **Plugins → LineageAI Content → Example → World**.
2. Drag **DA_GreekVillageWorld** onto your **MyVillage** folder (in the folder tree on the left) and choose **Copy Here**.
3. In **MyVillage**, rename the copy (**F2**) to `DA_MyVillage` and double-click it.

   *In the example:* `World/DA_GreekVillageWorld` (see the Example Reference for all its values).

4. Change the description of your world. Expand **Simulation Defaults** and find:
   - **World Context Description**: one or two sentences every NPC reads, for example `A fishing village on a cold northern coast. Villagers mend nets in the morning, sell fish at the harbour market and meet at the tavern in the evening.`
   - **Negative Constraints**: what must never appear, for example `Nothing modern: no guns, engines, phones or electricity.`
5. Look at **Locations → Available Locations**. The copy has three places:

   | Display Name | Public | What it is |
   |---|---|---|
   | Home | no | Each NPC's own house. Private places are known only to their owner. |
   | Market Square | yes | A public place everyone knows. |
   | Leisure | yes | The tavern, a public place for the evening. |

   For each place you can change the **Description** (what NPCs know and say about it, including directions), the **Preferred Start Hour** and **Preferred End Hour** (when it is usually visited) and the **Affinity Occupations** (occupations drawn to it). You may rename *Market Square* or *Leisure*, for example to *Harbour* and *Tavern*, but **keep the name `Home`** for this tutorial: the spawner in §7 stores each NPC's house under the key `HomeID`, which comes from that name (a private place's key is its name without spaces plus `ID`).

6. **Save** (Ctrl + S).

The name and trait tables, the mortality and fertility curves and the rates still point to the example's tables. That is fine for now; §11 shows how to use your own.

---

## 3. The level: ground, navigation, place markers

The template's own level uses World Partition. A plain level is simpler for this tutorial.

1. **File → New Level → Basic → Create.** You get a floor, a sky and a light.
2. **File → Save Current Level As** → `MyVillage/L_MyVillage`.
3. **The floor:** the Basic level's floor is 80 m wide (Scale 8), enough for a few houses, a market and a tavern. For more room, click the floor in the viewport and raise its **Scale** X and Y in the Details panel (for example to `10`).
4. **Add a walkable area (navigation mesh).** NPCs can only walk where there is one.
   - **Window → Place Actors** (or the **+** button in the toolbar → **Volumes**) → drag a **Nav Mesh Bounds Volume** into the level.
   - In its Details panel, set **Location** `0, 0, 0` and raise its **Scale** until the orange box covers the whole floor and reaches a little above and below it.
   - Press **P** in the viewport: the walkable area shows in green. Press **P** again to hide it. If the floor stays without green, choose **Build → Build Paths**.
5. **Place the place markers.** A *Lineage Location Actor* marks where a place of your world data asset is.
   - In **Place Actors**, search for *Lineage Location* and drag a **Lineage Location Actor** into the level. (The example uses its child `BP_LineageLocation`; both work.)
   - In its Details panel, under **LineageAI → Location**:
     - **Category Source** = `DA_MyVillage`;
     - **Location Category** = a place from the drop-down list (it lists the world data asset's places);
     - **Location ID** = a unique name.
   - Place these markers on the green walkable area, some distance apart:

     | Location Category | Location ID | How many |
     |---|---|---|
     | Home | `House_01`, `House_02`, … | 4 to 6 (NPCs share houses; each house is a family's home) |
     | Market Square | `MarketSquare` | 1 |
     | Leisure | `Tavern` | 1 |

   - Markers are invisible while playing, and this tutorial builds no houses. To see the places, put a cube or any building **next to** each marker (Place Actors → Shapes → Cube), not on it: NPCs must be able to walk up to the marker.
6. **Save** (Ctrl + S).

*In the example:* the map `Maps/L_LineageExample` has six homes (`House_01` to `House_06`), `MarketSquare` and `Tavern`, a Nav Mesh Bounds Volume and text labels.

**Check:** select a marker. Its **Location Category** shows a place name, not *None*.

---

## 4. The NPC Blueprint

1. **Create the Blueprint.** In **MyVillage**: right-click → **Blueprint Class** → **Character** → name it `BP_MyNPC`. Double-click it.
2. **Give it a body.** In the Components panel, select **Mesh (CharacterMesh0)**. In the Details panel:
   - **Skeletal Mesh Asset** = `SKM_Quinn_Simple` or `SKM_Manny_Simple` (the template's mannequins, in `Characters/Mannequins/Meshes`);
   - **Anim Class** = `ABP_Unarmed` (in `Characters/Mannequins/Anims/Unarmed`);
   - **Location** `0, 0, -90` and **Rotation** `0, 0, -90` (the mesh stands on the capsule's bottom and faces forward, along the blue arrow).
3. **Add the LineageAI Character Component.** Components panel → **+ Add** → search *LineageAI Character* → **LineageAI Character Component**. This component links the actor to a character of the simulation and holds the conversation.
4. **Add an interaction sphere** (the player must stand inside it to talk). **+ Add → Sphere Collision**, rename it `InteractionSphere`, and set **Sphere Radius** = `150`. Its default collision (*OverlapAllDynamic*) is right.
5. **Add the variable `InitialID`:**
   - My Blueprint → **+ Variables** → name `InitialID`, **Variable Type** = **Guid**;
   - tick **Instance Editable** and **Expose on Spawn** in its Details panel.

   The spawner (§7) fills it when it creates the NPC.
6. **Hand the ID to the component.** Open the **Construction Script** tab (it runs when the actor is created, before it starts playing) and build:

   ```
   Construction Script
     → Branch                                  (Condition: Is Valid Guid ← InitialID)
         True → Set Character ID               (Target: LineageAI Character Component; Character ID ← InitialID)
   ```

   To get *Set Character ID*: drag the **LineageAICharacter** component from the Components panel into the graph, drag from it and type *Set Character ID*.
7. **Class Defaults** (toolbar button) → **Pawn**:
   - untick **Use Controller Rotation Yaw** (the NPC then turns with its movement, step 8, instead of with its controller);
   - **Auto Possess AI** = **Placed in World or Spawned**;
   - **AI Controller Class** = set it in §5 step 4, once `AIC_MyNPC` exists.
8. **Character Movement:** select the **Character Movement** component and set **Max Walk Speed** = `200` (villagers walk; the default 600 is a run). Under **Rotation Settings**, tick **Orient Rotation to Movement**, so NPCs face where they walk. Then type `Acceleration for Paths` into the Details panel's search and tick **Use Acceleration for Paths**: the template's animation plays the walk only while the character accelerates, and without this option AI movement sets the speed directly, so NPCs would slide without moving their legs.
9. **Compile and Save.**

*In the example:* `NPC/BP_LineageNPC` does the same and also picks the body for the character's gender (*ApplyBodyForGender*, with **Get Character Data**) and has a portrait camera for the chat window.

---

## 5. The NPC's brain: blackboard, behaviour tree, AI controller

LineageAI moves NPCs with Unreal's behaviour trees and two tasks of its own:
- **Request LLM Goal** asks the model where this NPC goes next, judging by its personality, occupation, family, the time of day and where it was recently. With the model not loaded yet, it picks from your data alone.
- **Arrive At Goal** records the arrival, so the NPC can later say where it was today.

### 5.1 The blackboard

The blackboard is the behaviour tree's memory.

1. In **MyVillage**: right-click → **Artificial Intelligence → Blackboard** → `BB_MyNPC`. Open it. It already has the key `SelfActor`; leave it.
2. Click **New Key** for each of these keys (the type first, then type the name):

   | Key | Type | Used for |
   |---|---|---|
   | `CurrentGoal` | String | The goal Request LLM Goal chose (for example `GoMarket`, or `Idle` to stay) |
   | `TargetLocation` | Object (Base Class: **Actor**) | The place marker to walk to |
   | `RandomizedTargetPoint` | Vector | The point to walk to (near the marker) |
   | `IdleSeconds` | Float | How long to stay when the goal is `Idle` |
   | `IsTalking` | Bool | True while the player talks to the NPC |

   For `TargetLocation`, expand **Key Type** in the Details panel and set **Base Class** to **Actor**.
3. **Save.**

### 5.2 The behaviour tree

1. Right-click → **Artificial Intelligence → Behavior Tree** → `BT_MyNPC`. Open it.
2. In the Details panel of the tree (click an empty area), set **Blackboard Asset** = `BB_MyNPC`.
3. Build this tree. Drag from the bottom of a node to add a child; right-click a node → **Add Decorator** to add a condition. Children run **left to right**, so place them in this order:

   ```
   ROOT
   └─ Selector
      ├─ Selector  "Active NPC Behavior"
      │    ◆ Blackboard decorator: IsTalking — Key Query: Is Not Set — Observer aborts: Self
      │  ├─ Sequence  "Travel"
      │  │    ◆ Blackboard decorator: TargetLocation — Key Query: Is Set
      │  │  ├─ Move To          (Blackboard Key: RandomizedTargetPoint; Acceptable Radius: 10)
      │  │  ├─ Arrive At Goal   (Current Goal Blackboard Key: CurrentGoal; Target Location Blackboard Key: TargetLocation)
      │  │  └─ Wait             (Wait Time: 180; Random Deviation: 60)
      │  ├─ Sequence  "Idle"
      │  │    ◆ Blackboard decorator: CurrentGoal — Key Query: Is Equal To — Key Value: Idle
      │  │  ├─ Wait Blackboard Time   (Blackboard Key: IdleSeconds)
      │  │  └─ Set String Key        (Blackboard Key: CurrentGoal; value empty)
      │  └─ Sequence  "Pick New Goal"
      │     └─ Request LLM Goal      (Goal Blackboard Key: CurrentGoal; Target Location Blackboard Key: TargetLocation;
      │                               Target Vector Blackboard Key: RandomizedTargetPoint; Idle Seconds Blackboard Key: IdleSeconds)
      └─ Wait  (Wait Time: 5)
   ```

   - The names in quotes are optional (**Node Name** in the Details panel); they make the tree readable.
   - The decorator *Blackboard* is listed as **Blackboard Based Condition** (in the Details panel: **Key Query** and **Blackboard Key**).
   - **Request LLM Goal** and **Arrive At Goal** are the plugin's tasks; find them by typing their names.

   **How it runs:** while nobody talks to the NPC, the left branch runs. With no target yet, *Travel* and *Idle* are skipped and *Pick New Goal* asks for a destination. Next time round, *Travel* walks there, records the arrival and waits three minutes (give or take one); or, if the NPC chose to stay, *Idle* waits and clears the goal. When the player starts a chat, `IsTalking` becomes true, the left branch stops at once (*Observer aborts: Self*), and the NPC waits on the right until the chat ends.
4. **Save.**

*In the example:* `NPC/BT_LineageNPC` and `NPC/BB_LineageNPC` are exactly this tree.

### 5.3 The AI controller

1. Right-click → **Blueprint Class** → **AI Controller** → `AIC_MyNPC`. Open it.
   (The example's controller uses the parent *Detour Crowd AI Controller* from **All Classes**, which makes NPCs steer around each other in crowds; *AI Controller* works too.)
2. In the Event Graph:

   ```
   Event On Possess
     → Run Behavior Tree          (BTAsset: BT_MyNPC)
   ```

3. **Compile and Save.**
4. Back in **BP_MyNPC → Class Defaults**, set **AI Controller Class** = `AIC_MyNPC`. Compile and save.

*In the example:* `NPC/AIC_LineageNPC`.

---

## 6. The game mode: model, world and clock

The game mode starts the language model, creates or loads the world, and runs the clock.

1. **Create it as a child of the template's game mode,** so the template's player character and player controller (which sets up the movement keys) come along: in `ThirdPerson/Blueprints`, right-click **BP_ThirdPersonGameMode** → **Create Child Blueprint Class** → name it `BP_MyGameMode` and move it to **MyVillage** (drag it onto the folder → **Move Here**). Open it.
2. **Class Defaults → Classes:** check that **Default Pawn Class** is `BP_ThirdPersonCharacter` and **Player Controller Class** is `BP_ThirdPersonPlayerController`. (With a plain *Game Mode Base* as parent, set both yourself; without the template's player controller, the movement keys do nothing.)
3. **Variables:**

   | Variable | Type | Default value (Class Defaults, after Compile) |
   |---|---|---|
   | `WorldData` | LineageAI World Data Asset (Object Reference) | `DA_MyVillage` |
   | `SaveName` | String | `MyVillage.db` |

4. **Start the model and create or load the world.** In the Event Graph:

   ```
   Event BeginPlay
     → Start Backend                         (Target: LineageAI LLM Subsystem)
     → Bind Event to On Backend State Changed (Target: LineageAI LLM Subsystem; Event: OnModelState — see below)
     → Get Save Files                        (Target: LineageAI Database Subsystem)
     → Branch                                (Condition: Contains Item ← Get Save Files' Return Value, Item: SaveName)
         True  → Load Simulation And Wait    (Save Name: SaveName; World Data Asset Override: WorldData)
                    On Success → Print String (In String: "World ready") → SpawnVillagers   (custom event, §7)
                    On Failure → Print String (In String: Message)
         False → Start New Simulation And Wait (World Data Asset: WorldData; Save Name: SaveName;
                                                Founder Families: 90; Simulation Years: 50)
                    On Success → Print String (In String: "World ready") → SpawnVillagers
                    On Failure → Print String (In String: Message)
   ```

   - **Start Backend** loads the model in the background (a few seconds; the first start after installing can take up to a minute). Nothing waits for it: the world is created at the same time.
   - **Contains Item** is the array node *Contains Item*: drag from *Get Save Files'* output and type *Contains*.
   - **Start New Simulation And Wait** creates the families and simulates 50 years of their history, then continues on *On Success*. 90 founder families become about 1,000 living people. Leave **Overrides** unconnected: the world data asset's settings are used.
   - **Load Simulation And Wait** opens the save the next time you play, so the village and everything NPCs remember carries over.
   - The *SpawnVillagers* event comes in §7. Until then, *On Success* ends at the **Print String** ("World ready").

5. **Know when the model is ready.** Drag from the red **Event** pin of *Bind Event to On Backend State Changed* → **Add Custom Event** → name it `OnModelState`. It gets the pin **Is Ready**:

   ```
   OnModelState (Is Ready)
     → Branch (Condition: Is Ready)
         True  → Print String (In String: "AI model ready")
         False → Print String (In String: Get Model Error)     (Target of Get Model Error: LineageAI LLM Subsystem)
   ```

   *Get Model Error* says in a sentence why the model did not load (for example, the model file is missing).

6. **The clock.** The plugin's clock drives daily life: at every in-game midnight, the day becomes a memory and deaths, marriages and births happen. Add after *Start Backend* (anywhere in the BeginPlay chain):

   ```
   → Set Timer by Event   (Time: 1.0; Looping: ticked; Event: TickClock)

   TickClock               (custom event: drag from the red Event pin → Add Custom Event)
     → Advance Clock       (Target: LineageAI Population Subsystem; Minutes to Add: 1)
   ```

   One real second is one game minute, so a game day lasts 24 real minutes. Change *Minutes to Add* for faster days.
7. **Compile and Save.**
8. **Use the game mode in your level:** open `L_MyVillage`, **Window → World Settings → Game Mode → GameMode Override** = `BP_MyGameMode`. Save the level.

**Check:** press **Play**. The screen shows "World ready" at once and "AI model ready" after a few seconds. The Output Log shows a line like `[Simulation] 50 year(s) simulated in 0.0 s, saved in 0.0 s: 961 living, 211 died.` (your numbers differ). The next time you press Play, the saved village is loaded instead.

*In the example:* `Core/BP_LineageExampleGameMode` does the same with the non-waiting nodes (*Start New Simulation (Overrides)*, *Load Simulation Async*) and the event **On Async Operation Finished**, and adds a start screen, a loading screen and a message panel. Its *TickClock* function pauses the clock while menus are open.

---

## 7. Spawning the villagers

The simulation holds the whole population; the level shows a few of them as NPCs. The spawner picks living adults, sends each to a house and creates their actors.

1. In **BP_MyGameMode**, add the variable `Homes`: type **Lineage Location Actor** (Object Reference), and click the icon next to the type to make it an **Array**.
2. Add a custom event `SpawnVillagers` and build:

   ```
   SpawnVillagers
     → Get All Actors Of Class                (Actor Class: Lineage Location Actor)
     → For Each Loop                          (Array: Out Actors)
         Loop Body → Branch                    (Condition: Equal (Name) ← Get Location Category of Array Element, "Home")
                       True → Add             (Target Array: Homes; New Item: Array Element)
         Completed → Get Random Alive Character IDs   (Target: LineageAI Database Subsystem; Count: 12; Min Age: 18)
                   → For Each Loop                    (Array: Return Value of Get Random Alive Character IDs)
                       Loop Body → (the steps below, with Array Element = the character's ID)
   ```

   *Get Random Alive Character IDs* has white execution pins: connect it between *Completed* and the second *For Each Loop*, not only to its *Array* pin.

   For each character ID (*Array Element* of the second loop):

   ```
   → Set Character Custom Data      (Target: LineageAI Population Subsystem;
                                     Character ID: Array Element; Key: "HomeID";
                                     Value: Get Location ID of  Homes[Array Index % Length of Homes])
   → Spawn Actor from Class          (Class: BP_MyNPC;
                                     Spawn Transform: Get Actor Transform of the same home;
                                     Collision Handling Override: Try To Adjust Location, But Always Spawn;
                                     Initial ID: Array Element)
   → Initialize Spawn Location       (Target: Get Component by Class (LineageAI Character Component) of the spawned actor;
                                     Spawn Location: the same home)
   ```

   - **Equal (Name)** in the first loop: drag from the output of *Get Location Category*, type `==` and pick **Equal**; type `Home` into its second pin. The node calls itself *Equal (Name)* once it is connected.
   - **The home:** `Homes[Array Index % Length of Homes]` spreads the villagers over the houses in turn. Build it with a **GET** node (*Homes* → *Get (a copy)*), whose index is **Array Index % Length**: drag from *Array Index*, type `%`, and connect *Length* (drag from *Homes*, type *Length*). Use the same *GET* output for the three nodes.
   - **HomeID** tells the plugin which house is the character's own (the private place *Home*, linked by its Location ID). The NPC then knows its home and can walk there.
   - **Initial ID** appears on *Spawn Actor from Class* because you ticked *Expose on Spawn* in §4. Without it, the NPC would not know which character it is.
   - **Initialize Spawn Location** tells the NPC where it stands at the start ("at home").
3. Call *SpawnVillagers* after the *Print String* ("World ready") on *On Success* of both "And Wait" nodes in §6: drag from the Print String's white output pin and type *SpawnVillagers*. (Dragging from *On Success* itself would replace the wire to the Print String, and "World ready" would no longer appear.)
4. **Compile and Save.**

**Check:** press **Play**. Twelve NPCs appear at the houses. After a few seconds they start walking to the market, the tavern or another house; press **P** in the editor viewport beforehand if they do not move (the floor must be green, see §3).

*In the example:* `World/BP_PopulationSpawner` (placed in the level) does the same in its *SpawnCharacterFromDB* event, keeps a list of spawned characters, has a maximum, and marks spawned characters with **Update Character** (*Is Spawned*), so *Find Characters by Criteria* can filter by it.

---

## 8. Talking: the chat window

A conversation has three parts:
- the **chat window** (a widget) sends the player's lines and shows the replies;
- the **NPC** stops walking and faces the player while the window is open;
- the **player's E key** opens the window for the NPC in front of them.

### 8.1 The chat window widget

1. Right-click → **User Interface → Widget Blueprint** → **User Widget** → `WBP_MyChat`. Open it (Designer tab).
2. **Layout.** From the **Palette** (left), drag into the **Hierarchy**:

   ```
   [Canvas Panel]
     └─ Border                        (Anchors: bottom center; Size X 900, Size Y 260; Alignment 0.5, 1; Position Y -40;
                                       Brush Color: black, Alpha 0.6)
          └─ Vertical Box
               ├─ Text Block   "ReplyText"   (Is Variable; Text: empty; Auto Wrap Text ticked; Font Size 20)
               └─ Horizontal Box
                    ├─ Editable Text  "InputBox"    (Is Variable; Hint Text: "Type your message..."; Size: Fill)
                    └─ Button         "CloseButton" (Is Variable)
                         └─ Text Block  "Close"
   ```

   Rename widgets in the Details panel (top field) and tick **Is Variable** where it says so. The exact sizes do not matter, but the Border's colour does: a new Border is white and a new Text Block writes in white, so the reply would be invisible. Set the Border's **Appearance → Brush Color** to black with **A** (alpha) `0.6`.
3. **Variables** (Graph tab → My Blueprint):

   | Variable | Type | Settings |
   |---|---|---|
   | `NPC` | LineageAI Character Component (Object Reference) | **Instance Editable** and **Expose on Spawn** |
   | `ReplySoFar` | String | — |

4. **When the window opens** (Event Construct):

   ```
   Event Construct
     → Set Is in Conversation      (Target: NPC; Is in Conversation: ticked)
     → Prepare Conversation        (Target: NPC)
     → Set Keyboard Focus          (Target: InputBox)
   ```

   **Prepare Conversation** lets the model read the NPC's persona while the player types, so the first reply comes sooner. *Set Is in Conversation* is a variable of the component: drag from *NPC* and type *Set Is in Conversation*.
5. **When the player presses Enter.** Select **InputBox** in the My Blueprint panel's *Variables*, then at the bottom of its Details panel click **+** next to **On Text Committed**:

   ```
   On Text Committed (InputBox)  (Text, Commit Method)
     → Branch                       (Condition: Commit Method == On Enter  AND  Text is not empty)
         True
         → Set ReplySoFar           (empty)
         → SetText (Text)           (Target: ReplyText; In Text: "...")
         → Request Chat with Character   (Target: NPC;
                                          In History: Get Conversation History (Target: NPC);
                                          New User Message: To String (Text) ← Text;
                                          In Current Time: Get Timestamp (Target: LineageAI Population Subsystem))
         → Bind Event to On Stream Update   (Target: Return Value of Request Chat with Character; Event: OnReplyPiece)
         → Bind Event to On Success         (Target: the same Return Value; Event: OnReplyDone)
         → Bind Event to On Failure         (Target: the same Return Value; Event: OnReplyFailed)
         → SetText (Editable Text)  (Target: InputBox; In Text: empty)
   ```

   - *Commit Method == On Enter*: drag from *Commit Method*, type `==` and pick **Equal (Enum)** (not the plain *Equal*). Set its second pin to **On Enter**: it starts at *Default*, which never matches the Enter key. *Text is not empty*: drag from *Text*, type *Is Empty*, then **NOT Boolean**. Combine both with an **AND Boolean**.
   - *SetText* differs by widget: dragged from **ReplyText** it is *SetText (Text)*, from **InputBox** it is *SetText (Editable Text)*. Drag from the widget first, then type *SetText*.
   - **Request Chat with Character** sends the line. It returns a *Request Dialogue Task*; its three events report the reply. To make each event: drag from the red **Event** pin of the *Bind* node → **Add Custom Event**.
6. **Show the reply as it is written:**

   ```
   OnReplyPiece (Stream Chunk Text)
     → Set ReplySoFar         (ReplySoFar: Append ← ReplySoFar, Stream Chunk Text)
     → SetText (Text)         (Target: ReplyText; In Text: To Text (String) ← ReplySoFar)

   OnReplyDone (Reply)
     → SetText (Text)         (Target: ReplyText; In Text: To Text (String) ← Reply)
     → Set Keyboard Focus     (Target: InputBox)

   OnReplyFailed (Response Message)
     → SetText (Text)         (Target: ReplyText; In Text: To Text (String) ← Break LLM Chat Message (Response Message) → Content)
   ```

   - **On Stream Update** delivers only the newest piece of the reply, so append it to what came before.
   - **On Success** delivers the whole reply. The conversation history is updated by the plugin; you keep nothing yourself.
   - **On Failure** says why there is no reply, for example while the model is still loading.
7. **Closing the window:** select **CloseButton** → **+** next to **On Clicked**:

   ```
   On Clicked (CloseButton)
     → Remove from Parent        (Target: Self)
     → Set Input Mode Game Only  (Player Controller: Get Player Controller)
     → Set Show Mouse Cursor     (Target: Get Player Controller; unticked)
     → Cast To BP_MyNPC          (Object: Get Owner (Target: NPC))
         → End Chat              (Target: As BP My NPC)        (made in 8.2)
   ```

8. **When the window closes, the NPC keeps the memory:**

   ```
   Event Destruct
     → Is Valid (NPC)
         Is Valid → Archive and Clear Conversation   (Target: NPC)
   ```

   **Archive and Clear Conversation** ends the conversation. If the player comes back within 45 seconds, it simply continues; otherwise the NPC writes a memory of it: what was said, the player's name if they gave it, and anything left open.
9. **Compile and Save.**

*In the example:* `UI/WBP_SubtitleChat` also shows the NPC's portrait, name, age, gender and traits (**Get Character**, **Get Trait Display Name**), a thinking indicator (**On Token Generation State Changed**) and the NPC's last reply when the chat reopens.

### 8.2 The NPC: StartChat and EndChat

Open **BP_MyNPC** → Event Graph. Add two custom events:

```
StartChat
  → Stop Movement Immediately    (Target: Character Movement)
  → Set Value as Bool            (Target: Get Blackboard (Target: Self); Key Name: "IsTalking"; Bool Value: ticked)
  → Create Widget                (Class: WBP_MyChat; Owning Player: Get Player Controller; NPC: LineageAICharacter component)
  → Add to Viewport              (Target: Return Value of Create Widget)
  → Set Input Mode UI Only       (Player Controller: Get Player Controller; In Widget to Focus: leave empty)
  → Set Show Mouse Cursor        (Target: Get Player Controller; ticked)

EndChat
  → Set Value as Bool            (Target: Get Blackboard (Target: Self); Key Name: "IsTalking"; Bool Value: unticked)
```

- **IsTalking** pauses the behaviour tree (§5.2): the NPC stands still while you talk. The key name must be spelled exactly as in the blackboard.
- **In Widget to Focus** stays empty: the window's *Event Construct* already puts the cursor in the input box. The window itself cannot take focus; connected here, it writes an error to the Output Log.
- **Optional, the NPC turns to the player:** after *Set Value as Bool* in StartChat: *Get Controller* → *Cast To AIController* → **Set Focus** (New Focus: *Get Player Pawn*), and in *Character Movement* untick *Orient Rotation to Movement* and tick *Use Controller Desired Rotation*. Undo both in EndChat (**Clear Focus**). The example does this.

Compile and save.

*In the example:* `NPC/BP_LineageNPC` → *StartChat* and *EndChat*, plus the empty hooks *OnChatStarted* and *OnChatEnded* for your own reactions.

### 8.3 The player's E key

Open the template's **BP_ThirdPersonCharacter** (`ThirdPerson/Blueprints`) → Event Graph:

```
E   (right-click, type "E", pick Keyboard Events → E)
  Pressed
  → Branch                       (Condition: Length of Overlapping Actors > 0)
      True → Cast To BP_MyNPC    (Object: GET index 0 of Overlapping Actors)
               → StartChat       (Target: As BP My NPC)

  Get Overlapping Actors         (Target: Self; Class Filter: BP_MyNPC)
```

*Get Overlapping Actors* has no execution pins: its *Overlapping Actors* output feeds *Length* and *GET*. The NPC's interaction sphere (150 cm) overlaps the player's capsule when they stand close, so it finds them.

Compile and save.

**Check:** press **Play**, wait for "AI model ready", walk up to an NPC and press **E**. The window opens; type `Hello, who are you?` and press **Enter**. The reply appears word by word. Close the window and talk again: the conversation continues.

*In the example:* `Core/BP_LineageExamplePlayer` → *FindNearbyNPC* and *TalkToNearbyNPC*.

---

## 9. Saving, time skips and deaths

Add these keys to **BP_ThirdPersonCharacter**.

**P: save.**

```
P  Pressed
  → Save Simulation And Wait   (Save Name: Get Active Save Name (Target: LineageAI Database Subsystem))
      On Success → Print String (In String: "Saved")
      On Failure → Print String (In String: Message)
```

*Active Save Name* is the save that was created or loaded (`MyVillage.db`). Saving also stores a conversation the player has just left.

**T: one year passes.**

```
T  Pressed
  → Advance Time And Wait     (Years to Advance: 1)
      On Success
      → Print String            (In String: "One year has passed")
      → Get All Actors Of Class (Actor Class: BP_MyNPC)
      → For Each Loop (Array: Out Actors)
          Loop Body
          → Branch               (Condition: Is Alive ← Break Character Data ← Out Character of Get Character)
              False → Destroy Actor (Target: Array Element)

  Get Character                  (Target: LineageAI Population Subsystem;
                                  ID: Character ID of Get Component by Class (LineageAI Character Component) of Array Element)
```

*Get Character* has no execution pins: it only feeds *Break Character Data*. Drag from its *Out Character* pin and type *Break Character Data*; *Is Alive* is one of its outputs.

During a year, characters age, marry, have children and die. Ask an NPC afterwards "What happened this year?". Characters who died disappear from the level.

**Deaths while you play.** At every midnight the simulation can also let someone die. In **BP_MyGameMode**, add the binding to the BeginPlay chain, for example right after *Bind Event to On Backend State Changed* (a *Bind Event* node needs its white execution pins connected):

```
→ Bind Event to On Character Died   (Target: LineageAI Population Subsystem; Event: OnCharacterDied)

OnCharacterDied (Character ID)
  → Get All Actors Of Class (Actor Class: BP_MyNPC)
  → For Each Loop
      Loop Body → Branch (Condition: Equal (Guid) ← Character ID of the actor's LineageAI Character Component, Character ID)
                    True → Destroy Actor (Target: Array Element)
```

*Equal (Guid)*: drag from one of the two Character ID pins, type `==` and pick **Equal**, then connect the other.

*In the example:* saving is in `Core/BP_LineageExamplePlayer` → *SaveGame*; the year in the game mode's *SkipYear*; deaths in `World/BP_PopulationSpawner` (*OnCharacterDied_Event*, *DespawnDeadCharacters*).

---

## 10. Test checklist

Play and go through the list. Each line names the section to check if it fails.

| Test | Expected | If not |
|---|---|---|
| Press Play | "World ready", then "AI model ready" | §6; Output Log for `LogLineageAI` errors |
| NPCs appear | 12 NPCs at the houses | §7: Home markers with Location Category *Home* |
| NPCs walk | after a few seconds, to the market, the tavern or a house (already before "AI model ready": until then they choose by their daily routine alone) | §3 (green walkable area), §5 (Blackboard Asset, AI Controller Class) |
| Talk (E) | the chat window opens, the NPC stops | §8.3 (overlap), §8.2 |
| Reply | word by word, in character | §8.1; before "AI model ready", On Failure says the model is still loading |
| Name | tell the NPC your name, close the chat, wait a minute, talk again: the NPC knows your name | — |
| Directions | ask "Where is the market?": the NPC describes the way and the distance | §2 (descriptions), §3 (markers) |
| Save and reload | **P**, stop, Play again: the same village (Load Simulation And Wait) | §6 step 4 |
| A year | **T**, then ask "What happened this year?" | §9 |

---

## 11. Next steps

- **Your own names and traits.** Copy the example's tables (`DT_MaleNames`, `DT_FemaleNames`, `DT_Surnames`, `DT_TraitTable`, `DT_TraitGroups` in `Example/World`) to your folder like the world data asset, change them, and set them in `DA_MyVillage → Simulation Defaults`. Each trait has a display name for your UI and a **Persona Directive** that tells the NPC how to act (User Guide §3).
- **Show who the NPC is.** In the chat window, **Get Character** (Population subsystem, with the component's Character ID) gives name, age, gender and traits; **Get Trait Display Name** turns a trait ID into its readable name ("Balding"). See `UI/WBP_SubtitleChat`.
- **Secrets and quests.** **Add Memory** gives one NPC a memory that can be shareable, private or secret; **Set World Flag** unlocks secrets; knowledge assets give information to whole groups of NPCs (User Guide §6).
- **Events.** **Request Daily Event And Wait** lets the model invent something that happened to an NPC today; the NPC remembers and talks about it (User Guide §9; the example's keys 3 and 4).
- **The database browser.** Add a widget with the *LineageAI Database Browser* to look through every character, their family and traits (User Guide §2, *The database browser*; the example's key G).
- **Day and night.** Place `World/BP_LineageDayNight` in your level and set its **Sun** to your Directional Light (User Guide §2, *Where to look*).
- **Options for players.** Let players choose GPU or CPU for the model with **Set GPU Layer Count** and **Save Settings** (User Guide §1, *Letting players choose*).
- **A start screen.** The example's `Core/WBP_ExampleHelp` and game mode show a start screen with *Continue* and *New world*, a loading screen and options; the Example Reference lists every function.
- **Shipping.** Before packaging, read User Guide §12: the models must be shipped with your game, and their licences passed on.

---

## 12. When something does not work

| Problem | Cause and fix |
|---|---|
| "AI model ready" never appears, or *Get Model Error* says the model was not found | The chat model's file name in Project Settings does not match the file in `Saved/LineageAI/Models`, or the file is missing. |
| NPCs stand still | No walkable area under them (press **P** in the viewport: the floor must be green; otherwise **Build → Build Paths**). The Output Log then says `… did not reach Market Square … check that the place is reachable on the navmesh`. Other causes: *BP_MyNPC* has no *AI Controller Class* or *Auto Possess AI* is *Disabled*; the behaviour tree has no *Blackboard Asset*. |
| NPCs slide without a walking animation | *Use Acceleration for Paths* is not ticked in *BP_MyNPC*'s Character Movement (§4 step 8). |
| NPCs walk only between houses, never to the market | The Market Square and Leisure markers have no *Location Category*, or are outside the walkable area. |
| No NPCs appear | No markers with the category *Home*; or *SpawnVillagers* is not connected to *On Success*; or the world failed to start (the *On Failure* message says why). |
| E does nothing | The NPC has no *InteractionSphere*, or it is too small; the *Class Filter* of *Get Overlapping Actors* is not *BP_MyNPC*. |
| The NPC keeps walking while you talk | The key name in *Set Value as Bool* is not exactly `IsTalking`, or the decorator on *Active NPC Behavior* has *Observer aborts: None*. |
| Enter does nothing in the chat window (no "...", the text stays) | The *Equal (Enum)* after *Commit Method* still compares with *Default*; set its second pin to **On Enter** (§8.1 step 5). |
| "..." or the reply cannot be seen | White text on a white box: give the Border a dark **Brush Color** (§8.1 step 2). |
| The reply shows every word twice | *OnReplyPiece* sets the text to the piece instead of appending it to *ReplySoFar*. |
| The chat shows an error that the model is not loaded | The chat started before "AI model ready". Wait, or check *Get Model Error*. |
| The NPC does not remember the conversation | The chat window must call *Archive and Clear Conversation* when it closes (§8.1 step 8). The memory is written after 45 seconds, or at once when you save or skip time. |
| A new world every time you press Play | *SaveName* differs from the file in `Saved/LineageAI/DB` (it must end in `.db`), or the *Branch* after *Contains Item* is wired the wrong way round. A new world is saved as soon as it is created; what happens afterwards (conversations, days) is saved with **P**. |
| The game lags heavily once "AI model ready" appears | Video memory is full (Task Manager → Performance → GPU → *Dedicated GPU memory*): the 12B model, the editor, the running game and other programs share it. Close other programs that use the GPU, or set the light model `gemma-4-E4B-it-qat-UD-Q4_K_XL.gguf` as **Chat Model** (§1 step 4) while you build; User Guide §13 has more. |
| Typing in the chat window moves the player | *Set Input Mode UI Only* is missing in *StartChat*. |

More problems and their fixes: User Guide §13 *Troubleshooting*. Questions: https://github.com/TychoPilot/LineageAI-Docs/issues.
