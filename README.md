# SimNet++: From Real Captures to Physically Interactive Worlds

Quan Meng, Snehal Jauhri, Angela Dai · Technical University of Munich

[Paper](https://arxiv.org/abs/2612.13621) · [Project page](https://kaldir.vc.cit.tum.de/simnetpp) · [Video](https://youtu.be/8OmgbEpPqBw)

![SimNet++: an input video, its simulation twin with physical attributes, articulated parts and robot simulation, and the 1,006 scenes](assets/teaser.jpg)

Real scenes capture how people use space through small objects, movable parts, and cluttered arrangements shaped by their interactions.
Reconstructing these scenes requires recovering the detailed geometry as well as physical structure reflecting these complex arrangements in these real observations.
We introduce SimNet++, a dataset reconstructed from all 1006 ScanNet++ scenes as physically interactive twins, with instance, part, articulation, material, and physical property annotations.
From a multi-view image capture of a scene, we reconstruct it as an editable, part-based scene program.
The scene programs are constructed by multimodal LLM agents orchestrated to create reusable part-based object programs specifying objects, parts, joints, and physical properties.
To achieve accurate alignment to the real observations, we introduce a part-aware geometric alignment to fit rigid alignment, joint states, and local nonrigid corrections.
To produce physically interactive reconstructions, we use observation-grounded physical refinement, combining visual, geometric, and physical checks to guide reconstruction at both object and scene levels, addressing penetration, instability, and articulation motion.

## Code

Coming soon.

## Citation

```bibtex
@article{meng2026simnetpp,
  title   = {SimNet++: From Real Captures to Physically Interactive Worlds},
  author  = {Meng, Quan and Jauhri, Snehal and Dai, Angela},
  journal = {arXiv preprint arXiv:2612.13621},
  year    = {2026}
}
```
