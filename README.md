# Multi-View 3D Scene Reconstruction

> 3D scene reconstruction pipeline built from scratch in Python — transforming distorted multi-view RGB images, uncalibrated depth maps, camera intrinsics, and relative poses into a fused metric 3D point cloud.

**Context:**  
Course Project for 3D Computer Vision  
Department of Computer Science, RPTU Kaiserslautern-Landau  

---

## Demo

<p align="center">
  <img src="output/demo.gif" alt="3D Reconstruction Demo" width="700"/>
</p>

*Reconstructed 3D point cloud of the multi-room environment fused from nine camera viewpoints with full RGB color registration. 2026 updated.*

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white" alt="Python 3.11" />
  <img src="https://img.shields.io/badge/NumPy-Vectorized-013243?logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/OpenCV-Geometry%20%26%20I%2FO-5C3EE8?logo=opencv&logoColor=white" alt="OpenCV" /><img src="https://img.shields.io/badge/Open3D-Desktop%20Viewer-000000" alt="Open3D" />
  <img src="https://img.shields.io/badge/Plotly-Interactive%203D-3F4F75?logo=plotly&logoColor=white" alt="Plotly" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white" alt="Docker Compose" />
</p>

📄 **[Project Presentation (2025)](Presentation.pdf)**  

---

## Authors & Contributions

Developed by RPTU Computer Science Master's students (Nov 2024 – Jan 2025, with post-submission dense fusion fix done by Daiana in December 2026):

* **Daiana Tei:**  
  * Lens undistortion engine using Brown's model and bilinear interpolation.  
  * Epipolar geometry and fundamental matrix calculation.
  * Iterative cross-view Feature Matching correspondence algorithm handling. ambiguities, occlusions, degenerate camera pairs.  
  * Single-view metric back-projection pipeline (`sparse_reconstruction.ply`).
  * Final multi-view dense 3D reconstruction fix (`dense_reconstruction.ply`), camera extrinsic inversion fix.
  * Documentation.  
* **Dhruv Kale:**  
  * Projection matrices from world-to-camera poses.
  * Multi-view DLT triangulation solved via Singular Value Decomposition.
  * Sparse 3D estimation. 
* **Ahsan Aftab:**  
  * Scene representation analysis.
  * Initial partial dense cloud prototyping.

---

## Overview

* **Goal:** Reconstruct a metric 3D room point cloud from nine distorted RGB images, nine uncalibrated grayscale depth maps, and relative camera poses.  
* **Core Challenges:** 
  * *Ambiguous Epipolar Geometry:* mismatching on parallel camera axes, solved by implementing an iterative accumulating algorithm with strict ambiguity thresholds to cull bad views.
  * *Missing Metric Scale:* lack of absolute depth, solved by cross-referencing triangulated 3D anchor points directly against local, uncalibrated depth map pixels to compute exact metric multipliers per view.
  * *Vectorized Multi-View Fusion:* slow nested Python pixel loops, replaced with vectorized NumPy back-projection, filtering background and border artifacts.
* **Outcome:** Fused over 1,000,000 surface points into a geometrically aligned, upright 3D point cloud exported to standard PLY format.  

---

## Tech Stack

| | Technologies |
| --- | --- |
| **Language** | Python 3.11 |
| **Numerical & Geometry** | NumPy, SciPy |
| **Image Processing & Plotting** | OpenCV, Matplotlib |
| **3D Visualization** | Open3D (desktop viewer), Plotly (in-notebook) |
| **Environment** | Docker, Docker Compose, JupyterLab, VS Code |

---

## Features

* **Lens Undistortion:**  
  Corrects radial and tangential distortion using Brown's model via inverse mapping and bilinear interpolation, avoiding empty pixel artifacts.  
* **Epipolar Matching:**  
  Constrains 2D correspondence searches to 1D epipolar lines using fundamental matrices derived from calibration and camera poses.  
* **View Filtering:**  
  Rejects parallel camera axes and multiple close candidate points to eliminate false-positive correspondences across similar frames.  
* **SVD Triangulation:**  
  Solves homogeneous projection systems across $N$ camera views using singular value decomposition to establish metric 3D feature coordinates.  
* **Metric Depth Calibration:**  
  Computes exact maximum depth parameters per camera view by cross-referencing triangulated 3D anchor points with local depth map pixels.  
* **World Alignment:**  
  Inverts world-to-camera extrinsic matrices to back-project metric camera coordinates into a shared world frame, followed by a 180-degree upright rotation.  
* **PLY Exporter:**  
  Streams vertex positions and BGR color arrays directly into standard ASCII PLY files without external graphics library dependencies.
* **Dual 3D Visualization:**  
  Interactive WebGL preview directly inside `project.ipynb` (Plotly) plus a standalone full-resolution Open3D viewer (`visualisation_fixed.ipynb`).

---

## Quick Start

