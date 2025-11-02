# MICK – Multimodal Intent Recognition through Commonsense Knowledge Extraction

<h1>1. Generate Commonsense Knowledge using VisualCOMET & COMET</h1>

- Firstly, create environment and install dependencies:

```bash
conda create --name mick python=3.6
conda activate mick
pip install torch torchvision torchaudio
pip install transformers
pip install ftfy==5.1
conda install -c conda-forge spacy
python -m spacy download en
pip install tensorboardX tqdm pandas ipython
pip install -r requirements.txt
```

- Prepare COMET (for textual commonsense):

```bash
cd comet-commonsense
bash scripts/setup/get_atomic_data.sh
bash scripts/setup/get_conceptnet_data.sh
bash scripts/setup/get_model_files.sh
python scripts/data/make_atomic_data_loader.py
python scripts/data/make_conceptnet_data_loader.py
```

- Download pre-trained COMET model:  
  [https://drive.google.com/open?id=1FccEsYPUHnjzmX-Y5vjCBeyRt1pLo8FB](https://drive.google.com/open?id=1FccEsYPUHnjzmX-Y5vjCBeyRt1pLo8FB)

- Prepare VisualCOMET (for visual commonsense inference):

```bash
cd ../visual-comet
git clone --recursive https://github.com/jamespark3922/visual-comet.git .
pip install -r requirements.txt
```

- Download VisualCOMET annotations and features:

```bash
mkdir -p data/visualcomet
cd data/visualcomet
wget https://storage.googleapis.com/ai2-mosaic/public/visualcomet/visualcomet.zip
unzip visualcomet.zip

wget https://storage.googleapis.com/ai2-mosaic/public/visualcomet/features.zip
unzip features.zip
```

- Set paths in `visual-comet/config.py`:
  ```python
  VCR_IMAGES_DIR = "/path/to/vcr1images"
  VCR_FEATURES_DIR = "/path/to/features"
  ```

- Generate textual commonsense relations (COMET):

```bash
cd ../../comet-commonsense
mkdir -p input output
# Place your text utterances (one per line) in input/text.txt
python generate_relations.py --input_file input/text.txt --output_dir output/
```

- Generate visual commonsense inferences (VisualCOMET):

```bash
cd ../visual-comet
python scripts/run_generation.py \
  --data_dir data/visualcomet/ \
  --model_name_or_path experiments/image_inference/ \
  --split val \
  --num_beams 5 \
  --output_file output/visualcomet_inferences.json
```

> Make sure your directory structure follows:  
> [https://github.com/MICK/directory.md](https://github.com/MICK/directory.md)

<h1>2. Running MICK</h1>

- Install full MICK requirements:

```bash
cd ../mick
conda create --name mick python=3.8
conda activate mick
pip install -r requirements.txt
```

- Download MIntRec dataset and preprocessed features:

```bash
# MIntRec dataset
https://drive.google.com/drive/folders/18iLqmUYDDOwIiiRbgwLpzw76BD62PK0p


- Run MICK training and evaluation:

```bash
sh scripts/run_mick.sh
```

<h1>3. Directory Structure</h1>

```
MICK/
├── comet-commonsense/
├── visual-comet/
├── shark-mick/
│   ├── datasets/
│   │   └── MIntRec/
│   ├── video_feats.pkl
│   ├── audio_feats.pkl
│   ├── scripts/
│   │   └── run_shark.sh
│   ├── configs/shark.yaml
│   └── requirements.txt
├── input/
│   └── text.txt
└── output/
    ├── comet_relations.json
    └── visualcomet_inferences.json
```

<h1>4. Acknowledgments</h1>

This implementation builds upon:
- [MIntRec](https://github.com/thuiar/MIntRec)
- [VisualCOMET](https://github.com/jamespark3922/visual-comet)
- [COMET](https://github.com/allenai/comet-commonsense)

We thank the authors for open-sourcing their excellent work.

---

For questions, open an issue with detailed logs and data samples.