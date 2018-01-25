Gazebo modellerini internetten indirmek için [şu repodaki](https://github.com/incebellipipo/ros-install-script) betiği kullanacağız.

    $ cd
    $ curl https://raw.githubusercontent.com/incebellipipo/ros-install-script/master/get_gazebo_models.sh | bash -s

Sistemin çalışıp çalışmadığını test etmek için ise

    $ roslaunch gazebo_plugins multi_robot_scenario.launch

komutunu çalıştırın. Önünüze çıkan ekranda iki adet robot görüyorsanız sistem hazır demektir.