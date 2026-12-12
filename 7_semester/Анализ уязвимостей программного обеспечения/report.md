# Реверс-инжиниринг редактора Vim в Ghidra: анализ скрытой команды `:Ni!`

## 1. Цель работы

Проверить на конкретной сборке Vim в ВМ Kali Linux гипотезу о скрытой возможности редактора: команда `:Ni!` выводит сообщение `Do you demand a shrubbery?`. Гипотеза не принималась заранее: вывод опирается на фактические результаты динамического запуска и статического анализа той же самой копии бинарника. Задачи «Bug Makers» в работу не входили.

## 2. Объект исследования и инструменты

| Параметр | Фактическое значение |
|---|---|
| Операционная система | Kali Linux, `uid=1000(kali)`, графическая сессия `DISPLAY=:0.0` |
| Оригинальный Vim | `/usr/bin/vim` → символьная ссылка → `/usr/bin/vim.basic` |
| Пакет Vim | `2:9.2.0858-1+b1` (`dpkg -l`) |
| Версия копии | `VIM - Vi IMproved 9.2 (2026 Feb 14, compiled Jul 27 2026 10:11:19)`, `Included patches: 1-858` |
| Формат | `ELF 64-bit LSB pie executable, x86-64`, `DYN`, stripped, `BuildID[sha1]=dc5695dd44116bf50c7d7da1fc96aa66c9a71a3b` |
| Ghidra | `12.2+ds-0kali2`, `application.version=12.2` |
| Java | OpenJDK `25.0.5.1` (`javac 25.0.5.1`) |
| analyzeHeadless | не в `PATH`; фактический путь `/usr/share/ghidra/support/analyzeHeadless` (подтверждено `dpkg -L ghidra` и каталогом `/usr/share/ghidra/support`) |
| Прочие инструменты | `file`, `strings`, `sha256sum`, `readelf`, `objdump`, Python 3 `pty`, `qterminal`, `import`, `xdotool`, `python-docx` |

Недостающих пакетов не обнаружено; установка пакетов и пароль sudo не потребовались. Все этапы используют один файл `/home/kali/practice10/vim-analysis/vim-bin`.

## 3. Подготовка ELF-файла и контрольная сумма

```sh
ORIG=$(readlink -f /usr/bin/vim)          # /usr/bin/vim.basic
cp -L "$ORIG" ~/practice10/vim-analysis/vim-bin
file vim-bin
readelf -h vim-bin | grep -E 'Class|Type|Machine'
stat -c '%s' vim-bin
sha256sum vim-bin
```

- Размер: **4 357 984 байт**.
- SHA-256 копии `vim-bin`: **`4de58d7f31ff07eee0544edf223651397988f48c3ae16f28870b8e55db437a76`**.
- SHA-256 оригинала `/usr/bin/vim.basic`: тот же хеш — копия побайтово идентична.
- ELF: `Class: ELF64`, `Machine: Advanced Micro Devices X86-64`, `Type: DYN (PIE)`.
- В Ghidra импортирован этот же `vim-bin` с хешем выше (проект `vim-analysis-project-v7`, загрузчик ELF, `x86:LE:64:default:gcc`, image base `0x00100000`).

Полная фиксация среды — `evidence/environment.txt`.

## 4. Статический анализ в Ghidra

### 4.1 Запуск и journal

Команда импорта/анализа (журнал `evidence/ghidra.log`):

```sh
/usr/share/ghidra/support/analyzeHeadless \
  /home/kali/practice10/vim-analysis/project vim-analysis-project-v7 \
  -import /home/kali/practice10/vim-analysis/vim-bin \
  -scriptPath /home/kali/practice10/vim-analysis/scripts \
  -preScript DisableSlowAnalyzers.java \
  -postScript GhidraFindNi.java \
  -analysisTimeoutPerFile 600
```

Журнал содержит `REPORT: Analysis succeeded`, `Post-analysis succeeded`, `Save succeeded`, `Import succeeded`; ошибок импорта, анализа и скрипта нет. Предварительный скрипт отключал два очень медленных анализатора (`Call-Fixup Installer`, `Non-Returning Functions - Discovered`); после этого автоанализ завершился за 87 с. Полный лог также содержит предупреждения о невозможности разобрать отдельные внешние блоки — они не затрагивают investigated цепочку.

