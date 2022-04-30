### 1. test용 API 작성 
- `GET` http://localhost:7777/practice 
### 2. run_practice.py 생성 
- flask app을 export하는 역할  
```python
from webapp import create_app
app = create_app()
```

### 3. 실행 
  - `gunicorn --bind 0.0.0.0:7777 run_webapp:app`
  - run_webapp : 모듈 이름 
  - app : 파일 내의 wsgi app 이름 
  - localhost:7777 소켓에 연결 한다는 뜻 

### 4. worker 2개로 실행해 보기 
- `gunicorn --workers=2 'test:create_app()'`
- worker 2개로 실행 
- worker 가 cpu 수 * (2-3개) 정도가 좋다고 함


### 5. config file 로 실행해보기 
- `gunicorn -c gunicorn.conf.py`
- gunicorn.conf.py
```python
import multiprocessing

bind = "0.0.0.0:7777"
wsgi_app="run_webapp:app"
workers = multiprocessing.cpu_count() * 2 + 1
```




### 참고 
[Deploy a Flask App Using Gunicorn to App Platform | DigitalOcean Documentation](https://docs.digitalocean.com/tutorials/app-deploy-flask-app/)

[How To Serve Flask Applications with Gunicorn and Nginx on Ubuntu 18.04 | DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-18-04)