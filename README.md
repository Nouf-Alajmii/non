# Fall Detection Inference

This repository provides a simple pipeline to run fall detection inference using an **I3D model** and a **WSAD model**.

---

## 1. Installation

First, install the required Python packages:

```bash
pip install -r requirements.txt
```

If you encounter dependency conflicts, you can use the provided **conda environment file**:
```bash
# Replace 'my-env-name' with your preferred name
conda env create -f environment.yaml -n my-env-name
conda activate my-env-name
```
## 2. Models

Models are stored in the `models/` folder:

- **I3D Model** → `model_rgb.pth`
- **WSAD Model** → `fall_best_model.pkl`

**Note:** The **WSAD model** (`fall_best_model.pkl`) contains the weights obtained from training on the fall detection datasets, while the **I3D model** (`model_rgb.pth`) is used as-is and not trained further.

## 3. Running the Inference

There is the **bash script** which requires **4 arguments**:

- `video_path` → Path to your input `.mp4` video  
- `i3d_model` → Path to the I3D model file (`model_rgb.pth`)  
- `wsad_model` → Path to the WSAD model file (`fall_best_model.pkl`)  
- `output_video` → Path to save the output video with visualization (Optional)

**Example usage:**

```bash
srun python /fall_detection_inference/inference_main.py \
    --video_path=/example_video/T1_6F_Mosque_Falling.mp4 \
    --i3d_model=/fall_detection_inference/models/model_rgb.pth \
    --wsad_model=/fall_detection_inference/models/fall_best_model.pkl \
    --output_video=/fall_detection_inference/output/result_video.mp4
```

## 4. Output Results

At the end of `inference_main.py`, the results are provided in two forms:

### 1. Predicted List of Frames (`pred_results`)

- A list of `0`s and `1`s for **each frame** in the video: `0` → Normal, `1` → Fall  
- The **length** of the list is equal to the total number of frames in the video.

**Example:**  
If `video.mp4` has 10 frames:

```python
pred_results = [0, 0, 0, 0, 0, 0, 0, 0, 1, 1]
```
- First 8 frames → **Normal**  
- Last 2 frames → **Fall**

### 2. Final Label Using Majority Voting (`label`)

- If most frames are `1` → Video is classified as **Fall**  
- If most frames are `0` → Video is classified as **Normal**


## Example Output
```python
Predicted frame labels: [0,0,0,0,0,0,0,0,1,1]
Final video label: Normal
```
## Visualizing Output Video Notes

- This project expects input videos readable by OpenCV. Videos with unsupported codecs may fail in the `visualize_frame_labels` function.
- The issue only affects the **output video with overlaid labels**, not the predictions themselves.
- The output video is written using the `mp4v` codec (`.mp4`). If it does not save correctly, try using a different codec supported by your system or OpenCV.
