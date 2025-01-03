command

docker ps   --> มีคอนเทนเนอร์ตัวไหนบ้างที่รันอยู่

docker ps -a --> เพื่อตรวจสอบสถานะ docker

docker start web  --> เพื่อ start container ชื่อ web

docker stop web  --> เพื่อ stop container ชื่อ web

docker kill web  --> เพื่อ stop container แบบส่ง signal kill 

docker rm web  --> เพื่อ remove ทิ้งแล้วเราจะได้ทรัพยากรกลับมา

docker run --name web -p 8000:80 -d nginx   -->   --name ตั้งชื่อ,  -d รัน background image name

docker start web --> ทำการ start container web

docker exec -it web bash  --> remote เข้าไปที่เครื่อง web

apt-get update && apt-get install vim  --> install โปรแกรท vim


***

git clone https://github.com/KarnYong/react-basic


***

docker build --tag react-basic:0.1 .  --> สร้าง image มี tag 0.1, image ชื่อ react-basic