### Option A: Run via Docker (Recommended)
The pipeline was fully containerized to guarantee all C++ system dependencies (OpenCV/Open3D) and Python ABIs are configured correctly without local conflicts.

0. **Clone the project:**  
    ```bash
    git clone https://github.com/ThreightEE/3D-Scene-Reconstruction.git
    cd 3D-Scene-Reconstruction
    ```
1. **Start the JupyterLab environment:**
   ```bash
   docker compose up --build
   ```
2. **Open the interface:**  
   Navigate to [http://127.0.0.1:8888/](http://127.0.0.1:8888/) in your browser.
3. **Run the reconstruction:**  
   Double-click `project.ipynb` in the left sidebar. From the top menu, select **Run > Run All Cells**. The pipeline will export `dense_reconstruction.ply` to the root directory and render an interactive 3D WebGL viewer directly inside the notebook.

### Option B: Local Python Environment

```bash
git clone https://github.com/ThreightEE/3D-Scene-Reconstruction.git
cd 3D-Scene-Reconstruction
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Run `project.ipynb` to fuse the views into `dense_reconstruction.ply`.

Run the standalone Open3D viewer script to inspect it: `visualisation_fixed.ipynb`.

---

## Repository Structure

```text
3D-Scene-Reconstruction/
├── data/
│   ├── images/                     # 9 input RGB images with lens distortion
│   ├── depths/                     # 9 uncalibrated depth maps
│   ├── camera_calibration.npy      # Intrinsic matrix parameters and distortion coefficients
│   ├── camera_movement.npy         # 8 relative camera transformation matrices
│   └── given_features.npy          # Detected 2D feature coordinates across all views
├── output/                         # Undistorted RGB images and demo of the result
├── project.ipynb                   # End-to-end pipeline implementation = the engine
├── visualisation_fixed.ipynb       # Open3D viewer for `dense_reconstruction.ply`
├── dense_reconstruction.ply        # Fused multi-view 3D point cloud = the result
├── requirements.txt                # Python dependencies
├── .gitignore
├── Dockerfile                      # Python 3.11 + OpenCV/Open3D/JupyterLab
├── docker-compose.yml              # JupyterLab server with volume
├── .dockerignore                   # Excludes local venv and raw video assets
├── Presentation.pdf                # Course presentation slides (2025)
└── README.md
```

---

## Results & Demo

| Milestone | Description | Output Artifact |
| --- | --- | --- |
| **Lens Undistortion** | Straightened walls and borders across all 9 camera views | `output/0.png` – `output/8.png` |
| **Feature Correspondence** | Full 9x7 matched feature matrix converged in 3 iterations | In-notebook epipolar & match plots |
| **One-View Reconstruction** | Metric-calibrated View 0 point cloud (121k grid samples) | `sparse_reconstruction.ply` |
| **Dense Multi-View Fusion** | Complete 9-view aligned room | `dense_reconstruction.ply`, `output/demo.gif` |

---

## Architecture

### End-to-End Reconstruction Pipeline

```mermaid
flowchart TB
    subgraph Ingestion [1. Input Data]
        direction TB
        RGB["9 Distorted RGB Images"]
        DEPTH["9 Distortion-Free Depth Maps"]
        CALIB["Camera Intrinsics K & Distortion Coefficients"]
        MOT["8 Relative Camera Transforms T_i to i+1"]
    end

    subgraph Preprocessing [2. Undistortion & Geometry]
        direction TB
        UNDIST["Brown's Inverse Mapping & Bilinear Remap"]
        ESS["Essential Matrix E = skew(t) R"]
        FUND["Fundamental Matrix F = inv(K)^T E inv(K)"]
        EPI["Epipolar Line Projection & Ambiguity Culling"]
    end

    subgraph FeaturePipeline [3. Sparse 3D Reconstruction]
        direction TB
        MATCH["Iterative Correspondence Matrix"]
        TRI["SVD Multi-View Triangulation"]
        ANCHOR["Metric 3D Anchor Points"]
    end

    subgraph DensePipeline [4. Dense Fusion & Alignment]
        direction TB
        SCALE["Dynamic Z_max Estimation per View"]
        BACK["Pinhole Back-Projection to Camera Frame"]
        WORLD["World Transformation X_world = inv(T_w2c) X_cam"]
        FLIP["180-Degree X-Axis Upright Rotation"]
        EXPORT["ASCII PLY Point Cloud Serializer"]
    end

    RGB & CALIB --> UNDIST
    MOT & CALIB --> ESS --> FUND --> EPI
    UNDIST & EPI --> MATCH
    MATCH --> TRI --> ANCHOR
    ANCHOR & DEPTH --> SCALE
    SCALE & UNDIST --> BACK --> WORLD --> FLIP --> EXPORT
```

### Coordinate Frame Transformation Flow

```mermaid
flowchart LR
    A["Raw Pixel (u, v) & Depth d"] -->|"Intrinsics K & Z_max"| B["Camera Frame (X_c, Y_c, Z_c)"]
    B -->|"Inverse Extrinsics inv(T_w2c)"| C["Raw World Frame (View 0)"]
    C -->|"Rotation R_x(180°)"| D["Upright World Frame (+Y Up)"]
```

### Pipeline Module Structure (UML)

```mermaid
classDiagram
    class CameraCalibration {
        +float focal_length_px
        +float[] principal_point
        +float[] distortion_param
        +ndarray K
    }

    class UndistortionStage {
        +undistort_image_inverse_sampling(image, file_name, K, coeffs) ndarray
    }

    class EpipolarMatcher {
        +float ambig_param
        +get_transformation_matrices(view_idx) list~ndarray~
        +get_essential_matrix(R, t) ndarray
        +get_fundamental_matrix(E, K) ndarray
        +match_feature(feature, targets, F, threshold) tuple
        +find_missing_correspondences(view_idx) void
    }

    class MultiviewTriangulator {
        +get_projection_matrix(K, view_index) ndarray
        +multiview_triangulation(features_matrix, proj_matrices) list~ndarray~
    }

    class DenseFusionStage {
        +list~float~ z_max_per_view
        +ndarray R_upright
        +calibrate_view_depths(points_3d, depth_maps, T_w2c_all) list~float~
        +fuse_multiview_cloud(undistorted_paths, depth_maps, T_w2c_all) tuple
        +ply_creator(points_3d, bgr_colors, filename) void
    }

    CameraCalibration --> UndistortionStage : provides K & coeffs
    CameraCalibration --> EpipolarMatcher : provides K
    UndistortionStage --> EpipolarMatcher : undistorted RGB views
    EpipolarMatcher --> MultiviewTriangulator : 9x7 correspondence matrix
    MultiviewTriangulator --> DenseFusionStage : metric 3D anchor points
    UndistortionStage --> DenseFusionStage : undistorted BGR colors

```

### Data & Artifacts (ERD)

```mermaid
erDiagram
    CAMERA_CALIBRATION ||--o{ CAMERA_VIEW : "calibrates"
    CAMERA_VIEW ||--o{ RELATIVE_POSE : "transitions_to"
    CAMERA_VIEW ||--o{ FEATURE_OBSERVATION : "contains"
    LANDMARK_3D ||--o{ FEATURE_OBSERVATION : "projects_to"
    CAMERA_VIEW ||--o{ POINT_CLOUD_VERTEX : "back_projects"

    CAMERA_CALIBRATION {
        float focal_length_px
        float principal_point_y
        float principal_point_x
        array distortion_coeffs_5
    }

    CAMERA_VIEW {
        int view_id PK
        string rgb_distorted_path
        string rgb_undistorted_path
        string depth_map_path
        float recovered_z_max
    }

    RELATIVE_POSE {
        int step_id PK
        int from_view_id FK
        int to_view_id FK
        matrix transform_4x4
    }

    FEATURE_OBSERVATION {
        int view_id FK
        int landmark_id FK
        int pixel_row_v
        int pixel_col_u
        bool is_visible
    }

    LANDMARK_3D {
        int landmark_id PK
        float world_x
        float world_y
        float world_z
    }

    POINT_CLOUD_VERTEX {
        int vertex_id PK
        int source_view_id FK
        float x
        float y
        float z
        uchar red
        uchar green
        uchar blue
    }

```

---

## Mathematical Formulation

* **Brown-Conrady Distortion Model:**  

$$
\begin{aligned}
x' &= x (1 + k_1 r^2 + k_2 r^4 + k_3 r^6) + 2 p_1 x y + p_2 (r^2 + 2x^2) \\
y' &= y (1 + k_1 r^2 + k_2 r^4 + k_3 r^6) + p_1 (r^2 + 2y^2) + 2 p_2 x y
\end{aligned}
$$

* **Epipolar Line Constraint:**  

$$
E = [t]_\times R, \qquad F = K^{-T} E K^{-1}, \qquad l' = F x
$$

* **Linear Triangulation via SVD:**  

$$
A X = 0, \qquad A = \begin{bmatrix} x_i P_i^{(3)} - P_i^{(1)} \\ y_i P_i^{(3)} - P_i^{(2)} \end{bmatrix}, \qquad X = V_{[:,-1]}
$$

* **Pinhole Back-Projection to Camera Coordinates:**  

$$
Z = \frac{d}{255} \cdot Z_{\max}, \qquad X = \frac{(u - c_x) Z}{f_x}, \qquad Y = \frac{(v - c_y) Z}{f_y}
$$

* **Euclidean World Space Transformation:**  

$$
\begin{bmatrix} X_w \\ Y_w \\ Z_w \\ 1 \end{bmatrix} = T_{W \to C}^{-1} \begin{bmatrix} X_c \\ Y_c \\ Z_c \\ 1 \end{bmatrix}, \qquad P_{\text{upright}} = R_x(\pi) P_w
$$
