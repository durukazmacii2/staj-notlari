**1.KONU:C# Kod Okuma**

*Soru:* Bir metodun aldığı parametreler, dönüş değeri ve çalışma sırası nasıl okunur? return, async,
await, =>, ?. ve ?? ne işe yarar?



**Bir metodun aldığı parametreler, dönüş değeri ve çalışma sırası nasıl okunur?**

*Çalışma Sırası metot çağırıldığında kodlar yukarıdan aşağıya doğru okunur await görülürse o işlem bitmesi beklenir return satırına gelince metot sonlanır ve sonuç değeri dışa aktarılır.*

*Çalışma Sırası:Çağırılma,Deyimlerin İşlenmesi,Dönüş ve bitiş.*

***Örneğin bir metot belirleyelim iki sayının toplanması.***


>public int Topla(int sayi1, int sayi2)
>
>{
>
>    int sonuc = sayi1 + sayi2;
>    return sonuc;
>
>}

***Daha sonra metodumuzu çağıralım***

"int toplam = Topla(5, 3);

Console.WriteLine(toplam);"


*Çalışma sırası şöyle işler:Metot çağırılır topla(5,3) değeri çalışır sonra parametre aktarılır toplama işlemi yapılır return çalışır sonuç metodunun çağırıldığı yere gider ve metot biter sonuç ekrana yazdırılır.*

------

**Return:** *Metodun çalışmasını sonlandırır ve metodu çağırıldığı yere geri getirir.*

**Async:** *İçerisinde zaman alan işlemler bulunur.Metod asenkron çalışır.*

**Await:** *Zaman alıcak olan asenkron işleminin bitmesini  bekler.*

**=>(Lambda):** *Tek satırlık kısa metodlar yazmamızı sağlar.*

**?.(Güvenli erişim):** *Aranan nesne boş değilse özelliğe erişim sağlar, ama null ise hata vermez sonuç olarak null olarak döner.*

**??(Varsayılan Değer):** *Soldaki mifade null ise sağdaki değer kullanılır.*


- *=> lambda operatörü*
- *?. null koşullu operatör*
- *?? null birleştirme operatörü*





**Hepsinin Bir Arada Kullanıldığı Örnek:**

>public async Task<string> KullaniciAdiGetir(int? id)
>
>{
>
>  var kullanici = await VeritabanindanBul(id);
>   return kullanici?.Ad ?? "Bilinmeyen Kullanıcı";
>
>}


----------------------

***2.KONU:ASP.NET Core MVC ve klasör yapısı***

*Soru:* *Controllers, Models, Views, Data, Migrations ve wwwroot klasörlerinde neler bulunur? Yeni
bir ekran eklerken hangi dosyalar oluşturulur?*

**Controllers:** *Kullanıcıdan gelen istekleri karşılar ve yapılacak işlemleri yönetir. Model ve View arasında bağlantı kurar.*

**Models:** *Uygulamadaki verilerin yapısını tanımlar. Örneğin ürün adı, fiyatı ve stok miktarı gibi özellikleri içerir.*

**Views:** *Kullanıcının gördüğü ekranları içerir. HTML ve Razor kodları burada bulunur.*

**Data:** *Veritabanı bağlantısı ve veritabanı işlemlerini yönetir. Genellikle DbContext sınıfı burada bulunur.*

**Migrations:** *Veritabanında yapılan yapısal değişiklikleri kaydeder. Yeni tablo veya sütun ekleme gibi işlemleri içerir.*

**wwwroot:** CSS, JavaScript ve resim gibi statik dosyaları içerir. Uygulamanın tasarımında kullanılır.*

*Yeni bir ekran eklerken hangi dosyalar oluşturulur? Öncelikle Controller içerisine ekranı açacak bir Action metodu eklenir. Ardından Views klasöründe ilgili Controller adına ait bir klasör ve .cshtml uzantılı View dosyası oluşturulur. Eğer yeni bir veri yapısı gerekiyorsa Models klasörüne Model sınıfı eklenir. Tasarım için gerekirse wwwroot klasörüne CSS ve JavaScript dosyaları eklenir. Veritabanında değişiklik yapılacaksa Migration oluşturulur.*

**Stok Takip Projemden Örnek Verebilirim :

*Yeni bir ürün ekleme ekranı oluşturmak istediğimizi düşünelim. ProductsController.cs içerisine ekranı açacak bir Action metodu ekleriz. Views/Products klasörüne Create.cshtml dosyasını oluştururuz. Ürün bilgilerinin tutulması için Product.cs Model sınıfını kullanırız. Ekranın tasarımı için gerekirse wwwroot içerisindeki CSS dosyalarından yararlanırız.*

*Bu sayede kullanıcı uygulamaya girer değişiklikleri yapar ve kaydeder.*