### 4.2 Поиск сообщения

Открытой строки в бинарнике нет:

```sh
strings -a -t x vim-bin | grep -F 'Do you demand a shrubbery?'   # 0 совпадений
strings -a vim-bin | grep -Fxc 'Do you demand a shrubbery?'      # 0
```

Скрипт `GhidraFindNi.java` сначала перебрал распознанные строки (`recognized string count = 0`), затем выполнил поиск байтов. В этой сборке сообщение хранится **в замаскированном виде**: каждый байт увеличен на `0x40`.

| Что | Значение |
|---|---|
| Маска | `bytes((c + 0x40) & 0xff)` от `Do you demand a shrubbery?` |
| Байты | `84 af 60 b9 af b5 60 a4 a5 ad a1 ae a4 60 a1 60 b3 a8 b2 b5 a2 a2 a5 b2 b9 7f` |
| File offset | `0x378cc0` |
| ELF VA | `0x378cc0` (LOAD-сегмент rodata, offset == vaddr) |
| Адрес Ghidra | **`0x00478cc0`** (image base `0x00100000`) |
| Декодирование | вычитание `0x40` даёт `Do you demand a shrubbery?` |

Прямых перекрёстных ссылок именно на `0x00478cc0` в экспорте нет (`XREF to 00478cc0 : <none>`; указателей и immediate-операндов с этим адресом тоже нет). Доступ идёт **через базу минус один байт**: в функции `FUN_003bb560` по адресу `0x003bb569` выполняется `LEA RSI,[DAT_00478cbf]`, а чтение по `0x003bb595` берёт байт `[RSI + RDX]`; при `RDX=1` это и есть `0x00478cc0`. В пседокоде это выглядит как `(&UNK_00478cc0)[uVar3]`.

Дополнительное динамическое подтверждение: `scripts/find_runtime_string.py` нашёл открытую строку в куче работающего Vim (адрес меняется из-за ASLR, в одном запуске `0x5583cb902270`, отображение `[heap]`). То есть строка появляется в памяти только после декодирования, а не лежит открытой в файле.

### 4.3 Функция-декодер `FUN_003bb560 @ 0x003bb560`

Пседокод (Ghidra DecompInterface, `evidence/decompiler.txt`):

```c
long FUN_003bb560(void)
{
  ulong uVar1;
  char cVar2;
  ulong uVar3;

  cVar2 = -0x7c;                       // 0x84 как знаковый байт
  uVar1 = 1;
  do {
    uVar3 = uVar1;
    *(char *)(DAT_00535a28 + -1 + uVar3) = cVar2 + -0x40;   // декодирование
    cVar2 = (&UNK_00478cc0)[uVar3];                        // следующий байт строки
    uVar1 = uVar3 + 1;
  } while (cVar2 != '\0');
  *(undefined1 *)(DAT_00535a28 + (uVar3 & 0xffffffff)) = 0;
  return DAT_00535a28;
}
```

Релевантный Listing (`evidence/listing.txt`, адреса Ghidra):

```
003bb569  LEA   RSI,[DAT_00478cbf]          ; база = строка - 1
003bb580  MOV   RCX,qword ptr [DAT_00535a28]
003bb587  SUB   EAX,0x40                    ; снятие маски
003bb58a  MOV   byte ptr [RCX + RDX*1 + -0x1],AL
003bb591  ADD   RDX,0x1
003bb595  MOVZX EAX,byte ptr [RSI + RDX*1]  ; = DAT_00478cc1...
003bb599  TEST  AL,AL
003bb59b  JNZ   0x003bb580
003bb5b1  RET
```

Аналитическое имя: `shrubbery_decode` (это подпись автора отчёта; в Ghidra функция называется `FUN_003bb560`).

Перекрёстные ссылки на функцию из экспорта Ghidra (`evidence/xrefs.txt`):

```
ref from 00488480 INDIRECTION        in <none>
ref from 004cd584 DATA               in <none>
ref from 001f6d61 UNCONDITIONAL_CALL in FUN_001f36e0@001f36e0
```

### 4.4 Условие выбора сообщения: `FUN_001f36e0 @ 0x001f36e0`

Пседокод (`evidence/decompiler.txt`):

