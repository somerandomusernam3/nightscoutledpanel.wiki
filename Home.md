* Get a Raspberry Pi Zero WH
* Get a MAX7219 8x8 Matrix Display (something like this: https://elektronicavoorjou.nl/product/max7219-8x8-matrix-display-module-rood/)

* Install the drivers on Rpi Zero WH
* git clone https://github.com/rm-hull/max7219.git
* sudo python max7219/setup.py install

* Do the correct wiring
![](https://raspi.tv/wp-content/uploads/2013/08/Led-Matrix-e1376983194498.jpg)

* Clone this repo
* git clone https://github.com/somerandomusernam3/nightscoutledpanel

* Add your Nightscout's instance URL into run1.sh

* Add the cron.sh file into your crontab (crontab -e)
* `* * * * * /home/pi/cron.sh >/dev/null 2>&1`