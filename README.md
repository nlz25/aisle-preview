# AISLE preview

[Open the preview](https://nlz25.github.io/aisle-preview/)

The [A edition](https://github.com/nlz25/aisle_web/tree/design/aisle-a/design/explorations/editions/a) lives in the `design/aisle-a` branch of `nlz25/aisle_web`. To refresh this preview after a push, run the **Publish AISLE preview** workflow in this repository. The build logs include the source commit.

The preview serves the five pages, video files, and interactive lab from one origin. The lab requests the viewer in parallel with the experiment data and reuses the same measurements after checking all runs at build time. The production site at [aisle.science](https://aisle.science/) deploys separately.
