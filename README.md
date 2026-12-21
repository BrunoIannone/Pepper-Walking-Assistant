# Pepper Walking Assistant

A human-robot interaction prototype that explores how Pepper could help people navigate an indoor environment using speech or a touchscreen. It combines user profiles, accessibility-aware route planning, and a finite-state controller for the guidance interaction.

Developed by Bruno Iannone, Daniel Gigliotti, and Iacopo Modica at Sapienza University of Rome for the Human-Robot Interaction (HRI)course. The [project report (PDF)](latex/HRI/report.pdf) describes the design, scenarios, and proposed evaluation in more detail.

<img src="latex/HRI/img/walking_paper.png" alt="A person keeping contact with Pepper's head during the guidance interaction" width="420">

> **Prototype, not a complete navigation  system.** The project focuses on the interaction; real indoor navigation was outside the scope of the report. User recognition is simulated, route execution is incomplete

## What it explores

- **Personalized interaction:** restore a saved profile or ask a new user to choose a language and interaction method, without directly asking about a disability.
- **Voice and tablet interfaces:** use spoken prompts for the `blind` profile and visual/touch interaction for the `deaf` profile, in English or Italian.
- **Accessible route planning:** represent a building as a graph and filter paths according to the profile's accessibility level.
- **Guidance as a state machine:** model starting, pausing, resuming, arriving, and cancelling around contact with Pepper's head sensor.

The profile names are labels used by this prototype, not a general model of users' abilities. In particular, it infers a route accessibility setting from the chosen interaction method; a real system would need to collect those preferences independently. Ideally from a database, for instance.

## Demo

[Watch the demo video](Pepper%20Walking%20Assistant%20demo.mp4) to see the project in the simulator and with the real Pepper robot.

[![Pepper greeting a user in the simulator](latex/HRI/img/vocal_paper.png)](Pepper%20Walking%20Assistant%20demo.mp4)

## Interaction examples

A new user chooses between voice and touchscreen interaction, then selects a language. The resulting profile is stored for future sessions.

![Registration screen asking the user to choose voice commands or touchscreen](latex/HRI/img/register_paper.png)

For a visual interaction, the tablet presents the available destinations:

![Tablet screen showing destination choices in Italian](latex/HRI/img/tablet_paper.png)

If no suitable route is found, the interaction offers to call the destination. This is a demonstration of the dialogue, not an implemented telephone service.

## How it works

The design separates user profiles, interaction, route planning, and guidance control:

![Overview of the introductory and moving interactions](latex/HRI/img/architecture_back.png)

1. A user ID selects a stored profile; an unknown ID starts registration. Automatic recognition is a design idea, not part of this implementation.
2. Pepper greets the user and asks whether and where they want to go, using the profile's language and interaction mode.
3. The route planner looks for a path from the current room to the destination, filtering out unsuitable edges.
4. If a route is available, the guidance state machine asks the user to touch Pepper's head and coordinates the subsequent interaction.

### Map and route planning

The sample building is encoded in [`demo/static/maps/map.txt`](demo/static/maps/map.txt): room names and coordinates are followed by connections with a cost and an accessibility level. The graph search uses A* with a zero heuristic, so it searches by accumulated cost.

![The example building with a lobby, cafe, library, office, stairs, and elevator](latex/HRI/img/piantina.jpg)

![Graph representation of the example building](latex/HRI/img/map.jpg)

Each edge label is **`cost, accessibility level`**. For example, `2, 1` means a traversal cost of 2 and accessibility level 1; the 2 is not an accessibility level. The planner adds the costs of the eligible edges and looks for a route with the lowest total. These are sample relative weights: the report refers to both distance and travel time, but does not specify a unit or how the values were measured.

- **Level 0:** a connection without the modeled barriers.
- **Level 1:** a connection that may contain barriers such as stairs.

The `blind` profile permits only level 0 edges; the `deaf` profile permits both levels. For example, the direct Lobby → Office connection has cost 2 and level 1. The Lobby → Cafe → Office route uses only level 0 connections and has total cost 1 + 2 = 3:

