## Virtualbox kurulumu

Virtualbox kurulumu için öncelikle [bu sayfadan](https://www.virtualbox.org/wiki/Downloads) kullandığınız işletim sistemine göre Virtualbox kurulum dosyasını indirin ve kurun.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/1.png)

Yükleme işleminden sonra Virtualbox'u açın.Aşağıda ki gibi bir menü ile karşılaşacaksınız.Tabiki daha önce makina yüklemediğiniz için solda ki liste sizde boş görünüyor olmalı.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/2.png)

Bu işlemden sonra sıra makine eklemeye geldi.Bunu yapmak için sol üstte **new** butonuna tıklıyoruz.Bizden makine için bir isim girmemizi istiyor ben aşağıda ki şekilde ayarlamalarımı yapıyorum.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/3.png)

İlerliyoruz ve bizden makine için kullanabileceği maksimum ram miktarını girmemizi istiyor.Ram miktarını belirtip devam ediyoruz.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/4.png)

Burada yeni bir sanal disk oluşturmak isteyip istemediğimizi soruyor.**Create a virtual hard disk now** diyoruz.Ardından ise bu diskin filetype'ını soruyor **VDI**'yı seçiyor ve devam ediyoruz.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/5.png)

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/6.png)

Daha sonra bize bu diskin boyutunu dinamik olarak mı yoksa statik olarak mı ayarlayım diye soruyor.Dinamik olması her zaman daha avantajlı bu yüzden dinamik seçeneğini seçip devam ediyoruz.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/7.png)

Ve son olarak bize diskin boyutunu soruyor.30 gb veriyorum ve diski oluşturuyorum.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/8.png)

Virtualbox'ta solda ki listeye artık yeni oluşturduğumuz sistemin belirttiğimiz isim ile gelmiş olması gerekiyor.Şimdi yapmamız gereken bazı ayarlamar mevcut.Bunları yapmak için yukarıda bulunan **settings** menüsüne tıklıyoruz.Öncelikle ilk yapmanız gereken eğer imkanınız varsa **CPU** sayısını ve **video memory** değerini arttırmak.Bu performansı bir miktar arttıracaktır.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/9.png)

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/10.png)

Bu işlemden sonra yapacağımız ilk şey [buradan](https://www.ubuntu.com/download/desktop) Ubuntu .iso dosyasını **(Dikkat 1.5 gb)** indirmek.Daha sonra storage menüsüne gelerek IDE ile makineye bir adet dvd sürücü bağlıyoruz.Bize istersek hemen şimdi dvd sürücüye bir disk takabileceğimizi söylüyor bizde **choose disk** diyor ve Ubuntu **.iso** dosyamızı seçiyoruz.Ardından ayarlar menüsünü kapatıp ana menüye dönüyor ve yukarıdan **start** butonuna tıklıyoruz.Ve açılışta Ubuntu'nun yükleme ekranı bizi karşılıyor.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/11.png)

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/12.png)

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/13.png)

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/14.png)

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/15.png)

Şimdi Ubuntu kurulumuna geçebiliriz.

## Ubuntu Kurulumu

Önce istediğimiz dili seçelim ardındansa **Install Ubuntu** diyelim.

Daha sonra bize kurulum esnasında güncellemeleri indireyim mi ve üçüncü parti yazılımları kurayım mı diye iki soru yöneltiyor.Eğer internet bağlantınız varsa iki seçeneğide işaretlemeniz tavsiye edilir ama bu işlemleri kurulumdan sonra da yapabilirsiniz.İnternet bağlantı ayarlarını ise sağ üstteki butondan ayarlayabilirsiniz.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/16.png)

Daha sonra disk bölümleme ekranı karşımıza çıkıyor ama zaten sanal kurulumda bölümlemenin bir mantığı olmadığı için **Erase disk and install Ubuntu** ile direk devam ediyoruz.Ardından çıkan mini bir disk bölümleme uyarı penceresinide geçiyoruz.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/17.png)

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/18.png)

Ardından saat ayarlaması için nerede bulunduğumuzu soruyor **Istanbul**'u seçiyoruz ve devam ediyoruz.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/19.png)

Sırada klavye düzen ayarları var sadece **Turkish** olanı seçiyoruz bu standart **Q** klavye anlamına geliyor.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/20.png)

Son olarak ismimizi ,bilgisayarın ismini ve kullanıcı adımız ile parolamızı giriyoruz.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/21.png)

Ve kurulum başlıyor...

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/22.png)

Kurulum tamamlandıktan sonra ise bizi bir yeniden başlatın uyarısı karşılıyor.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/23.png)

Yeniden başlatıyoruz ve bizden bu seferde kurulum ortamını sistemden ayırmamız gerektiğini söylüyor.Bu noktada sağ üstteki çarpı tuşu ile makineyi kapatıp makine ayarlarından direk dvd sürücüyü kaldırabilirsiniz ancak buna gerek yok sadece **ENTER** tuşuna basın ve sistem yeniden başlasın.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/24.png)

Son olarak kullanıcı adımızı ve parolamızı giriyoruz ve artık Ubuntu'muz hazır.

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/25.png)

![](https://github.com/incebellipipo/ab18ros/blob/master/wiki_ss/Virtualbox-Ubuntu/26.png)

Bu noktadan sonra **ROS** kurulumuna geçebiliriz.



