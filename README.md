# erkin-contracts — Erkin'in resmi paketleri

[Erkin](https://github.com/mukanerkin/erkin-bootstrap) dilinin çekirdek dışı resmi kontratları
ve Erkin ile yazılmış kütüphanesi.

Erkin'in çekirdeği temiz kalır: yalnız her türlü projenin ortak ihtiyacını içerir. Temel döngü
ve tür kontratları (`while`, `for`, `types`) uncle ile gelir. Geri kalan her şey bu depodadır ve
hiçbiri dayatılmaz: bir proje bir paketi yalnız `config.erkin`'de listeleyerek (kontrat) ya da
`use` yazarak (kütüphane) kullanır.

## İçindekiler

| Yol | Ne |
|---|---|
| `contracts/enum.erkin` | `enum Renk { Kirmizi, Yesil = 10, Mavi }` — adlı tamsayı sabitleri |
| `contracts/match.erkin` | `match <ifade> { … }` — tamsayı eşleme |
| `lib/text.erkin` | dizeler, bellek, sayı ↔ metin |
| `lib/io.erkin` | yazma, satır okuma, dosya |
| `lib/args.erkin` | isimli ve isimsiz argümanlar |
| `lib/rand.erkin` | tohum ve PRNG (xorshift64*) |
| `lib/time.erkin` | saatler |

Kütüphanenin ayrıntılı belgesi: [`lib/README.md`](lib/README.md).

Yeni resmi kontratlar ve kütüphaneler (HTTP, PostgreSQL, model kontratları…) de buraya gelecek.

## Kurulum

uncle kontratları `$ERKIN_HOME/contracts/<ad>.erkin`'de, kütüphaneyi `$ERKIN_HOME/lib/<yol>.erkin`'de
arar; `ERKIN_HOME` yoksa `~/.erkin` kullanılır. Bu depo o düzende olduğu için bir klon yeter:

```bash
git clone https://github.com/mukanerkin/erkin-contracts.git ~/.erkin
```

Başka bir yere klonlamak için `ERKIN_HOME`'u klonun yoluna ayarlayın:

```bash
git clone https://github.com/mukanerkin/erkin-contracts.git /yol/erkin-contracts
export ERKIN_HOME=/yol/erkin-contracts
```

Güncellemek için klonda `git pull`.

Kontrat arama sırası: projenin `src/contracts/`'u, sonra `$ERKIN_HOME/contracts`, sonra uncle'ın
kurulum dizini (`$UNCLE_CONTRACTS_DIR`). Kütüphane arama sırası: proje `src/`'si, sonra
`$ERKIN_HOME/lib`, sonra `$UNCLE_LIB_DIR`. İlk bulunan kazanır; yani bir proje buradaki bir
paketi kendi kopyasıyla gölgeleyebilir.

## Uyumlu uncle sürümü

erkin-bootstrap `9e0a451` (2026-12-13) ve sonrası. Bu depodaki dosyalar o commit'teki
`contracts/match.erkin`, `contracts/enum.erkin` ve `lib/`'in bayt bayt aynısıdır (yalnız
`lib/README.md`'nin başlığı ve test satırı yeni yere göre düzeltildi).

`enum` ve `match` kontratları `uses [while]` der: `while` uncle ile gelir.

## Kullanım: `config.erkin`'de sıra

`enum` ve `match` kullanan proje bunları `types`'tan **önce** listeler; yoksa `types`, `Ad.Uye`'yi
yapı alanı sanar ve uncle sırayı E0045 ile söyler:

```
layer = sys
contracts = [enum, match, types, while, for]
```

Kütüphane `@sys` katmanında, `types`, `while` ve `for` ile yazılmıştır; kullanan proje en az
bunları listeler:

```
layer = sys
contracts = [types, while, for]
```
