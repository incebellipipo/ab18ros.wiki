## Workspace oluşturma

ROS kurulumunu tamamladıktan sonra yapmamız gereken şey bir adet workspace oluşturmak.Workspace'ler yardımı ile aynı bilgisayar üzerinde farklı projeler ile çalışabiliyor her bir workspace'in altına farklı farklı bir çok package kurabiliyoruz.

Şimdi bir workspace oluşturmak için:
1. Öncelikle istediğimiz bir workspace ismi ile dizin oluşturmalı.
2. Sonra o dizine gitmeli.
3. Daha sonra **catkin_make** komutunu çalıştırmalıyız.

Bu örnekte isim olarak **catkin_ws** kullanılmış.

     $ mkdir -p ~/catkin_ws/src
     $ cd ~/catkin_ws/
     $ catkin_make

Bu işlemlerden sonra Linux shell'ine workspace'imizi kaynak olarak göstermeliyiz.Ayrıca Bu işlemi her sistem açılışında tekrarlamamak için komutu **.bashrc**'ye yollayalım._(zsh kullanıcıları "bash" olan kısımları "zsh" olarak değiştirmelidir)_

    $ source devel/setup.bash 
    $ echo "source devel/setup.bash" >> ~/.bashrc

Son olarak kotrol amacı ile **ROS_PACKAGE_PATH** değişkenini kontrol edelim

    $ echo $ROS_PACKAGE_PATH

Eğer çıktımız **/home/youruser/catkin_ws/src:/opt/ros/kinetic/share** bu şekilde ise başarılı bir şekilde workspace oluşturmuşuz demektir.

## Package oluşturma

Workspace'imizi oluşturduktan sonra yapmamız gereken şey package oluşturmak.Burada ki hiyerarşiyi daha iyi tanımlamak gerekirse: üzerinde çalıştığımız robotları workspace'ler ile bu; bir robotun içerisinde ki farklı işleri yapan(örneğin sensörler) her bir birimi package'ler ile ifade ediyoruz veya ayırıyoruz.

Bir package oluşturmak için yapmamız gereken ilk iş package'ı oluşturacağımız workspace'in /src dizinine gitmek.

    $ cd ~/catkin_ws/src

Ardından **catkin_create_pkg** komutunu kullanarak bir package oluşturmak.

    $ catkin_create_pkg beginner_tutorials std_msgs rospy roscpp

Burada **beginner_tutorials** package'ın ismi ardından gelen **std_msgs rospy roscpp** ise bağımlılıkları oluyor.

Daha sonra package'i build etmek için önce bir dizin geri çıkıyoruz.Sonra **catkin_make** komutunu çalıştırıyoruz.Bu sayede package'ımız kullanıma hazır hale geliyor.

    $ cd ~/catkin_ws
    $ catkin_make

Burda önemli kısımlardan biri package'larımızda yaptığımız her değişiklik için bu build işlemini tekrar etmek yani **catkin_make'i** çalıştırmak.