![Example routes from Lobby to Office with and without the level 1 connection](latex/HRI/img/map_example_traversal.jpg)

These are simplified examples, not guarantees that a real route is accessible. The diagram discusses mobility needs, but the current implementation selects the filter from the two interaction profiles rather than a separate mobility preference.

### Guidance state machine

![Conceptual finite-state diagram for the guidance interaction](latex/HRI/img/automata.jpg)

The intended flow starts by waiting for a head touch, then enters the moving state. If contact is released, the robot asks whether to cancel; a renewed touch can resume the interaction. A timeout or cancellation leads to termination, and the goal state signals arrival.

The diagram describes the intended behavior. The current movement code does not execute the planned route waypoint by waypoint, and the cancellation response handling is incomplete. See the [state controller](demo/scripts/src/automaton/robot_automaton.py) and the [report (PDF)](latex/HRI/report.pdf) for the implementation and design respectively.

## Running the demo

### Prerequisites

This is a historical Python 2.7 / NAOqi 2.5.7 project that uses MODIM and the Pepper HRI Docker environment. Follow the [HRI software Docker setup](https://bitbucket.org/iocchi/hri_software/src/7ee6a9cdb3c3d3ebf437b52c2f1ab42050aa829e/docker/) first; the commands below assume its `playground`, tmux tabs, and environment variables are already configured.

1. Start the Docker environment from `hri_software/docker`:

   ```bash
   ./run.bash
   # Or select a version:
   ./run.bash <version>
   ```

2. In another terminal, attach to the container:

   ```bash
   docker exec -it pepperhri tmux a
   ```

   Start `./naoqi` in the `naoqi` tab and `./choregraphe` in the `choregraphe` tab.

3. Clone this repository into the persistent playground:

   ```bash
   git clone https://github.com/BrunoIannone/Pepper-Walking-Assistant.git <playground>/Pepper-Walking-Assistant
   cd <playground>/Pepper-Walking-Assistant
   ```

4. From `hri_software/docker` **outside** the container, start Nginx with the demo directory:

   ```bash
   ./run_nginx.bash <playground>/Pepper-Walking-Assistant/demo/
   ```

   Stop the Nginx instance using the Docker environment's instructions when finished.

5. In the container's `modim` tab, start the MODIM server:

   ```bash
   python ws_server.py -robot pepper
   ```

   Open [localhost](http://localhost) in a browser to see the interface.

6. In the `playground` tab, run the application from the repository root:

   ```bash
   python2 demo/scripts/main.py --uid 0
   ```

   The example selects the first profile in [`demo/static/users/users.txt`](demo/static/users/users.txt). Use an unknown ID to start registration. The script also accepts `--current_room`, `--pip`, `--pport`, and `--wtime`; it expects `PEPPER_IP` and `MODIM_HOME` to be set in the environment. Profiles are written back to the users file, and the interaction writes a generated greeting to `demo/actions/custom_greeting`.

In simulation, user recognition, speech recognition, and physical motion are limited or unavailable. The original environment provides tools such as `human_say.py` to simulate speech input:

```bash
python2 <pepper_tools>/asr/human_say.py --sentence "Yes"
```

The guidance controller listens for the `MiddleTactilTouched` head sensor event; a simulated hand touch is not equivalent. Availability of sensor simulation depends on the HRI environment.

## Repository guide

- [`demo/scripts/`](demo/scripts/) — application, user management, map, actions, and state machine.
- [`demo/actions/`](demo/actions/) and [`demo/img/`](demo/img/) — MODIM interaction definitions and tablet assets.
- [`demo/static/`](demo/static/) — example map and user profiles.
- [`demo/notebooks/`](demo/notebooks/) — exploratory notebooks for actions, the automaton, and the graph.
- [`latex/HRI/`](latex/HRI/) — compiled report, LaTeX source, references, and illustrations.
