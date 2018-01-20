ROS kurulumunu dilerseniz [bu wiki sayfasından](http://wiki.ros.org/kinetic/Installation) veya dilerseniz [bu repodaki](https://github.com/incebellipipo/ros-install-script) yükleme betiği ile yapabilirsiniz. _Bazı hatalarla karşılaşıyorum betik üzerinde, bulduğunuz hataları bildirirseniz düzeltebilirim._

## Hazır Betik İle

    $ cd
    $ bash <(wget -O- https://raw.githubusercontent.com/incebellipipo/ros-install-script/master/ros_install.bash) ros_ws kinetic


Yukarıda yazılmış olan betik bloğunu terminalinizde çalıştırdıktan sonra yükleme başlayacaktır. Size ROS'un hangi paketini kurmak istediğinizi sorduğu zaman (1) yanıtını verin. Bu `ros-kinetic-desktop-full` paketinin yüklemeyi seçtiğinizi belirticektir. Ortalama bir internet bağlantısı ve ortalama bir dizüstü bilgisayar ile işlem yaklaşık 1 saat sürmektedir. Yarıda kesilmiş yükleme sonrasında betiği tekrar çalıştırmanızda bir sorun olmayacaktır.

### Yükleme Sonrası

Yüklemenin başarılı olup olmadığını test etmek için 

    $ roscore

komutunu çalıştırın. Çıktının aşağıdaki gibi olması beklenmektedir:

    ... logging to /home/cem/.ros/log/e838a0d4-f71a-11e7-b0f4-40e230d24356/roslaunch-16442.log
    Checking log directory for disk usage. This may take awhile.
    Press Ctrl-C to interrupt
	Done checking log file disk usage. Usage is <1GB.

    started roslaunch server http://localhost:33356/
    ros_comm version 1.12.12


    SUMMARY
    ========

    PARAMETERS
     * /rosdistro: kinetic
     * /rosversion: 1.12.12

    NODES

    auto-starting new master
    process[master]: started with pid [16455]
    ROS_MASTER_URI=http://localhost:11311/

    setting /run_id to e838a0d4-f71a-11e7-b0f4-40e230d24356
    process[rosout-1]: started with pid [16468]
    started core service [/rosout]

### Sorun Denetleme

Eğer komutunuzun çıktısı yukarıda belirtildiği gibi değil ise

1. Kullandığınız kabuk oturumunun kullanıcı profilini yükleyen rc dosyasını
2. Paket yöneticisi kullanarak paketlerin düzgünce yüklenip yüklenmediğini
3. Catkin çalışma ortamının derlenip derlenmediğini

Kontrol etmelisiniz.

#### 1. RC Dosyası problemi

    $ tail -n 10 .${SHELL##*/}rc

komutunun çıktısının içerisinde `source ~/catkin_ws/devel/setup.bash` gibi satır olmalıdır. _Source edilen dosyanın uzantısı kullanıcının varsayılan kabuk oturumuna göre değişiklik göstericektir, `setup.zsh` gibi._ Eğer bu satır yok veya hatalı ise

    $ echo "source ~/catkin_ws/devel/setup.${SHELL##*/}" | tee -a .${SHELL##*/}

komutunu çalıştırarak *shell-rc* dosyasının son satırına ekleyiniz ve kontrolleri tekrar gerçekleştiriniz.

#### 2. Hatalı Yükleme

    $ dpkg -s "ros-kinetic-desktop-full" | grep Status

komutunu girerek kontrol ediniz. Paket için yüklü değil deniliyorsa sizi wiki sayfasının başına alalım, Yüklemeye baştan başlamalısınız :smile: 

#### 3. Catkin Ortamının Derlenmemesi
Bu hata oluştuğu zaman yeni açılan terminallerde genellikle aşağıdaki hata mesajı gelir.

    source: no such file or directory: /home/bob/catkin_ws/devel/setup.bash

ROS yüklemesini ilk başlığın altındaki gibi yapıldığının ön kabulü ile dosyaların yerlerini kontrol edeceğiz.

    $ test -f ~/catkin_ws/devel/setup.bash || echo "Dosya bulunamadi"

Eğer yukarıdaki komut bize setup betiklerinin orada olduğunu söylüyorsa problem buradan kaynaklanmıyordur. Eğer dosya bulunamadıysa:

    $ cd ~/catkin_ws
    $ mkdir -p ~/catkin_ws/src
    $ catkin_make

Eğer `catkin_make` komutu bulunamazsa yüklemenizi kontrol etmelisiniz.
Bu adımların ardından problemler çözülmüş olmalı.




