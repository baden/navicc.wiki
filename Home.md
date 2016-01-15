Welcome to the navicc wiki!

## Заметка по версиям Erlang.

Так как очевидны проблемы из-за различий в версиях Erlang, то вот один из методов установки нужной версии
[инструкция](https://github.com/yrashk/kerl) 

```
sudo apt-get -y update && sudo apt-get install -y git build-essential libncurses5-dev openssl libssl-dev curl m4 vim openssh-server
curl -O https://raw.githubusercontent.com/yrashk/kerl/master/kerl && chmod a+x kerl
./kerl update releases
./kerl build 18.2 18.2
mkdir -p ~/.kerl/installs/18.2 && ./kerl install 18.2 ~/.kerl/installs/18.2
./kerl build 17.5 17.5
mkdir -p ~/.kerl/installs/17.5 && ./kerl install 17.5 ~/.kerl/installs/17.5
```

Если нужен HIPE:

```
KERL_CONFIGURE_OPTIONS=--enable-hipe ./kerl build 18.2 18.2_hipe
mkdir -p ~/.kerl/installs/18.2_hipe && ./kerl install 18.2_hipe ~/.kerl/installs/18.2_hipe
```

или даже больше - создать ~/.kerlrc:

```
KERL_CONFIGURE_OPTIONS="--enable-hipe --enable-smp-support --enable-threads --enable-kernel-poll"
```
Активировать нужную версию можно вызвав:

```
. /home/baden/.kerl/installs/18.2/activate
```

или

```
. /home/baden/.kerl/installs/17.5/activate
```

деактивировать:

```
kerl_deactivate
```

Чтобы использовать только выбранную версию, можно добавить активацию в ~/.bashrc:

```
echo ". ~/.kerl/installs/18.1/activate" >> ~/.bashrc
```

Можно деплоить сборку (при условии что системы бинарно совместимые) (правда у меня такая сборка не работает):

```
ssh baden@het.navi.cc mkdir -p ~/.kerl/installs/17.5 && ./kerl deploy baden@het.navi.cc /home/baden/.kerl/installs/17.5
```

## Заметка по rebar3.

Ситуация с rebar весьма печальная. Медленная скорость работы, разное поведение в зависимости от версии. Стоит присмотреться к rebar3.

* [Одно из описаний старта](https://github.com/joedevivo/queen/tree/e8afaa0ba077e4a89a11e673fc85661026fcdf1d)
* [Пакетный менеджер hex.pm] (https://hex.pm/) вроде как встроен в rebar.