```c
if (*local_808 == 0x21) {              // '!' — обязательный восклицательный знак
  if (local_728[1] == 0x69) {          // 'i'
    if (*local_728 != 0x4e) goto LAB_001f6af1;   // 'N'
    if (-1 < (int)uVar63) {
      local_7c8 = (char *)FUN_003bb560();        // получить сообщение
      uVar38 = 0;
      uVar61 = 0;
      goto LAB_001f3f42;                         // на вывод
    }
  }
}
```

Machine code из Listing (адреса Ghidra; в скобках — ELF VA = адрес минус `0x00100000`):

```
001f6ad0 (f6ad0)  CMP byte ptr [RSI],0x21        ; '!'
001f6ad9 (f6ad9)  CMP byte ptr [RAX + 0x1],0x69  ; 'i'
001f6ae3 (f6ae3)  MOV EDX,0x258                  ; 600 — индекс команды
001f6ae8 (f6ae8)  CMP byte ptr [RAX],0x4e        ; 'N'
001f6aeb (f6aeb)  JZ 0x001f6d5d
001f6d5d (f6d5d)  TEST EDX,EDX
001f6d5f (f6d5f)  JS 0x001f6d13                  ; команда не распознана
001f6d61 (f6d61)  CALL 0x003bb560                ; вызов декодера
001f6d6c (f6d6c)  MOV qword ptr [RSP + 0x1b0],RAX
001f6d74 (f6d74)  MOV RSI,RAX
001f6d77 (f6d77)  JMP 0x001f3f42
```

Если `!` нет, ветка не срабатывает и формируется строка `E492: Not an editor command` (см. `dcgettext(..., s_E492__Not_an_editor_command_00520e60, 5)` и `0x001f6c4f` в пседокоде/листинге). Это объясняет разницу между `:Ni!` и `:Ni`, наблюдаемую при запуске.

### 4.5 Передача на вывод

```
001f3f42  LAB_001f3f42
001f3f5f  TEST RSI,RSI
001f3f64  CMP byte ptr [RSI],0x0
001f3f93  CALL 0x004548d0                 ; FUN_004548d0(сообщение)
```

Соответствующий пседокод:

```c
if (*local_7c8 != '\0') {
  if (DAT_00535a28 != local_7c8) {
    strcpy(DAT_00535a28, local_7c8);
    local_7c8 = DAT_00535a28;
  }
  FUN_004548d0(local_7c8);
}
```

Аналитические подписи: `ex_command_dispatch` = `FUN_001f36e0 @ 0x001f36e0`, `msg_output` = `FUN_004548d0 @ 0x004548d0`. Что `FUN_004548d0` является функцией вывода сообщений, установлено по месту вызова и типу аргумента (указатель на строку); отдельного динамического трассирования этого вызова не проводилось.

### 4.6 Соответствие ветвей трём запускам

| Наблюдение | Ветка в коде |
|---|---|
| `:Ni!` → сообщение | `'!'` (0x21), `'i'` (0x69), `'N'` (0x4e), индекс 600 ≥ 0 → `CALL 0x003bb560` → `CALL 0x004548d0` |
| `:Ni` → `E492` | нет `0x21` на текущей позиции → переход в общую ветку `s_E492...` |
| `:DefinitelyNotAVimCommand` → `E492` + `Press ENTER...` | не совпал ни один из трёх байтов и индекс команды отрицательный → общая ветка ошибки; длинный текст вызвал приглашение подтверждения |

### 4.7 Иллюстрации

Снимки сделаны в реальной графической сессии (`DISPLAY=:0.0`, `import -window root`), `qterminal` и GUI Ghidra проекта `vim-analysis-project-v7`):

- `screenshots/vim_ni_bang.png` — сообщение в Vim.
- `screenshots/ghidra_decoder_addr.png` — Listing с ссылкой на данные строки (`DAT_00478cbf`, чтение `$00478cc1`).
- `screenshots/ghidra_decompiler_decoder.png` — Decompiler `FUN_003bb560` с `(&UNK_00478cc0)` и `-0x40`.
- `screenshots/ghidra_decompiler_condition.png` — Decompiler `FUN_001f36e0` с условием `0x21 / 0x69 / 0x4e`, `uVar63 >= 0` и вызовом `FUN_003bb560`.

Остальные материалы (`evidence/*.txt`, `evidence/ghidra.log`) получены в headless-режиме.

