# ML Winter 2026
 
A 4-week sprint to go from an intro ML course to building, evaluating and shipping real ML projects. Everything here is written from scratch or built hands-on, and each folder has its own README with results and lessons learned.
 
Daily notes live in [LOG.md](LOG.md).
 
## Progress
 
| Week | Theme | Folder | Status |
|------|-------|--------|--------|
| 1 | ML from scratch (NumPy) | [week1-from-scratch](week1-from-scratch/) | In progress |
| 2 | Classical ML + tabular project | [project1-tabular](project1-tabular/) | Not started |
| 3 | Deep learning with PyTorch | [week3-deep-learning](week3-deep-learning/) | Not started |
| 4 | Transformers + capstone | [week4-transformers](week4-transformers/) | Not started |
| - | Kaggle notebooks | [kaggle](kaggle/) | Not started |
 
Capstone: _coming soon (separate repo)_
 
## Setup
 
```bash
git clone https://github.com/ShivamGaikwad10/ml-winter-2026.git
cd ml-winter-2026
 
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
 
jupyter lab
```
 
## Repo structure
 
```
ml-winter-2026/
├── week1-from-scratch/
├── project1-tabular/
├── week3-deep-learning/
├── week4-transformers/
├── kaggle/
├── LOG.md
└── requirements.txt
```
 
## Notes
 
- Datasets and large model files are not committed. Each project README explains how to download them.
- Notebooks are numbered (`01_`, `02_`, ...) so they read in order.
 