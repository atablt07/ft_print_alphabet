# ft_print_alphabet

Bu proje, C dili ile yazılmış basit bir alfabetik karakter yazdırma uygulamasıdır. Program `a` harfinden `z` harfine kadar olan küçük harfleri sırayla ekrana yazdırır.

## Özellikler

- Küçük harfleri `a-z` aralığında yazdırır.
- `ft_print_alphabet` fonksiyonu ayrı bir dosyada tutulur.
- `ft_putchar` fonksiyonu karakter yazdırmak için kullanılır.
- Test için basit bir `main.c` dosyası eklenmiştir.

## Kullanılan Teknolojiler

- C
- GCC
- Makefile

## Dosya Yapısı

```text
ft-print-alphabet-github/
├── src/
│   ├── ft_print_alphabet.c
│   ├── ft_putchar.c
│   └── main.c
├── Makefile
├── README.md
├── .gitignore
└── LICENSE
```

## Kurulum ve Çalıştırma

Projeyi indirdikten sonra klasörün içine girin:

```bash
cd ft-print-alphabet-github
```

Projeyi derleyin:

```bash
make
```

Programı çalıştırın:

```bash
./ft_print_alphabet
```

Beklenen çıktı:

```text
abcdefghijklmnopqrstuvwxyz
```

Derlenen dosyaları temizlemek için:

```bash
make clean
```

## Not

Asıl fonksiyon `src/ft_print_alphabet.c` dosyasındadır. `main.c` ve `ft_putchar.c` dosyaları GitHub üzerinde projenin kolayca test edilebilmesi için eklenmiştir.

## Lisans

Bu proje MIT lisansı ile paylaşılmıştır.
