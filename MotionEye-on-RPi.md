sudo modprobe bcm2835-v4l2 #to make RPi camera appear as /dev/video0

curl -sSL https://get.docker.com | sh #[https://www.raspberrypi.org/blog/docker-comes-to-raspberry-pi/](https://www.raspberrypi.org/blog/docker-comes-to-raspberry-pi/)
(sudo usermod -aG docker pi)
docker pull ccrisan/motioneye:master-armhf