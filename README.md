# ParallelSha1Search

Десять реализаций одной задачи на C++ — поиска семисимвольной строки по SHA-1.

## Реализации

| Каталог | Модель | Платформа |
|---|---|---|
| `5_brute` | Последовательный перебор | macOS / Linux / Windows |
| `std_thread` | Потоки стандартной библиотеки | macOS / Linux / Windows |
| `pthread_create` | POSIX threads | macOS / Linux |
| `fork` | Отдельные процессы | macOS / Linux |
| `5_omp` | OpenMP | С компилятором и runtime OpenMP |
| `MPI_2` | Обмен MPI между процессами | С установленным MPI |
| `MPI_collective` | Коллективные операции MPI | С установленным MPI |
| `CreateThread` | WinAPI threads | Windows |
| `CreateProcess` | WinAPI processes | Windows |
| `cuda` | CUDA kernel | NVIDIA GPU + CUDA Toolkit |

Код и примеры запуска лежат в `implementations/`.

## Быстрый старт

Для базовой сборки нужны компилятор C++17, CMake 3.18 или новее и поддержка потоков. Для тестов нужен Python 3.8 или новее.

```bash
git clone https://github.com/lioiioiioil/ParallelSha1Search.git
cd ParallelSha1Search
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
printf '28a2f4f4403abf7b4e9bea6683a82ad529aca211\n' | ./build/std_thread
```

Ожидаемый результат — `000000a`. Хеш вводится строчными шестнадцатеричными символами. MPI, OpenMP и CUDA подключаются отдельно.

Пример сборки с MPI.

```bash
cmake -S . -B build-mpi -DENABLE_MPI=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build-mpi --parallel
printf '28a2f4f4403abf7b4e9bea6683a82ad529aca211\n' | mpiexec -n 9 ./build-mpi/mpi_collective
```

Для OpenMP и CUDA укажите `-DENABLE_OPENMP=ON` или `-DENABLE_CUDA=ON`. Команды сборки с Apple Clang и libomp есть в [примерах OpenMP](implementations/5_omp/examples.txt).

## Проверка

```bash
python3 scripts/smoke_test.py --build-dir build
# Или, если Python найден при конфигурации CMake:
ctest --test-dir build --output-on-failure
```

Скрипт проверяет базовые реализации на трёх примерах с известными ответами и ограничивает время каждого запуска. Для многоконфигурационной сборки укажите `--build-dir build/Release`.

## Границы эксперимента

Поиск перебирает семь символов из `0-9`, `a-z` и `A-Z`. `sha1.hpp` рассчитан на семь байтов. Число потоков и процессов в части реализаций задано в коде. Проверка формата входа минимальна, полный перебор может занять много времени.

12 октября 2026 года на macOS с Apple Silicon прошли 12 коротких проверок для `serial`, `std_thread`, `pthread_search` и `fork_search`. CUDA, MPI, OpenMP и Windows-варианты в той проверке не запускались. Сравнимых замеров скорости пока нет.