## 5. Динамическая проверка

Каждая команда выполнялась в отдельном чистом процессе через настоящий псевдотерминал (Python `pty`):

```sh
LC_ALL=C TERM=xterm ./vim-bin -Nu NONE -i NONE -n
# после появления редактора вводилась команда, затем ENTER, затем :qa!
```

Скрипт `scripts/runtime_probe.py`; таймаут реакции 2.5 с; приглашение обрабатывалось отправкой ENTER; выход — `:qa!`. Сырые выводы — `evidence/run_*.raw`, читаемые — `evidence/run_*.txt`, сводка — `evidence/runtime.txt`.

| Команда | Фактический результат | Приглашение «Press ENTER…» |
|---|---|---|
| `:Ni!` | `Do you demand a shrubbery?` | нет |
| `:Ni` | `E492: Not an editor command: Ni` | нет |
| `:DefinitelyNotAVimCommand` | `E492: Not an editor command: DefinitelyNotAVimCommand` | да, подтверждено ENTER |

Выдержка из terminal-лога:

```
--- after :Ni! ---
:Ni!
Do you demand a shrubbery?
--- after :Ni ---
:Ni
E492: Not an editor command: Ni
--- after :DefinitelyNotAVimCommand ---
:DefinitelyNotAVimCommand
E492: Not an editor command: DefinitelyNotAVimCommand

Press ENTER or type command to continue
```

**Роль `!`:** по наблюдаемому поведению восклицательный знак обязателен — `:Ni` не работает; по коду это проверка `CMP byte ptr [RSI],0x21` и переход в специальную ветку только при наличии `!`. Здесь `!` не «сила» произвольной команды, а часть распознаваемой скрытой команды `Ni!` (индекс 600 в таблице команд). Сценарий, при котором `:Ni` и `:Ni!` вели бы себя одинаково, на этой сборке не подтвердился.

## 6. Роль OpenCode в автоматизации импорта, экспорта и проверки

OpenCode выполнил работу от начала до конца без ручного участия пользователя:

1. Проверил инструменты и версии, создал рабочую папку, скопировал Vim и зафиксировал хеш и среду.
2. Написал и запустил `scripts/runtime_probe.py` (три чистых pty-запуска) и `scripts/find_runtime_string.py` (поиск строки в памяти процесса).
3. Создал Java-скрипты Ghidra `GhidraFindNi.java`, `DisableSlowAnalyzers.java`, запустил их через `analyzeHeadless` с `-scriptPath`/`-postScript`/`-preScript`, прочитал журнал, исправил ошибки компиляции скрипта (API `findBytes`, пакеты `Data`/`DataIterator`, тип `Scalar.getValue`) и ошибки таймаута анализа, затем повторил запуск до успешного результата.
4. Скриптами `extract_evidence.py`, `extract_decomp.py`, `make_runtime_report.py` преобразовали вывод Ghidra и pty-логи в структурированные evidence-файлы.
5. Сделал реальные скриншоты через `qterminal`, `xdotool`, `import` и GUI Ghidra.
6. Создал и проверил `report.md` и `report.docx`, сверил хеш, таблицу и адреса с экспортом.

## 7. Вывод о скрытой возможности

Гипотеза **подтверждена на этой сборке**: Vim `9.2.858` (пакет `2:9.2.0858-1+b1`) действительно содержит скрытую возможность — команду `:Ni!`, которая выводит `Do you demand a shrubbery?`.

Подтверждённые условия работы:

- команда вводится в обычном cmdline-режиме (`/` не используется), регистр имеет значение: `Ni` с заглавной `N` и строчной `i`;
- восклицательный знак обязателен: `:Ni` даёт `E492`;
- сообщение хранится в бинарнике в виде байт + `0x40` по file offset `0x378cc0` (Ghidra `0x00478cc0`) и декодируется функцией `FUN_003bb560 @ 0x003bb560` вычитанием `0x40` в глобальный буфер `DAT_00535a28`;
- выбор ветки происходит в `FUN_001f36e0 @ 0x001f36e0` по байтам `0x21`, `0x69`, `0x4e` и индексу команды 600; результат передаётся через `0x001f3f42` в `FUN_004548d0 @ 0x004548d0`;
- версию Vim не изменяли, исследовалась только локальная копия `vim-bin`.

