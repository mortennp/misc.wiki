sudo modprobe bcm2835-v4l2 #to make RPi camera appear as /dev/video0

curl -sSL https://get.docker.com | sh #[https://www.raspberrypi.org/blog/docker-comes-to-raspberry-pi/](https://www.raspberrypi.org/blog/docker-comes-to-raspberry-pi/)
(sudo usermod -aG docker pi)
sudo docker pull ccrisan/motioneye:master-armhf

sudo docker run --name="motioneye" \
    -p 8765:8765 \
    --hostname="motioneye" \
    -v /etc/localtime:/etc/localtime:ro \
    -v /home/pi/Documents/motioneye/conf:/etc/motioneye \
    -v /home/pi/Documents/motioneye/media:/var/lib/motioneye \
    --restart="always" \
    --detach=true \
    --device=/dev/video0 \
    ccrisan/motioneye:master-armhf