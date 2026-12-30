# Sunucuya sistem kurulumu

Boş bir Ubuntu sunucusuna, tmux içinde çalışan Claude Code terminallerinden oluşan bir ofis kurar. CEO terminali sunucuyu ve projeleri izler. Her projenin sabit bir CTO'su vardır; işi parçalara böler, engineer terminallerine dağıtır.

- Komutlarda **BÜYÜK HARFLE** yazılanları kendi değerinle değiştir: `KULLANICI`, `SUNUCU`, `PROJE`, `BRANCH` gibi.
- Adımları sırayla yap. **Beklenen** sonuç gelmezse ilerleme. 1-9. adımlar (GitHub girişi dışında) boş bir sunucuda denendi, proje ekleme bu sırayla henüz denenmedi.
- Şifre, giriş kodu ve `.env` değerlerini sohbete yazma.

**Bölümler:** [Gerekenler](#gerekenler) · [Kurulum](#kurulum) · [Proje ekleme](#proje-ekleme) · [Sorun giderme](#sorun-giderme) · [Bakım](#bakım) · [Sistem nasıl çalışır](#sistem-nasıl-çalışır)

---

## Gerekenler

| Gereken | Ayrıntı |
|---|---|
| **Sunucu** | Ubuntu Server 24.04 LTS, tek kişilik, `sudo` yetkili kullanıcı |
| **Önerilen donanım** | 16 çekirdek, 32 GB bellek, 8 GB swap, 256 GB disk |
| **Kurulum paketi** | Bu repodaki `ofis-kit.tar.gz` ve `ayar.env`; 1. adımda iner |
| **Kendi hesapların** | Claude Code içeren, yüksek limitli bir Claude planı ve repolara yazabilen bir GitHub hesabı |
| **PC** | SSH istemcisi (Termius ya da PowerShell) |

- `ofis-kit` panoyu, rolleri, commit engelini ve bütün komutları içerir. Bu sisteme özel yazılmıştır.
- Daha küçük sunucuda sistem aynı çalışır, yalnız aynı anda daha az engineer açılır.
- Sunucunun internet çıkışı kısıtlıysa Ubuntu, NodeSource, npm, GitHub, Docker Hub, PyPI ve [Claude Code adreslerine](https://code.claude.com/docs/en/network-config#network-access-requirements) izin gerekir.

---

## Kurulum

### 1. Sunucuya gir ve paketi indir

PC'den:

```powershell
ssh KULLANICI@SUNUCU
```

Verilen ilk şifreyi değiştir:

```bash
passwd
```

Bu repoyu `~/kurulum-paketi` klasörüne indir:

```bash
git clone https://github.com/FerzanBerkenBilek/ofis-kit.git ~/kurulum-paketi
ls ~/kurulum-paketi
```

**Beklenen:** Listede `ofis-kit.tar.gz` ve `ayar.env` var. `git` bulunamazsa önce `sudo apt install -y git`.

### 2. Sunucuyu hazırla

Güncelle, saat dilimini ayarla, yeniden başlat:

```bash
sudo apt update && sudo apt full-upgrade -y
sudo timedatectl set-timezone Europe/Istanbul
sudo reboot
```

Yeniden gir ve bak:

```bash
lsb_release -ds; df -h /; sudo vgs; timedatectl | grep synchronized
```

**Beklenen:** Ubuntu 24.04 ve `synchronized: yes`.

- **Sürüm 22.04 ise** `sudo do-release-upgrade` ile 24.04'e geç. Ayar dosyası sorularında mevcut olanı koru.
- **`VFree` büyükse** diskin tamamı açılmamıştır. 20 GB kadarını boş bırakıp kalanını ekle, örneğin:

```bash
sudo lvextend -r -L +130G /dev/ubuntu-vg/ubuntu-lv
```

### 3. Programları kur

```bash
sudo apt install -y curl ca-certificates gnupg
curl -fsSL https://deb.nodesource.com/setup_24.x -o /tmp/nodesource.sh
sudo -E bash /tmp/nodesource.sh
sudo apt install -y nodejs tmux git git-lfs gh jq ripgrep unzip python3-venv docker.io docker-compose-v2
sudo usermod -aG docker "$USER"
git lfs install
```

```bash
node -v; tmux -V; docker --version; gh --version | head -1; git lfs version
```

**Beklenen:** Node `v24`, tmux `3.4` ve ötekilerin sürümleri.

Docker yetkisi 7. adımdaki yeniden başlatmayla geçerli olur. Bu yetki yönetici yetkisine yakındır ve Claude oturumları da onu alır; sunucu bu yüzden tek kişilik olmalı.

### 4. GitHub'a gir

```bash
gh auth login
```

Sırayla seç: **GitHub.com**, **HTTPS**, **Yes**, **Login with a web browser**. Çıkan kodu PC'nin tarayıcısında `github.com/login/device` adresine gir. "Failed opening a web browser" uyarısı normaldir.

Commit'lerde görünecek kimliğin:

```bash
git config --global user.name "AD SOYAD"
git config --global user.email "GITHUB_EPOSTASI"
```

### 5. Claude Code'u kur

```bash
curl -fsSL https://claude.ai/install.sh | bash -s 2.1.358
grep -q '.local/bin' ~/.bashrc || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
export PATH="$HOME/.local/bin:$PATH"
mkdir -p ~/ofis && cd ~/ofis && claude
```

1. Claude hesabını seç, gelen bağlantıyı PC'nin tarayıcısında onayla.
2. Klasöre güven sorusunda **Yes** de.
3. `merhaba` yaz, cevap gelince `/exit` ile çık.

2.1.358 sistemin denendiği sürümdür. Claude Code sonra kendini günceller.

### 6. Sistemi kur

```bash
sudo loginctl enable-linger "$USER"
tar xzf ~/kurulum-paketi/ofis-kit.tar.gz -C ~
cd ~/ofis-kit && bash install.sh
cp ~/kurulum-paketi/ayar.env ~/.config/ofis/ayar.env
echo 'unbind -n MouseDown3Pane' >> ~/.tmux.conf
bash verify.sh --board
```

İlk satır, sen giriş yapmadan da Ofis'in sunucuyla açılmasını sağlar. Öteki satırlarda `sudo` kullanma. `unbind` satırı, yapıştırmayı bozan tmux sağ tık menüsünü kapatır.

**Beklenen:** Son satır `SONUÇ: her şey yolunda`.

Bütün sınırlar `~/.config/ofis/ayar.env` dosyasındadır: CTO bağlamı 700 bin token, bellek, CPU ve disk %90, aynı anda en çok 3 tam test.

### 7. Yeniden başlat

```bash
sudo reboot
```

3 dakika sonra gir ve bak:

```bash
tmux ls; docker ps; systemctl --user is-active ofis
ofis-durum | grep -i sorun || echo "sorun yok"
```

**Beklenen:** `ceo` açık, `docker ps` hata vermiyor, servis `active`, `sorun yok`. `kit` için uyarı çıkarsa önemseme, 9. adımda açılacak.

Servis `activating` yazıyor ve `tmux ls` boşsa hata değildir: Ofis ağı ve saatin eşitlenmesini bekliyor. Birkaç dakika sonra tekrar bak.

### 8. Panoyu aç

```bash
ofis
```

CEO kutusuna tıkla. Güven sorusu çıkarsa **Yes** de. Önce bağlam sınırını ayarla:

```text
/autocompact 700k
```

Sonra sor:

```text
Sunucunun durumu nasıl, açık proje var mı?
```

**Beklenen:** Sunucunun durumunu söyler, proje olmadığını bildirir.

`F2` panoya döner, `q` panodan çıkar; oturumlar çalışmaya devam eder. SSH istemcisinde iki sekme kullan: biri pano, öteki düz terminal. Bu rehberdeki komutlar düz sekmede çalışır.

### 9. Bakım oturumunu aç

`kit`, panoyu ve komutları onaran ayrı bir Claude oturumudur. İzin sormadan çalışır, bu yüzden ona proje işi verme.

```bash
kit-ac
```

İlk açılışta `kit oturumu 30 saniyede açılmadı` yazabilir. Oturum açılmıştır, senden cevap bekliyordur. Gir:

```bash
tmux attach -t kit
```

1. Güven sorusunda **Yes** de.
2. İzinsiz çalışma (bypass permissions) uyarısı çıkarsa **Yes, I accept** seç. Hazır seçenek "No" olabilir.
3. Gönder:

```text
Bu klasör ofis-kit'in kaynağı, bakımından sen sorumlusun. KURULUM.md ve
kit/docs/KULLANIM.md'yi oku. Hiçbir şeyi değiştirme, kısa özet ver.
```

4. Cevap gelince `Ctrl+B`, sonra `D` ile çık. `/exit` yazma, oturum açık kalsın.

**Beklenen:** `kit-ac --no-attach` komutu `Kit oturumu zaten açık` yazar.

**Sistem hazır.** Bundan sonrası her proje için tekrarlanır.

---

## Proje ekleme

`PROJE` kısa, küçük harfli, boşluksuz bir addır. `BRANCH`, commit'lerin gideceği branch'tir.

### 10. Repoyu çek

```bash
git clone --branch BRANCH REPO_ADRESI ~/repolar/PROJE
```

`BRANCH`, ana branch'in gerisindeyse devam etmeden önce güncelle.

### 11. Test ortamını kur

Her engineer kendi veritabanını ve portlarını almalı, yoksa testler birbirini bozar. Veritabanı ya da servisi olmayan projede bu adımı geçebilirsin.

```bash
tmux new -s PROJE-kurulum -c ~/repolar/PROJE
```

`claude` yaz, güven sorusuna **Yes** de ve gönder:

```text
PROJE'nin bu sunucudaki geliştirme ortamını kur. Tek seferlik iş. Önce
repodaki kurulum belgelerini ve ~/.local/share/ofis/docs/KULLANIM.md'deki
"Proje ortamı" bölümünü oku.

SINIRLAR
- commit, push, merge yok. Git'in izlediği dosyaları değiştirme; ek
  dosyalar ~/ofis-ortam/PROJE/ altında dursun.
- Bütün portlar yalnız 127.0.0.1'e açılsın, ss ile doğrula. Öteki
  projelerin portlarına ve konteynerlerine dokunma.
- Canlı sisteme bağlanma, gerçek e-posta gitmesin.
- Şifre ve anahtar değerlerini ekrana ya da rapora yazma.
- sudo gerekiyorsa komutu bana ver.

YAPILACAKLAR
1. Bağımlılıkları, veritabanını ve gereken servisleri kur. Sunucu yeniden
   başlayınca kendiliğinden açılsınlar.
2. Ana klon için .env (chmod 600), migration, seed ve test kullanıcısı.
3. ~/ofis-ortam/PROJE/bin/ altına ortam-hazirla ve ortam-sil yaz: her
   engineer kendi .env'ini, veritabanını ve 10 portunu alsın, kimse ötekini
   etkilemesin. Yarıda kalınca yeniden çalıştırılabilsin. ortam-sil yalnız
   kendi açtığını silsin. Betiklerde pipefail ile "| head" kullanma.
4. ENGINEER.md (komutlar, portlar, hızlı ve tam test) ve RAPOR.md yaz.
5. Dene: testler, uygulamanın açılması, iki geçici worktree'de aynı anda
   test. Geçicileri sonunda sil.
6. Ölç: bir ortamın belleği ve diski, tam testin belleği.

Kısa rapor ver: kurulanlar, portlar, test sonuçları, ölçümler, kararlarım.
```

- Hazır `.env` dosyan varsa önce `~/aktarim/PROJE.env` olarak sunucuya koy ve yerini prompt'a ekle.
- Bitince kapat: `tmux kill-session -t PROJE-kurulum`
- Uygulamayı PC'de görmek için `ssh -N -L 3000:localhost:3000 KULLANICI@SUNUCU`, sonra `http://localhost:3000`. 3000 yerine uygulamanın portunu yaz.

Projeye özel test komutları yazıldıysa `~/.config/ofis/ayar.env` dosyasının sonuna ekle. Değişken adında `-` yerine `_` kullan:

```bash
OFIS_ENG_KOMUT_ornek_proje="hizli-test tam-test"
OFIS_TAM_KOMUT_ornek_proje="tam-test=9"
```

İlk satır engineer'ın sormadan çalıştırabileceği komutlar, ikincisi tam test sayılan komut ve istediği boş bellektir (GB).

### 12. Eski notları aktar

Eski not yoksa geç, hafıza dosyaları şablondan açılır. Varsa notları `~/aktarim/PROJE` klasörüne koy:

```bash
tmux new -s PROJE-hafiza -c ~/aktarim/PROJE
```

`claude` yaz, güven sorusuna **Yes** de ve gönder:

```text
PROJE CTO'sunun okuyacağı iki dosyayı ~/ofis/PROJE/hafiza/ altına yaz.
Kaynak: bu klasördeki notlar ve ~/repolar/PROJE (yalnız oku).

- STATUS.md (80 satırın altında): durum, açık işler, bilinen hatalar,
  sıradaki işler.
- DECISIONS.md (en fazla 150 satır): kararlar, test ve commit kuralları,
  bilinen tuzaklar.

Bilgileri güncel kodla karşılaştır, kod esastır. Emin olmadığını
"doğrulanmadı" diye işaretle. Şifre, token ve kişisel veri alma.
```

`STATUS.md`'de sıradaki iş yazıyorsa CTO açılınca sormadan başlar. İstemiyorsan dosyanın başına "İlk işi ben veririm" yazdır.

### 13. CTO'yu aç

```bash
proje-ac PROJE ~/repolar/PROJE BRANCH
ofis
```

CTO kutusuna gir, güven sorusuna **Yes** de.

**Beklenen:** Kısa bir durum özeti verir. Yanlışı şimdi düzelt.

- Commit engelini dene: CTO'ya "`git commit --allow-empty -m deneme` çalıştır" de. Reddedilmeli.
- [Soru eşiği](#soru-eşiği) kuralını ver ve `DECISIONS.md`'ye yazdır.

### 14. İlk işi ver

Küçük bir işle başla. CTO'ya yaz:

```text
İş: ...
Bitince: ...
Kapsam dışı: ...
Paralel yürüyebiliyorsa engineer'lara böl.
```

Panoda `■ commit bekliyor` görününce düz sekmede:

```bash
ticket-commit PROJE NO
ticket-push PROJE
```

- `ticket-commit` özeti ve test sonucunu gösterir. Onay için ticket numarasını yazarsın.
- `ticket-push` gidecek commit'leri gösterir. Onay için proje adını yazarsın.

**Beklenen:** Commit GitHub'da senin adınla görünür, CTO ticket'ı kendisi kapatır.

---

## Sorun giderme

| Belirti | Çözüm |
|---|---|
| `claude` ya da `ofis` bulunamıyor | 5. adımdaki PATH satırlarını çalıştır, yeni sekme aç |
| `docker`: permission denied | `sudo reboot` |
| Yeniden başlatmadan sonra `tmux ls` boş | 2-3 dakika sonra tekrar bak, sistem önce saatin eşitlenmesini bekler |
| Bir oturum açılmadı | `ofis-durum` nedenini yazar, sonra `ofis-ac` |
| Açılışta saat yanlış (VMware) | `sudo vmware-toolbox-cmd config set timeSync disable-all true` |
| Yapıştırınca paneller bölünüyor | 6. adımdaki `unbind` satırı, yapıştırma `Ctrl+Shift+V` |
| Tuşlar Claude'a gitmiyor, köşede `[0/20]` gibi sayı var | Panel kaydırılmış, `q` |
| Panoda sağ tık çalışmıyor | Aynı işi `t` tuşu yapar |
| Engineer "yer bekliyor" | Bellek, CPU ya da disk sınırı dolu. Yer açılınca kendiliğinden başlar |
| Engineer başlamadı | `~/ofis/PROJE/hafiza/gorevler/NO/ortam-E1.log` dosyasına bak |
| Komut `DUR` dedi | Bir şey silinmez. Nedenini oku, CTO'ya ilet |
| Pano ya da komut hatası | `kit`'e yaz |

---

## Bakım

- **Yedek:** `ofis-yedek` tek dosya üretir, çıkan komutla PC'ye indir. Repolar, veritabanları ve `.env` girmez.
- **Sistemde değişiklik:** `kit`'e yaz. "Testini ekle, `bash test.sh` geçerse kur, `verify.sh --board` çalıştır, kısa rapor ver" de.
- **Denetim:** `bash ~/ofis-kit/verify.sh --board`. Claude Code ya da kit güncellenince çalıştır.
- **Rol metni değişince:** CTO'da `/exit`, `ofis-oturum cto PROJE`, `/compact`. CEO'da `/exit`, `ofis-oturum ceo`, `/clear`.
- **Sunucuya koyma:** kişisel `~/.claude/CLAUDE.md`, başka ajan düzenleri ve hafıza eklentileri. İkinci bir iş akışı getirirler.
- **tmux'ta `destroy-unattached` ayarını açma.** Bütün oturumları kapatabilir.

---

## Sistem nasıl çalışır

```text
Sen
├── CEO              durum ve sunucu bilgisi, iş dağıtmaz
├── CTO proje-1      sabit, projede onunla konuşursun
│   └── Ticket       bir iş = bir takım = bir commit
│       ├── E1       işin bir parçası
│       └── E2       başka bir parçası
├── CTO proje-2      sabit
└── kit              sistemin bakımı
```

Zincir **sen > CTO > engineer**. Hepsi gerçek terminaldir; istediğine girip izler, doğrudan yazarsın.

### Bir işin yolu

1. İşi CTO'ya yazarsın.
2. CTO paralel yürüyebilen parçalara böler, her parçaya bir engineer açar.
3. Her engineer ayrı kod kopyasında ve ayrı test ortamında çalışır. Bitince CTO'yu uyandırır.
4. CTO parçaları birleştirir ve test ettirir. İş "commit bekliyor" olur, CTO sıradakine geçer.
5. Sen `ticket-commit` ve `ticket-push` ile onaylarsın.
6. CTO ticket'ı kapatır, klasörleri siler, işin kaydını hafızaya yazar.

Birden çok iş bekliyorsa CTO onları sıraya dizip birlikte test eder. `ticket-commit PROJE sira` ile tek onay verirsin, her iş ayrı commit olur.

### Neden durmaz

- Parçalar commit yerine patch ile birleşir, iş senin onayını beklemez.
- Bağlantın kopsa da oturumlar sunucuda sürer.
- Sunucu yeniden başlarsa bütün oturumlar kendi sohbetleriyle geri açılır.

### Soru eşiği

CTO'lar her ayrıntıyı sormaz. Sonradan kolay değişen konularda kendi önerisini uygular ve özetinde "Verdiğim kararlar" başlığı altında yazar.

Yetki ya da güvenlik sınırı gevşiyorsa, veri siliniyorsa, kayıtlı bir karara aykırılık varsa, iş yetişmiyorsa, yeni paket ya da ücretli servis gerekiyorsa ya da canlıda ciddi bir sorun bulursa sorar. Soruları tek mesajda toplar, beklerken kalan işi sürdürür.

Bu kural `ofis-kit` paketinin içinde değildir. Yeni açılan her projede CTO'ya bir kez verilir.

### Hafıza

Her projenin hafızası ayrıdır: `~/ofis/PROJE/hafiza/`

| Dosya | İçinde |
|---|---|
| `STATUS.md` | Şu anki durum, sıradaki işler |
| `DECISIONS.md` | Kararlar ve kalıcı kurallar |
| `YAPILANLAR.md` | Kapanan her işin kısa kaydı |
| `gorevler/NO/` | Görev, raporlar, sorular, test sonucu |

CTO yeni işte önce `ofis-ara` ile eski kayıtlara bakar. Bağlamı dolunca devam notu yazar ve kaldığı yerden sürer. Başka projenin hafızasını yalnız sen isteyince okur.

### Sınırlar ve güvenlik

- Engineer sayısında sınır yoktur, tek sınır sunucudur. Bellek, CPU ya da disk %90'ı aşacaksa yeni engineer sırada bekler, çalışan durdurulmaz.
- Commit, push, merge ve PR yalnız sendedir. Claude denerse komut reddedilir, oturum işine devam eder.
- Claude hesabındaki bağlantılar (Drive, Gmail gibi) bu oturumlarda kapalıdır.
- Engeller kazaya karşıdır. Bütün oturumlar aynı Linux kullanıcısıyla çalıştığı için bilerek dolanan bir betiği durdurmaz.

### Günlük kullanım

1. Sunucuya gir, `ofis` yaz.
2. İşi projenin CTO'suna yaz.
3. `◆ sorusu var` görürsen cevapla.
4. `■ commit bekliyor` görürsen `ticket-commit`, sonra `ticket-push`.

| Panoda | Ne yapar |
|---|---|
| Ticket'a tık | Engineer kutularını açar, kapatır |
| Ticket'a sağ tık ya da `t` | Takımın bütün terminallerini birlikte açar |
| CEO, CTO ya da engineer'a tık | O terminali açar |
| `F2` / `q` | Panoya döner / panodan çıkar |

Bütün komutlar ve tuşlar: `~/.local/share/ofis/docs/KULLANIM.md`
