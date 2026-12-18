<div align="center">

# 🎮 Mayank’s save file

**Mew-72** &nbsp; · &nbsp; Bengaluru &nbsp; · &nbsp; Usually writing Python

</div>

Hey, I’m Mayank. I like figuring out what happens behind the scenes when you click a button. Lately that’s meant getting a laptop to talk like a drone.

So, here’s a little game. You’ve got a survey demo in ten minutes. The dashboard is up. The drone is somewhere else.

## 📡 Mission 01 · Get a heartbeat

The flight program is waiting for a MAVLink heartbeat. **Which file do you open?** Pick one to see what happens.

<details>
<summary>🗺️ &nbsp; <code>make_mission.py</code></summary>

You’ve got a flight path, a geofence, and a lovely map of where the drone would go. If you had one.

[Inspect the route planner](https://github.com/Mew-72/vayudoot/blob/main/make_mission.py) or try another file.

</details>

<details>
<summary>🖥️ &nbsp; <code>webui.py</code></summary>

The dashboard refreshes. Still no drone. Refresh it again if you think it’ll help. I probably would.

[Peek behind the dashboard](https://github.com/Mew-72/vayudoot/blob/main/webui.py) or try another file.

</details>

<details>
<summary>📡 &nbsp; <code>fake_autopilot.py</code></summary>

**Heartbeat received.** You can rehearse the demo on your laptop.

This is my favorite part of [Vayudoot](https://github.com/Mew-72/vayudoot). The stand-in speaks just enough MAVLink to let the flight program go through its routine. It skips the physics, so a successful rehearsal still leaves the real flight to test.

[Read the stand-in](https://github.com/Mew-72/vayudoot/blob/main/fake_autopilot.py) · **Achievement unlocked** 🏆 Grounded pilot

</details>

## 🕹️ Side quests

| Pick a quest | Your objective |
| :--- | :--- |
| [**ScrubAI**](https://github.com/Mew-72/ai-metadata-cleanr) | Strip metadata from a photo without letting it leave your browser. |
| [**Jarvis**](https://github.com/Mew-72/agentic-desktop) | Give one assistant a task and let it decide which specialist should handle it. |

## 💾 Next save point

I’m digging into FastAPI and PostgreSQL. Next up, I want to build a multiplayer canvas and find out what happens when two people move the same object at the same time.
