# Prepare training data

Our training images come from two sources: the logs of the robots and the GoPro videos of our games. This page describes how they become
annotated datasets.

We annotate in [Label Studio](https://labelstud.io/), which runs at [ls.berlinunited-cloud.de](https://ls.berlinunited-cloud.de/).

## What happens automatically

Once a log is on our server, the [log crawler](https://scm.cms.hu-berlin.de/berlinunited/projects/log-crawler) does the rest:

1. It finds the new log and adds it to a database.
2. It extracts the images from the log. The camera matrix is stored in the header of each PNG file.
3. It adds the images to Label Studio.
4. A model annotates all images that have no annotations yet.

You can also do each step by hand, but then others can't easily repeat it.

After that, a person has to [check the annotations](#check-the-annotations).

## Folder structure of the logs

The logs are at [logs.naoth.de](https://logs.naoth.de/). From a server of the institute, you find them in
`/vol/repl261-vol4/naoth/logs`.

```text
logs/
    2015-07-17_RC15/
    2016-01-16_MM/
    ...
    2018-06-16_RC18/
        2018-06-18_15-00-00_Berlin United_vs_Austin_half1/
        2018-06-18_15-00-00_Berlin United_vs_Austin_half1-to1/
            # after the 1st timeout, same content as a normal half
        2018-06-18_15-00-00_Berlin United_vs_Austin_half1-to2/
            # after the 2nd timeout
        2018-06-18_15-00-00_Berlin United_vs_Austin_half2/
            extracted/
                1_91_Nao0379/
                2_97_Nao0075/
                3_94_Nao0338/
                4_96_Nao0377/
                5_95_Nao0225/
                    # generated data
                    log.json
                gc.json
                videos.json
            game_logs/
                1_91_Nao0379/
                2_97_Nao0075/
                3_94_Nao0338/
                4_96_Nao0377/
                5_95_Nao0225/
                    # collected with the log stick
                    config.zip
                    game.log
                    nao.info
                    patch_labels.json  
                    ...
            gc_logs/
                    teamcomm_2018-06-18_15-16-19-611_UT Austin Villa_Berlin United_2ndHalf_initial.log
                    teamcomm_2018-06-18_15-21-23-346_UT Austin Villa_Berlin United_2ndHalf.log
                    teamcomm_2018-06-18_15-21-23-346_UT Austin Villa_Berlin United_2ndHalf.log.gtc.json
                    teamcomm_2018-06-18_15-32-25-912_UT Austin Villa_Berlin United_2ndHalf_finished.log
            videos/
                    half2.LRV
                    half2.MP4
                    half2.url
                        # contains a link to a video, for example on YouTube
        2018-06-18_15-00-00_Berlin_United_vs_Austin_half2_penalty/
            # penalty shootout, same content as a normal half
```

The log crawler reads the folder names, so keep to this format:

- **Game:** `<date>_<time>_<team 1>_vs_<team 2>_<part>`. The part is the sixth element when you split the name at `_`.
- **Robot:** `<player number>_<head number>_<robot name>`
- **Comment:** you can add one or two words with a `-` to the event, the game or the robot, for example `2018-06-16_RC18-prepare`,
  `..._half1-test` or `1_91_Nao0379-after-failure`.

## Check the annotations

Open a project and click on **every** row. The preview images are too small to see all mistakes. If you change something, click the blue
**Update** button, or your change is lost.

![Annotations in Label Studio](./img/labelstudio_annotation_overview.png)

### Mark which object is in front

If a robot and the ball overlap, record which one is in front with a
[relation](https://labelstud.io/guide/labeling.html#Add-relations-between-annotations):

1. Click the box **in front**, then the link icon, then the box **behind** it.

    ![Create a relation](./img/labelstudio_relation1.png)

2. Set the name of the relation.

    ![Name the relation](./img/labelstudio_relation2.png)

### Copy annotations to other images

If the automatic annotation failed and nothing moves for a while, you only have to annotate one image. This is an experimental feature of
Label Studio.

1. Annotate the first image. Open it and note the annotation ID in the history on the left.
2. Select all images that should get the same annotation.
3. Click **Propagate Annotation** and enter the ID.

### Mark a project as done

Label Studio thinks a project is done as soon as every image has an annotation. Ours always do, so we mark checked projects with a
script:

```bash
mark_project.py -p <project id>
```

The overview then shows that the project is done:

![A finished project in the overview](./img/labelstudio_done_project.png)

You can only mark a whole project, not a part of it.

!!! gap "Missing content"
    - How to get an account for Label Studio
    - Where to find `mark_project.py`
    - How GoPro videos are prepared
    - Which classes we annotate, with examples of difficult cases
