## MacにAnacondaをインストール
### 1.pyenvのインストール
`rew install pyenv`

`if which pyenv > /dev/null; then eval "$(pyenv init -)"; fi`

### 2.anacondaのインストール
`pyenv install anaconda3-5.1.0

pyenv local anaconda3-5.1.0`

### 3.仮想環境の作成
#### 下記はpython3.5ベースのanaconda環境を構築
`conda create -n py35 python=3.5 anaconda
conda info -e # 確認`

### 4.仮想環境の有効化
`conda activate py35`

### 5.仮想環境の無効化
`conda deactivate`

### 6.不要になったら削除
`conda remove -n py35 --all`