Разделение доказательств:

- **Подтверждено наблюдением:** вывод сообщения для `:Ni!`, ошибки для двух других команд, наличие приглашения `Press ENTER...`, presence строки в куче во время работы.
- **Установлено дизассемблером/пседокодом:** адрес и маска данных, цикл декодирования, байты условия, индекс команды 600, адрес вызова и передачи на вывод.
- **Не трассировалось динамически:** сам вызов `FUN_004548d0` и локальные переменные `local_808`/`local_728` не отслеживались точкой останова; их назначение выведено из пседокода и машинного кода.

## 8. Приложение: перечень файлов и воспроизведение

### Файлы

| Путь | Назначение |
|---|---|
| `report.md`, `report.docx` | отчёт |
| `vim-bin` | исследовамая копия Vim (SHA-256 `4de58d7f…76`) |
| `evidence/environment.txt` | версии, путь оригинала, ELF, размер, хеши |
| `evidence/runtime.txt` | сводка динамической проверки |
| `evidence/run_ni_bang.raw/.txt`, `run_ni.raw/.txt`, `run_bogus.raw/.txt` | сырые и читаемые terminal-выводы |
| `evidence/strings.txt` | поиск открытой строки и обнаружение замаскированных байт |
| `evidence/xrefs.txt` | перекрёстные ссылки, адреса, функции |
| `evidence/decompiler.txt` | пседокод `FUN_003bb560` и релевантные фрагменты `FUN_001f36e0` |
| `evidence/listing.txt` | машинный код с адресами условия и вызова |
| `evidence/ghidra.log` | полный журнал analyzeHeadless |
| `evidence/ghidra-script-test.log`, `ghidra-script-test2.log` | журналы неудачных итераций скрипта (сохранены) |
| `scripts/runtime_probe.py` | три pty-запуска |
| `scripts/find_runtime_string.py` | поиск строки в памяти процесса |
| `scripts/GhidraFindNi.java` | основной Java-скрипт Ghidra |
| `scripts/DisableSlowAnalyzers.java` | отключение медленных анализаторов |
| `scripts/extract_evidence.py`, `extract_decomp.py`, `make_runtime_report.py` | формирование evidence из логов |
| `project/vim-analysis-project-v7.gpr`, `project/vim-analysis-project-v7.rep/` | проект Ghidra с импортированным `vim-bin`; `.gpr` — пустой файл-маркер, данные проекта лежат в `.rep/` |
| `screenshots/*.png` | реальные снимки графической сессии |

### Краткие шаги воспроизведения

```sh
cd /home/kali/practice10/vim-analysis

# 1. Та же копия и хеш
cp -L "$(readlink -f /usr/bin/vim)" vim-bin
sha256sum vim-bin    # 4de58d7f31ff07eee0544edf223651397988f48c3ae16f28870b8e55db437a76

# 2. Динамика (три отдельных чистых запуска)
python3 scripts/runtime_probe.py ./vim-bin evidence/run_ni_bang 'Ni!'
python3 scripts/runtime_probe.py ./vim-bin evidence/run_ni 'Ni'
python3 scripts/runtime_probe.py ./vim-bin evidence/run_bogus 'DefinitelyNotAVimCommand'

# 3. Открытая строка отсутствует; маска +0x40
strings -a -t x vim-bin | grep -F 'Do you demand a shrubbery?' || echo 'нет совпадений'

# 4. Статический анализ (новое имя проекта при повторном импорте)
/usr/share/ghidra/support/analyzeHeadless \
  /home/kali/practice10/vim-analysis/project vim-analysis-project-v7 \
  -import /home/kali/practice10/vim-analysis/vim-bin \
  -scriptPath /home/kali/practice10/vim-analysis/scripts \
  -preScript DisableSlowAnalyzers.java \
  -postScript GhidraFindNi.java \
  -analysisTimeoutPerFile 600 > evidence/ghidra.log 2>&1

# 5. Проверка адресов в экспорте
grep -E '00478cc0|003bb560|001f6d61|001f3f93' evidence/ghidra.log
```

При повторном импорте используйте новое имя проекта, чтобы не перезаписывать сохранённые материалы. Все адреса в отчёте — адреса Ghidra с image base `0x00100000`; file offset `0x378cc0` указан отдельно.
