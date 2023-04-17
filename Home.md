# Welcome to the eeg-notebooks wiki!

## Installation 
```
conda create -y -n eeg_experiments python=3.7 wxpython
conda activate eeg_experiments
```

go to the updated package folder

```
git clone https://github.com/xuetengcode/eeg-notebooks.git
cd <to eeg-nootbooks folder>
pip install -e .
```

Then, turn on your device 
```
eegnb runexp -ip
```