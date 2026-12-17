```markdown
# Gök Taşı 2

Gök Taşı 2; Godot ile geliştirilmiş, uzayda kaynak toplama, üretim, envanter yönetimi ve tedarik zinciri mekaniklerini bir araya getiren bir 2D oyundur. Oyuncu gemisini geliştirir, meteor ve gezegenlerden kaynak çıkarır, ürünleri işleyip satabilir ve yeni ekipmanlara ulaşabilir.

<div align="center">

**Android sürümü için: [Google Play](https://play.google.com/store/apps/details?id=org.godotengine.Goktasi2&pcampaignid=web_share)**

</div>

## Özellikler

- Gezegen ve meteor üzerinde kaynak toplama
- Envanter, kaynak türleri ve satış sistemi
- Geminin motoru, yakıtı ve silahlarının yükseltilebilmesi
- Üretim yapan ve yapılandırılabilir tedarikçiler
- Harita, radar ve ore detector mekanikleri
- Tutorial, ayarlar, yerelleştirme ve bildirim arayüzleri
- Otomatik kayıt/yükleme sistemi
- Android export desteği

## Kullanılan Teknoloji

- **Motor:** Godot Engine 3
- **Dil:** GDScript
- **Platform:** Android ve masaüstü
- **Veri depolama:** Godot `user://` dizini üzerinde dosya tabanlı depolama

## Projeyi Çalıştırma

1. Godot Engine 3.x sürümünü kurun.
2. Repoyu klonlayın:

   ```bash
   git clone https://github.com/UmutSanci01/Goktasi-2.git
   cd Goktasi-2
   ```

3. Godot'ta **Import** seçeneğini kullanarak `project.godot` dosyasını açın.
4. Ana sahne olarak `Main/Main.tscn` ayarlanmıştır.
5. Projeyi çalıştırmak için Godot'taki **Run Project** düğmesini veya `F5` tuşunu kullanın.

## Android Derleme

Projede Android export ayarları `export_presets.cfg` dosyasında bulunur. Android için derleme yapmadan önce:

- Godot'taki Android export şablonlarını kurun.
- Android SDK/Java ortamınızı yapılandırın.
- İmzalama için kendi debug/release keystore dosyalarınızı kullanın.
- `export_presets.cfg` içindeki yerel bilgisayara ait keystore yollarını ve parolalarını değiştirin.

Keystore dosyalarını veya gerçek parolaları repoya eklemeyin.

## Kayıt ve Yükleme

Ana sahnedeki çıkış işlemi, `save_data` grubuna kayıtlı tüm düğümlerin `save_data()` fonksiyonunu çağırır:

```gdscript
func _on_GUI_quit():
    get_tree().call_group("save_data", "save_data")
```

Bir düğümü kayıt sistemine dahil etmek için `_ready()` fonksiyonundan grup kaydı yapılır:

```gdscript
func _ready():
    add_to_group("save_data")
```

Her kayıt sahibi için `save_data()` fonksiyonunda veriyi `DataBase.save_data()`'ya gönderin:

```gdscript
func save_data():
    var data: Dictionary = {"example": 1}
    DataBase.save_data(data, "example_owner")
```

Veriyi aynı sahip adıyla yükleyin:

```gdscript
func load_data():
    var data: Dictionary = DataBase.load_data("example_owner")
    if data.empty():
        return

    # Kaydedilen değerlere data["example"] şeklinde erişebilirsiniz.
```

`DataBase` verileri `user://data/<owner_name>` dosyasında saklar. Veri bulunamazsa `load_data()` boş bir `Dictionary` döndürür.

## Tedarikçiler

Tedarikçi davranışı `Supplier/Supplier.gd` dosyasında tanımlıdır. Sahnedeki Supplier düğümlerinde şu değerler Inspector üzerinden düzenlenebilir:

- Üretilen item
- Gerekli kaynak
- Üretim miktarı
- Üretim süresi
- Üretim maliyeti

Tedarikçi sahnesi `Supplier/Supplier.tscn` konumunda bulunur.

## Yeni Item Ekleme

1. `ItemDB/Item.gd` dosyasındaki `ID` enum'una yeni bir item kimliği ekleyin.
2. `Item.gd` kaynak şablonunu kullanarak yeni bir resource oluşturun.
3. Inspector üzerinden id, tür, ad, açıklama, görsel, değer ve görünürlük seçeneklerini doldurun.
4. Yeni resource dosyasını `ItemDB/Items/` klasörüne kaydedin.
5. `ItemDB/ItemDB.tscn` içindeki `items_res` dizisine yeni resource'u ekleyin.

`ItemDB` içindeki item verisini şu şekilde sorgulayabilirsiniz:

```gdscript
if ItemDB.check_item(Item.ID.ORE_IRON):
    var item: Item = ItemDB.get_item()
```

Item ID'si doğrudan verilmek istenirse:

```gdscript
var item: Item = ItemDB.get_item(Item.ID.ORE_IRON)
```

## Bildirim Gösterme

Ekranın üst kısmındaki bilgi paneline bildirim göndermek için `InfoPanel.add_label()` kullanılabilir:

```gdscript
InfoPanel.add_label("KEY_SUPPLIER_ACTIVE", item.name, Color.green)
```

Fonksiyon `title`, `value` ve isteğe bağlı `color` parametreleri alır. Metin için dil anahtarları `tr()` ile yerelleştirilebilir.

## Proje Yapısı

| Dizin | Açıklama |
| --- | --- |
| `Main/` | Ana sahne ve global oyun durumu |
| `Game/`, `Map/`, `Meteor/` | Oyun alanı, harita ve meteor sistemi |
| `Player/`, `Pilot/`, `SpaceShip/` | Oyuncu ve gemi kontrolleri |
| `Inventory/`, `ItemDB/`, `Store/` | Envanter, item verileri ve mağaza |
| `Supplier/` | Üretim ve kaynak tüketim sistemi |
| `GUI/` | Menü, ayarlar, bildirimler ve oyun arayüzleri |
| `DataBase/` | Dosya tabanlı kayıt ve yükleme sistemi |
| `Localization/` | Dil dosyaları ve çeviriler |
| `Unit Tests/` | Birleşik test ve geliştirme sahneleri |

## Katkıda Bulunma

Hata düzeltmeleri ve yeni özellik önerileri için önce bir issue açın. Pull request gönderirken değişikliğin kapsamını, test adımlarını ve kullanıcıya yönelik farkı kısa ve anlaşılır biçimde açıklayın.
```
