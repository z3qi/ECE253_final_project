# Lens Flare Removal and Motion Deblurring for Edge Detection at Night

ECE 253 final project, UC San Diego. Team Edge: Zishan Qi, Zitong Wang.

We remove lens flare and motion blur from night photos and measure how much the Canny edges improve compared with a clean photo of the same scene.

## Files

- `ECE253_Flare_Removal_final.ipynb`: flare removal (inpainting, our method, Flare7K++), tuning and evaluation on Flare7K++
- `ECE253_Motion_Blur.ipynb`: deblurring (Wiener, Night RL, NAFNet), evaluation on RealBlur-J
- `FBT_real.ipynb`: tests on our photos (flare, blur, and both in either order)
- `ECE253_Synthetic_Blur.ipynb`: builds the semi-synthetic set (real flare, simulated blur)
- `FBT_syn.ipynb`: the same tests on the semi-synthetic set
- `images_for_253/`: our 27 night scenes, 4 shots each (`gt` clean, `f` flare, `mb` blur, `both`)
- `slides/`: progress-update and final presentations
- `report.pdf`: final report
- `old/`: earlier versions, kept for reference

## How to run

1. `pip install -r requirements.txt`
2. Run the notebooks in the order listed above, from the folder that contains `images_for_253/`.

ECE253_Synthetic_Blur.ipynb uses the aligned photos saved by section 2 of FBT_real.ipynb (ECE253/results_flare_blur/prepared/), so run FBT_real.ipynb first. The notebooks download Flare7K++, the model weights and the NAFNet checkpoint themselves. A GPU is recommended.
