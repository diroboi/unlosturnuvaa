# Turnuva Ağacı

Katılımcı isimlerinden rastgele turnuva ağacı oluşturan tek dosyalık web sayfası.

- İsimler tek tek (veya toplu yapıştırarak) girilir, ilk tur tamamen rastgele eşleşir.
- Kazanana tıklandıkça turlar otomatik ilerler; her yeni tur kazananlar arasında rastgele kurulur.
- Tek sayıda oyuncu kalırsa biri **bay geçer** (aynı kişi mümkün olduğunca tekrar bay geçmez).
- İsteğe bağlı **lower bracket** (çift eleme): ilk yenilgide alt bracket'a düşülür, ikinci yenilgide elenilir. Büyük finalde gerekirse rövanş oynanır.
- Geri al, yeniden karıştır, yeni turnuva.

## Kullanım

`index.html` dosyasını tarayıcıda açmak yeterli. Bu modda veriler tarayıcıda saklanır.

claude.ai artifact olarak açıldığında turnuva ortak veritabanında tutulur: sadece sahip ve editörler düzenleyebilir, linke sahip diğer herkes canlı izler.
