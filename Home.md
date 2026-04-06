# Multi Threading - Python vs Net vs Rust
* test for like immediate user await'able for a response experience ... not super long calculations
* slaby test environment - some windows instance, debug mode...
* how to tell if each algo impl was tailored per language strong points? how to implement Ie: Merge Sort, Traveling Salesman etc with Rust in mind...


<img width="956" height="998" alt="Performance Comparison" src="https://github.com/user-attachments/assets/1c9e0eb6-a44c-4911-b40c-ae4e922ef955" />

Follow'ups:

# NET
* slnx vs old sln
* co nowego w net 10
* static vs non static w net 10 cos nowego, kontekst performance'u
* funkcja wewnatrz funkcji - pros cons i od kiedy tak wolno ?
* long notacja underscore 000_000...
* Interlocked Paraller.For(params... ()=>counter ?? state? i? ...
* Span<T> Memory<int>
* why this log with core count?
* peak memory measurement - managed heap (pamiec zarzadzana) vs working set (pamiec procesu), Process.GetCurrentProcess()
* Ai analiza algo co i dlaczego: W .NET Core implementacja równolegla (parallel) Merge Sort najlepiej sprawdza sie przy uzyciu Task Parallel Library (TPL). Zamiast tworzyc nowy watek dla kazdego podzialu, co mogloby doprowadzic do "eksplozji watków" i spadku wydajnosci, stosuje sie podejscie hybrydowe z tzw. progiem (threshold). wady i zalety technologi per problemy techniczne w domenie software lotniczej - pojedynczy uzytkownik vs wielu


# Python:
* porownanie kodu python do oryginalu net - analiza funkcja z afunkcje pod dyskusje
* follow up do zadan w git: 3 warianty: po prostu multithread, odbicie z net core + wpisanie dokladniej kwerendy z intencja using 3.14t with gil disabled with uv & virtual
* co to GIL?
* Latest Python 3 Release - Python 3.14.3, co w wersjach? w Pythonie 3.13+ wprowadzono tryb GIL-free (free-threaded, bez blokady GIL) Wersja Python 3.14 (Free-threaded) pozwala na rzeczywiste równolegle wykonywanie kodu na wielu rdzeniach bez blokady GIL. Aby to w pelni wykorzystac, uzywamy ThreadPoolExecutor
* python python3.13t vs python3.13 - experimaenatl - co to jest i czy tylko w tej multi-threading? Kiedy warto?
* what are runtimes? 
* python .\hello.py     vs    python hello.py     when running application...  shebang / wskazanie sciezki do interpretera?
* co to pip?
* rozszerzenie .py z kodem nieobowiazkowe
* snake_case lowe letters only for file names
* co to jest astral?? powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
* winget install --id=astral-sh.uv  -e
* po co ta blokada unsigned script i koniecznosc bypassu?
* co to jest uv python ??  - uv is (Rust-based) Python package manager and project manager designed to replace: pip, pip-tools, virtualenv, and pyenv

# Rust
* !!! Tryb Debug: Jesli uruchamiasz przez cargo run, kod jest bardzo wolny. Zawsze uzywaj cargo run --release do testów wydajnosciowych. Róznica moze byc 10-100 krotna.
* ! Generator: thread_rng() jest kryptograficznie bezpieczny (ChaCha12), co jest wolniejsze niz prosty Random z C#. Jesli zalezy Ci na ekstremalnej predkosci, uzyj biblioteki rand_pcg (generator typu PCG).
* cargo
* czy rust jest w C++? ocb...
* C++ linker ?
* rayon
* W jezyku Rust najbardziej idiomatycznym sposobem na stworzenie dynamicznej listy liczb calkowitych jest uzycie struktury Vec<T> (wektora). W przeciwienstwie do tablic ([T; N]), które maja staly rozmiar znany juz w czasie kompilacji, wektory przechowuja dane na stercie (heap) i moga dowolnie rosnac lub zmniejszac sie w trakcie dzialania programu.
* typ modul crate
* mod use 
* Rust uses snake_case (simple_threadable_monte_carlo_pi.rs) for all file and directory names.
* Structs follow UpperCamelCase (also known as PascalCase).
* surowy identyfikator: rng.gen() >> rng.r#gen() - Slowo gen stalo sie slowem zastrzezonym (reserved keyword) w nowszych wersjach Rusta (edycja 2024), poniewaz jest przygotowywane pod obsluge generatorów (coroutin).
* AI dobre follow'upy dalsze szlifowanie kodu:
* split_at_mut: W Rust nie uzywamy indeksów do dzielenia tablicy w rekurencji (ze wzgledu na bezpieczenstwo pamieci). Metoda ta dzieli jeden "slice" na dwa mniejsze, które mozna modyfikowac niezaleznie.
* rayon::join: To serce wielowatkowosci w Rust. Zamiast tworzyc nowy watek, system sprawdza, czy jakis inny watek procesora jest wolny i moze "ukrasc" zadanie. Jesli nie, wykonuje je na biezacym watku (brak narzutu).
* Pamiec: W metodzie merge tworzymy Vec. Przy tescie 100M elementów zuzycie pamieci bedzie widoczne, poniewaz Merge Sort nie jest algorytmem typu in-place.
* Czy chcesz dowiedziec sie, jak zoptymalizowac merge, aby uniknac czestych alokacji Vec (co znacznie przyspieszy sortowanie)?


