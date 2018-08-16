# Google Colaboratoryを使った画像解析実行環境の構築

## Google Colaboratory
https://colab.research.google.com/notebooks/welcome.ipynb  

## google-drive-ocamlfuseのインストール
```
!apt-get install -y -qq software-properties-common python-software-properties module-init-tools
!add-apt-repository -y ppa:alessandro-strada/ppa 2>&1 > /dev/null
!apt-get update -qq 2>&1 > /dev/null
!apt-get -y install -qq google-drive-ocamlfuse fuse  
```

## OpenCVのインストール
```
!apt-get install build-essential
!apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
!apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
```

## Tesseract OCRのインストール
```
!apt-get -y install tesseract-ocr
!apt-get -y install libtesseract-dev
```
## Colab用のAuth token作成
```
from google.colab import auth
auth.authenticate_user()
```

## Drive FUSE library用のcredential生成
```
from oauth2client.client import GoogleCredentials
creds = GoogleCredentials.get_application_default()
import getpass
!google-drive-ocamlfuse -headless -id={creds.client_id} -secret={creds.client_secret} < /dev/null 2>&1 | grep URL
vcode = getpass.getpass()
!echo {vcode} | google-drive-ocamlfuse -headless -id={creds.client_id} -secret={creds.client_secret}
```

## drive/ を作り、そこにGoogle Driveをマウントする
```
!mkdir -p drive
!google-drive-ocamlfuse drive
```