### docker pull で エラー "unauthorized: incorrect username or password"

`(py36) lambda_headless_chrome_python $ docker login
Authenticating with existing credentials...
Stored credentials invalid or expired
Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com to create one.
Username (mimopapa@gmail.com): mimopa
Password: 
Login Succeeded
(py36) lambda_headless_chrome_python $ docker login`

Username (mimopapa@gmail.com): はメールだとダメで、ユーザーIDを入力する必要がある。