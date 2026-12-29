# Ofis

Kendi sunucunda çalışan bir Claude Code ekibi. Akşam işi CTO'ya yazarsın; takımını kurar, parçaları birleştirir, test ettirir. Sabah sana tek bir onay kalır.

[![Akşamdan sabaha çalışan ofis binası](kapak.gif)](https://ferzanberkenbilek.github.io/ofis-kit/)

**[Nasıl çalıştığını gör](https://ferzanberkenbilek.github.io/ofis-kit/)**: tıklanabilen pano, onay kapısı ve canlandırmalarla anlatan giriş sayfası.

## Ne yapar

- **Kısa zincir:** sen > CTO > engineer. Hepsi tmux içinde gerçek bir Claude Code terminalidir, istediğine girip yazarsın.
- **Bir iş, bir takım, bir commit:** CTO işi böler, engineer'lar aynı anda çalışır, parçalar tek değişiklik olur.
- **Son söz sende:** Claude commit, merge, push yapamaz ve PR açamaz. `ticket-commit` ve `ticket-push` ile sen onaylarsın.
- **Hafıza:** Biten her işin kısa kaydı tutulur, CTO yeni işe başlamadan önce oraya bakar.
- **Sunucuda yaşar:** PC'n kapansa da sürer. Sunucu yeniden başlarsa oturumlar kendi sohbetleriyle döner.

## Kurulum

Gerekenler: Ubuntu Server 24.04, `sudo` yetkili bir kullanıcı, yüksek limitli bir Claude planı ve bir GitHub hesabı.

Sunucuda paketi indir:

```bash
git clone https://github.com/FerzanBerkenBilek/ofis-kit.git ~/kurulum-paketi
```

Sonra **[sunucuya-sistem-kurulumu.md](sunucuya-sistem-kurulumu.md)** adımlarını izle.

## Dosyalar

| Dosya | İçinde |
|---|---|
| [`sunucuya-sistem-kurulumu.md`](sunucuya-sistem-kurulumu.md) | Boş sunucudan ilk işe kadar on dört adım |
| [`ofis-kit.tar.gz`](ofis-kit.tar.gz) | Pano, roller, komutlar ve commit engeli |
| [`ayar.env`](ayar.env) | Sınırlar ve ayarlar |
| `index.html`, `kapak.gif` | Giriş sayfası ve bu sayfadaki görsel |

## Bilmen gerekenler

- Çok takım çok kullanım demektir, Claude planının limiti yüksek olmalı.
- Sunucu tek kişilik olmalı. Bütün oturumlar aynı Linux kullanıcısıyla çalışır.
- Kilitler kazaya karşıdır, bilerek dolanan bir betiği durdurmaz.
- Rehberdeki sıra boş bir sunucuda baştan sona henüz denenmedi. Beklenen sonuç gelmezse ilerleme.

Ofis, Claude Code üzerinde çalışan özel bir düzendir; Anthropic ürünü değildir.
