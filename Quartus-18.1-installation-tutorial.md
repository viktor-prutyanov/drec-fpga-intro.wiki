[**→ Эта страница на русском**](Quartus-18.1-installation-tutorial#%D0%A0%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE-%D0%BF%D0%BE-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B5-quartus-181)

Quartus Prime 18.1 Lite Edition installation tutorial. Tested on Ubuntu 16.04 and Fedora 28.

## Download

Download two files from [Intel Download Center for FPGAs](http://fpgasoftware.intel.com/18.1/?edition=lite):

- Quartus Prime Lite Edition
- Cyclone IV device support

Exact names of these files depend on OS:

### Linux

- `QuartusLiteSetup-18.1.{minor_version}.run`
- `cyclone-18.1.{minor_version}.qdz`

Please note that minor versions may vary.

## Installation

### Linux

Place the files **in the same directory**. Then give `.run` file execute permissions and execute the file, for example:

```
chmod +x ~/Downloads/QuartusLiteSetup-18.1.0.625-linux.run
./Downloads/QuartusLiteSetup-18.1.0.625-linux.run
```

Then GUI installation process will start. Please make sure that "Cyclone IV device support" option is enabled. Then complete installation process.

Sometimes, it makes sense to use Quartus from terminal.

Create file `quartus.sh` in directory `/etc/profile.d` with the following content (**replace** `{quartus_rootdir}` with actual Quartus root directory):

```bash
export PATH=$PATH:{quartus_rootdir}/18.1/quartus/bin
```

Also, make sure it can be executed:

```
sudo chmod +x /etc/profile.d/quartus.sh
```

After reboot, Quartus can be executed like here:

```
quartus --64bit
```
# Руководство по установке Quartus 18.1

Руководство по установке Quartus Prime 18.1 Lite Edition. Проверено на Ubuntu 16.04 и Fedora 28.

## Загрузка

Загрузите следующие 2 файла с [Intel Download Center for FPGAs](http://fpgasoftware.intel.com/18.1/?edition=lite):

- Quartus Prime Lite Edition
- Cyclone IV device support

Точные имена этих файлов могут зависеть от ОС:

### Linux

- `QuartusLiteSetup-18.1.{minor_version}.run`
- `cyclone-18.1.{minor_version}.qdz`

Минорные версии так же могут быть различными.

## Установка

### Linux

Разместите скачанные файлы **в одном каталоге**. Файлу `.run` нужно дать права на исполнение и запустить его, например так:

```
chmod +x ~/Downloads/QuartusLiteSetup-18.1.0.625-linux.run
./Downloads/QuartusLiteSetup-18.1.0.625-linux.run
```

Должен запуститься графический установщик. Удостоверьтесь, что опция "Cyclone IV device support" включена. Теперь просто пройдите процесс установки до конца.

Иногда имеет смысл запускать Quartus из терминала.

Создайте файл `quartus.sh` в каталоге `/etc/profile.d` со следующим содержанием (**замените** `{quartus_rootdir}` на ваш корневой каталог Quartus):

```bash
export PATH=$PATH:{quartus_rootdir}/18.1/quartus/bin
```

Делегируйте файлу права на исполнение:

```
sudo chmod +x /etc/profile.d/quartus.sh
```

После перезагрузки Quartus можно запускать из терминала вот так:

```
quartus --64bit
```