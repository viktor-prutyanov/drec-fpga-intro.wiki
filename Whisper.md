Whisper это симулятор архитектуры набора команд (ISS) RISC-V, разрабатываемый компанией Western Digital.
## Установка
### Простой способ
Скачать исполняемый файл для Linux (x86_64) [отсюда](https://github.com/viktor-prutyanov/swerv-ISS/releases/download/v0.1/whisper).
### Сложный способ
Склонировать [официальный репозиторий](https://github.com/westerndigitalcorporation/swerv-ISS) и собрать по инструкции из исходных кодов.
## Запуск
```s
.text
.globl _start
.globl _finish

_start:
    li   x11, 0x42
    li   x7,  0x10
    sw   x11, 0x10(x7)

_finish:
    nop
```

```
whisper -l sw.elf
```