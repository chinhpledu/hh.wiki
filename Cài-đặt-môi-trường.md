Cài đặt môi trường 

Cài đặt docker : Mac :  https://docs.docker.com/docker-for-mac/

                 Windows : https://docs.docker.com/docker-for-windows/

Sau đó start Docker


Cài đặt docker-composer : 

    curl -L https://github.com/docker/compose/releases/download/VERSION_NUM/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose

    chmod +x /usr/local/bin/docker-compose

test version : docker-compose --version


Sau sau đó clone project này về : 

mkdir work 

cd work 

git clone https://github.com/chinhpledu/hh.git hh 

cd hh 

docker-compose up -d 

Sau khi chạy xong:

docker ps 

Sẽ thấy có 2 container là mysql và hh_chat đang chạy :

CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES

Để vào 1 container nào đó : 

docker exec -it {container id} bash 

Ví dụ : 

  docker exec -it 4673edae64aa bash 
 
