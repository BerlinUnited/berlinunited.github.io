# Improve this documentation

Found a mistake, or know something that is missing? Please add it. A short, rough note is better than nothing.

## Change a page

1. Clone the [repository](https://scm.cms.hu-berlin.de/berlinunited/berlin-united-docs) and create a branch.
2. Edit the page in the folder `docs`. All pages are written in [Markdown](https://zensical.org/docs/authoring/markdown/).
3. Look at the result. You need [uv](https://docs.astral.sh/uv/):

    ```sh
    uv sync
    uv run zensical serve
    ```

4. Create a merge request. When it is merged, the website updates by itself.

For a new page, also add it to `nav` in `zensical.toml`. Otherwise nobody can find it.

## Write for a new team member

- Write in English and address the reader: "Start the robot", not "The robot has to be started".
- Say at the top what the page helps with.
- Number the steps of an instruction, one action per step.
- Say which robot it is for, if it doesn't work on both.
- Put optional details in a box that is closed at first (`??? tip`).
- Never publish passwords or tokens. This website is public.

## Mark what is missing

Instead of writing "TODO" in the text, use this box and say what somebody would have to write:

```markdown
!!! gap "Missing content"
    How to charge the battery
```

If a page is mostly empty, also add this at the very top. It then gets a symbol in the navigation.

```markdown
---
status: incomplete
---
```

To find all gaps, search the folder `docs` for `!!! gap`.

## What we need most

These gaps affect many people, or the information exists only in somebody's head:

| Topic | Missing |
| --- | --- |
| [Handle a robot](guides/robot_handling.md) | Carrying, starting, stopping, charging, LEDs and what to check after a fall |
| [Set up and deploy to the K1](guides/setup/booster_setup.md) | First connection, name and address of a new robot, automatic start for a game |
| [Architecture](teamreport/architecture_intro.md) | How our program is connected to the K1. The page only describes the NAO. |
| [Obstacles and path planning](guides/obstacle_detection.md) | The obstacle model and the path planner |
| [How robots record logs](guides/logging.md) | Collecting and uploading logs after a game |
| [Run a model](guides/deeplearning/deep_learning_deployment.md) | How neural networks run on the K1 |
| [XabslEditor](naoth_tools/xabsleditor.md) | An overview of our current behavior |
| [Kubernetes cluster](naoth_tools/k8s.md) | Which services we run and how to get access |

There is no page yet for these topics:

- **Preparing for a game:** a checklist from arriving at the field to the kick-off
- **Traveling to a competition:** what to pack and how to transport robots and batteries
- **Testing a change:** from the simulator to the robot
- **The vision of the K1:** how it differs from the NAO
