react nginx

98서버 student
npm student로 사용(root 아님)

react build후 경로기억함

/data/udu/react_plot/test_plot/my-app/build

nginx 설정파일

sudo nano /etc/nginx/sites-available/myapp.conf

server {

  listen {포트번호};

  location / {

    root   /data/udu/react_plot/test_plot/my-app/build;

    index  index.html index.htm;

    try_files $uri /index.html;

  }
}

심볼릭링크 설정
sudo ln -s /etc/nginx/sites-available/myapp.conf /etc/nginx/sites-enabled/myapp.conf

sudo systemctl restart nginx

sudo systemctl status nginx


참조
#https://www.hanumoka.net/2019/12/29/react-20191229-react-nginx-deploy/ 



