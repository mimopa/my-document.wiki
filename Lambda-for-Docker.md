Dockerを使ったLambdaFunctionの作成
事前にDockerfileを作成する

`$ docker build -t lambda_headless_chrome .  
$ docker run -v "${PWD}":/var/task lambda_headless_chrome`



S3 bucket:jdmchandson001
key:deployu_package.zip
※keyは、ファイル名

### S3 Bucketへのアップロード
aws s3 cp deploy_package.zip s3://jdmchandson001

### Lambda_functionの初回作成
aws lambda create-function --region ap-northeast-1 --function-name lambda_headless_chrome_python --runtime python3.6 --role arn:aws:iam::183712592729:role/role-jdmchand-on --code S3Bucket=jdmchandson001,S3Key=deploy_package.zip --handler lambda_function.lambda_handler --memory-size 512 --timeout 300
S3 Bucket経由でアップロードする。

### Lambnda_functionの更新
functionname:lambda_headless_chrome_python
aws lambda update-function-code --function-name lambda_headless_chrome_python --s3-bucket jdmchandson001 --s3-key deploy_package.zip

エラーになる・・・
Message: unknown error: Chrome failed to start: exited abnormally
(Driver info: chromedriver=2.37.544315 (730aa6a5fdba159ac9f4c1e8cbc59bf1b5ce12b7),platform=Linux 4.14.94-73.73.amzn1.x86_64 x86_64)
: WebDriverException
→google-chromeのバージョンに対して、chromedriverのバージョンが古いとエラーなる模様

### serverless-chromiumのダウンロード
$ mkdir -p bin/
$ curl -SL https://github.com/adieuadieu/serverless-chrome/releases/download/v1.0.0-55/stable-headless-chromium-amazonlinux-2017-03.zip > headless-chromium.zip
$ unzip headless-chromium.zip -d bin/
$ rm headless-chromium.zip
https://github.com/adieuadieu/serverless-chrome/releases/download/v1.0.0-55/stable-headless-chromium-amazonlinux-2017-03.zip
$ curl -SL https://github.com/adieuadieu/serverless-chrome/releases/download/v1.0.0-37/stable-headless-chromium-amazonlinux-2017-03.zip > headless-chromium.zip
https://github.com/adieuadieu/serverless-chrome/releases/download/v1.0.0-37/stable-headless-chromium-amazonlinux-2017-03.zip
↑最新版と、ネットで動作した情報のあるバージョン

### chromedriverのダウンロード
$ curl -SL https://chromedriver.storage.googleapis.com/2.9/chromedriver_linux64.zip > chromedriver.zip
$ unzip chromedriver.zip -d bin/
$ rm chromedriver.zip
https://chromedriver.storage.googleapis.com/2.9/chromedriver_linux64.zip
$ curl -SL https://chromedriver.storage.googleapis.com/2.37/chromedriver_linux64.zip > chromedriver.zip
https://chromedriver.storage.googleapis.com/2.37/chromedriver_linux64.zip
↑最新版と、ネットで動作した情報のあるバージョン