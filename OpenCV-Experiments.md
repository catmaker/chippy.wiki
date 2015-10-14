On Intel Edison running debian jessie:
mjpg_streamer built

apt-get install libcv-dev libopencv-photo-dev libopencv-contrib-dev
git clone https://github.com/ariandyy/bgsubtract.git
cd bgsubtract/
make bgsubtract2

$ ./bgsubtract2 /tmp/out.mjpg -bgs > /dev/null &
$ /usr/local/bin/mjpg_streamer -i "/usr/local/lib/input_file.so -f /tmp/" -o "/usr/local/lib//output_http.so -n -p 8081 -w /usr/local/www" &

