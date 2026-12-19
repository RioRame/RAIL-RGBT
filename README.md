# RAIL-RGBT

**A Dataset for Railway RGB-T Detection Under Coarse Alignment**

RAIL-RGBT is a train-mounted visible–thermal dataset for long-range railway object detection. Coarse registration preserves differences in object position and visibility across the two modalities. Each paired instance has a bounding box for each modality, a shared instance ID, and a track-intrusion label. These annotations support the study of how fusion methods use complementary observations when objects differ in position or visibility across views.

[Download](#download) · [Data format](#data-format) · [Official splits](#official-splits) · [License](#license) · [Citation](#citation)

![Thermal and visible image pairs showing depth-dependent box offsets and differences in object visibility](assets/cross-modal-differences.png)

*In the top pair, the distant pedestrian has a larger cross-modal offset than pedestrians near the registration reference plane. In the bottom pair, object visibility varies between thermal and visible imaging inside a tunnel at night.*

## Download

Download `RAIL-RGBT.zip` from either of the following sources.

| Download source | Link | Extraction code |
| --- | --- | --- |
| BaiduYun | [Download](https://pan.baidu.com/s/15rlSjqCm3wV3GmzaRgl8hg?pwd=ztwu) | `ztwu` |
| Google Drive | [Download](https://drive.google.com/file/d/1UYkFYvRTeURbTALbwajEiNKoFINWLCmm/view?usp=sharing) | |

Extract the ZIP archive to obtain the dataset directory. The [official frame lists](#official-splits) are also available in this repository.

## Dataset

| Property | Value |
| --- | --- |
| Paired images | 9,376 visible–thermal pairs at 640 × 512 pixels |
| Acquisition | 125 clips across 10 railway scenes |
| Camera-to-object placement distance | 250–500 m |
| Object categories | 20, including people, railway and road vehicles, and trackside objects |
| Annotations | 102,708 bounding boxes per modality with paired instance IDs and binary track-intrusion labels |
| Conditions | Daytime, nighttime, tunnels, and shadowed areas |

### Object categories

| COCO category ID | Category | Boxes per modality |
| ---: | --- | ---: |
| 1 | `person` | 35,504 |
| 2 | `foam_box` | 5,664 |
| 3 | `foam_paper` | 20,650 |
| 4 | `carton` | 8,657 |
| 5 | `tire` | 3,471 |
| 6 | `bucket` | 2,393 |
| 7 | `gasoline_drum` | 5,615 |
| 8 | `safety_helmet` | 2,569 |
| 9 | `bag` | 2,039 |
| 10 | `sleeper` | 5,668 |
| 11 | `electric_bicycle` | 92 |
| 12 | `tricycle` | 324 |
| 13 | `car` | 1,818 |
| 14 | `locomotive` | 3,663 |
| 15 | `dog` | 720 |
| 16 | `stone` | 194 |
| 17 | `bicycle` | 140 |
| 18 | `plastic_crate` | 413 |
| 19 | `traffic_cone` | 718 |
| 20 | `carriage` | 2,396 |
| | **Total** | **102,708** |

![Visible and thermal examples from all ten acquisition scenes](assets/scene-examples.png)

*Paired views from the ten acquisition scenes, which include straight tracks, curves, crossings, and areas inside and outside tunnels.*

## Data format

Use the following layout for the dataset directory after extraction.

```text
RAIL-RGBT/
├── Images/
│   ├── Visible/                  # Visible PNGs
│   └── Infrared/                 # Thermal PNGs
├── Annotations/
│   ├── Visible/                  # Per-image XML for visible images
│   ├── Infrared/                 # Per-image XML for thermal images
│   ├── coco_visible.json
│   └── coco_infrared.json
├── Splits/                       # Official train, validation, and test frame lists
├── crop/                         # Crop windows in the visible reference image
└── tform/                        # Affine transforms from thermal to visible coordinates
```

- **Image pairs.** The eight-digit filename stem encodes the scene, clip, and frame-pair indices. For example, `01010001` identifies scene 01, clip 01, frame pair 0001. Open `Images/Visible/01010001.png` and `Images/Infrared/01010001.png` to load the two views.
- **Paired boxes.** Join the two full COCO files on `annotations[].id` to match the same instance across views. Each modality supplies its own `bbox` in COCO `[x, y, width, height]` format. Per-image XML files follow the Pascal VOC convention.
- **Track intrusion.** Read `intrusion_state` from the full COCO files or the XML files. A value of `1` indicates intrusion and `0` indicates non-intrusion. The paired boxes share a single label based on review of both views.
- **Registration.** The released pairs are already coarsely registered and cropped. The workbooks in `tform/` record the affine transforms, and those in `crop/` record the corresponding crop windows.

<details>
<summary>See paired boxes and track-intrusion labels</summary>

![Visible and thermal annotations with shared numeric instance IDs](assets/paired-annotations.png)

*The same object ID links the visible and thermal boxes.*

![An annotated railway scene showing the track region and objects with intrusion and non-intrusion labels](assets/track-intrusion.png)

*The blue overlay marks the track region. Red boxes indicate intrusion, and green boxes indicate non-intrusion.*

</details>

## Official splits

Each acquisition clip belongs to one split. All three splits cover the ten scenes and all 20 categories. Each list contains one frame-pair ID per line and applies to both modalities. Use these frame lists with the full COCO files or per-image XML files for the 20-category dataset.

| Split | Frame list | Image pairs | Clips | Boxes per modality |
| --- | --- | ---: | ---: | ---: |
| Train | [train.txt](splits/train.txt) | 5,628 | 68 | 61,850 |
| Validation | [val.txt](splits/val.txt) | 1,865 | 30 | 20,098 |
| Test | [test.txt](splits/test.txt) | 1,883 | 27 | 20,760 |
| Total |  | 9,376 | 125 | 102,708 |

## License

The RAIL-RGBT dataset, including the paired images, annotations, split lists, and registration and crop metadata, is licensed under the [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/) license. You may use, share, and adapt the dataset for non-commercial purposes with appropriate attribution, a link to the license, and an indication of any modifications. See the [full license text](LICENSE).

## Citation
