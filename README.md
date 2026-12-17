# Cassets — библиотека ассетов на Convulsions

Библиотека для работы с ассетами (PNG, BMP, PNM, шрифты TrueType, SVG, ZIP)
на языке Convulsions (`Langs/Convulsions`, v0.31, профиль `system`).

## Что перенесено

- `src/cassets/base/` — `errors`, `binary` (`Reader`), `writer` (`ByteWriter`), `checksums`
  (CRC-32, Adler-32), `bits` (битовые операции через арифметику), `zlib`.
- `src/cassets/image/` — `pixels` (`Rgba8`), `image`, `pnm`, `bmp`, `png`, `formats`.
- `src/cassets/font/` — `sfnt`, `cmap`, `glyf`, `metrics`, `kern`.
- `src/cassets/svg/` — `xml` (совместимая обёртка над `core/xml` из stdlib),
  `geometry`, `color`, `transform`, `pathdata`, `document`,
  `svg` (фасад с `readSvgFile`/`isSvgData`).
- Разборщик XML перенесён в `stdlib/core/xml`; `src/cassets/svg/xml.conv`
  оставлен обёрткой, чтобы импорты `cassets/svg/xml`, `cassets/svg` и `cassets`
  продолжали работать.
- `src/cassets/zip.conv` — чтение/запись ZIP и безопасная распаковка.

## Адаптация API

1. **Ошибки.** В Convulsions нет иерархии исключений. Все операции возвращают
   `!T`; `AssetError`/`ImageError`/`FontError`/`SvgError` отображаются на
   `error.Invalid`, чтение за границей буфера (`BinaryError`) — на
   `error.Bounds`, файловый ввод-вывод — на `error.Io`.
2. **Память.** Нет GC: функции, создающие `string`, `Seq` или объекты с
   владеющими полями, принимают `a: Allocator` первым параметром. Результат
   освобождается через `.destroy()`.
3. **Пространства имён.** Фасад `cassets.conv` экспортирует модули
   пространствами имён (в языке нет перегрузок и одинаковых имён на верхнем
   уровне). Используйте:
   ```conv
   import cassets
   let img = try images.newImage(a, 2, 2)
   defer: img.destroy()
   try writer.addU8(...)
   ```
   или подключайте нужный модуль напрямую:
   `import cassets/image/png as png`.
4. **Битовые операции.** В Convulsions v0.31 нет инфиксных `and/or/xor/shl/shr`
   для целых; они реализованы в `base/bits.conv` через полубайтовые таблицы и
   арифметику.
5. **ZIP/Deflate-запись.** `zlibCompress`/`deflateRaw` пишут корректный поток
   zlib/deflate **stored-блоками** (без LZ77-сжатия). Чтение поддерживает все
   типы блоков RFC 1951 (stored, fixed и dynamic Huffman), поэтому чужие PNG и
   ZIP распаковываются полностью; запись валидна, но не сжимает данные.
6. **Без tuple и `for` по диапазонам.** Возвраты из нескольких значений
   заменены объектами/out-параметрами, циклы — `while`.

## Структура

Раскладка повторяет `Graphics/Comedia`:

```text
Cassets/
  src/
    cassets.conv        # фасад: import cassets
    cassets/            # модули библиотеки
      base/
      image/
      font/
      svg/
      svg.conv
      zip.conv
  tests/
  README.md
```

## Проверка

Пример запуска проверки из каталога `Graphics/Cassets`:

```console
..\..\Lang\Convulsions\bin\cvn.exe check tests/base_probe.conv `
  --path=src --path=..\..\Lang\Convulsions\stdlib --lint --diagnostics=json
```

Перед сборкой приложения с Cassets передайте корень `src` и путь к stdlib:

```console
..\..\Lang\Convulsions\bin\cvn.exe build app.conv `
  --path=src --path=..\..\Lang\Convulsions\stdlib
```
