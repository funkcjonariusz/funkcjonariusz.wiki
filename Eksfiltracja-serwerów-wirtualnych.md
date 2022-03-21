Funkcjonariusz potrafi rekurencyjnie eksfiltrować maszyny wirtualne na serwerach VMware i Hyper-V.

## Dlaczego potrzebny jest osobny tryb eksfiltracji maszyn wirtualnych?

Z punktu widzenia eksfiltracji danych, głównym problemem z serwerami wirtualnymi jest rezerwacja przestrzeni dyskowej. Każda maszyna wirtualna ma swój dysk twardy, którego tylko niewielką część zajmują dane warte eksfiltracji. Cała reszta to:

- wolna przestrzeń - tak jak w każdym innym komputerze, tylko pomnożona przez ilość osobnych maszyn wirtualnych i ich dysków
- dane, które i tak zostałyby pominięte dzięki [regułom wykluczającym](Reguły-wykluczające)

Przykładowa maszyna wirtualna z Windows 10 może mieć dysk 300 GB, na którym:

- 55 GB jest zajęte przez pliki systemu Windows (w tym wielki katalog WinSxS ze sterownikami)
- 10 GB jest zajęte przez pliki tymczasowe takie jak `pagefile.sys`
- zaledwie 18 GB jest zajęte przez pliki choć trochę warte eksfiltracji
- ponad 200 GB to wolna przestrzeń

Funkcjonariusz w standardowej konfiguracji widzi tylko pliki z obrazami dysków wirtualnych i musi je kopiować w całości, co w oczywisty sposób marnuje miejsce na Twoim urządzeniu.

Podczas eksfiltracji serwerów Windows, które poza klasycznymi usługami typu bazy danych, obsługują dodatkowo np. 1-5 maszyn wirtualnych, najczęściej nie jest to problemem. Ale eksfiltrując duże, specjalizowane serwery wirtualizacyjne z setkami maszyn wirtualnych, bez zaglądania do środka tych maszyn szybko skończyłoby się miejsce na każdym, nawet największym dostępnym na rynku dysku.

## Jak to działa?

1. Po starcie komputera, Funkcjonariusz rozpoznaje podłączone dyski twarde i partycje na nich.
2. Każda partycja po kolei jest montowana i eksfiltrowana - a przed samą eksfiltracją, przetwarzana przez [hooki](Hooki).
3. [`hook-virtual`](https://github.com/drivebadger/hook-virtual) skanuje partycję w poszukiwaniu plików z obrazami dysków wirtualnych (`*.vmdk` dla VMware, `*.vhd` i `*.vhdx` dla Hyper-V).
4. Wszystkie znalezione obrazy są rekurencyjnie montowane jako partycje i eksfiltrowane.
5. Jeśli eksfiltracja danego dysku wirtualnego się nie powiedzie (bo np. system plików w środku jest uszkodzony i wymaga ręcznej naprawy), dysk taki jest kopiowany w całości (i kompresowany w tle), aby można było go na spokojnie obrobić ręcznie.
6. Reguły wykluczające z zestawu [`exclude-virtual`](https://github.com/drivebadger/exclude-virtual) wykluczają obrazy dysków wirtualnych z eksfiltracji w normalnym trybie.


## Instalacja

[Tutaj](Instalacja#faza-3-instalacja-funkcjonariusza) znajdziesz instrukcję, jak instalować dodatkowe [hooki](Hooki) i [repozytoria konfiguracyjne](Konfiguracja). Cała konfiguracja specjalnego trybu obsługi serwerów wirtualnych sprowadza się do doinstalowania 2 repozytoriów opcjonalnych, a następnie - również opcjonalnie - konfiguracji kilku opisanych niżej ustawień szczegółowych (głównie jeśli znasz już konfigurację serwerów ofiary i chcesz szczegółowo dostosować do nich zachowanie Funkcjonariusza).

```
git clone https://github.com/drivebadger/exclude-virtual /opt/drivebadger/config/exclude-virtual
git clone https://github.com/drivebadger/hook-virtual /opt/drivebadger/hooks/hook-virtual
```


## Obsługiwane hiperwizory

#### VMware

- wszystkie produkty używające [VMFS w wersji 6](https://docs.vmware.com/en/VMware-vSphere/7.0/com.vmware.vsphere.storage.doc/GUID-7552DAD4-1809-4687-B46E-ED9BB42CE277.html) (ESXi 6.5 lub nowszy)
- wszystkie produkty typu "hosted virtualization" (działające na bazie normalnego systemu operacyjnego, głównie Windows)

#### Hyper-V

- wszystkie samodzielne wersje Hyper-V używające systemu plików NTFS
- wszystkie instancje Hyper-V działające w pełnym Windows


## Ograniczenia

#### Ograniczenia związane z VMware

- system plików VMFS w wersji starszej niż 6 nie jest obsługiwany
- zagnieżdżona wirtualizacja z użyciem VMFS nie jest obsługiwana

#### Ograniczenia związane z Hyper-V

- [obrazy różnicowe AVHD/AVHDX](https://www.vembu.com/blog/hyper-v-file-extensions/) nie są obsługiwane
- wszystkie zmiany od ostatniego snapshota, zawarte w obrazach różnicowych AVHD/AVHDX, będą pominięte (a dane utracone)
- [system plików ReFS](https://www.vembu.com/blog/windows-server-2016-hyper-v-refs-vs-ntfs/) nie jest obsługiwany
- [Cluster Shared Volumes](https://docs.microsoft.com/en-us/windows-server/failover-clustering/failover-cluster-csvs) nie są obsługiwane
- tryb parawirtualizacji Hyper-V w VirtualBox z użyciem dysków VDI nie jest obsługiwany

#### Szyfrowanie dysków twardych

- na poziomie poszczególnych maszyn wirtualnych, [szyfrowanie dysków twardych](Szyfrowanie-dyskow) nie jest obsługiwane (z wyjątkiem trybu [pass-through w systemach VMware](https://admirableadmin.de/314/pass-through-disks-into-esxi-vm), gdzie tak naprawdę podpięty do maszyny wirtualnej dysk fizyczny zawiera normalną strukturę z partycjami itd.)
- na poziomie serwerów fizycznych, wspierane są systemy plików NTFS zaszyfrowane [Bitlockerem](Szyfrowanie-dyskow-(Bitlocker)) lub [VeraCryptem](Szyfrowanie-dyskow-(VeraCrypt))


## Konfiguracja szczegółowa

#### Obsługa wirtualizacji zagnieżdżonej (nested virtualization)

Przeszukiwanie kontenerów VHD/VHDX/VMDK pod kątem kolejnych (zagnieżdżonych) kontenerów VHD/VHDX/VMDK działa bardzo, bardzo powoli - dlatego też standardowo jest wyłączone (co prowadzi do potencjalnej utraty danych, jeśli ofiara używa zagnieżdżonych maszyn wirtualnych VMware/Hyper-V - co na szczęście jest bardzo rzadkie, gdyż w takich przypadkach raczej używa się innego oprogramowania i innych rozszerzeń plików z obrazami dysków twardych).

Jeśli jednak chcesz włączyć przeszukiwanie maszyn wirtualnych VMware/Hyper-V pod kątem wirtualizacji zagnieżdżonej, musisz utworzyć na urządzeniu z Funkcjonariuszem 3 pliki (osobno dla każdego typu kontenera):

- `/opt/drivebadger/config/.allow-nested-vhd`
- `/opt/drivebadger/config/.allow-nested-vhdx`
- `/opt/drivebadger/config/.allow-nested-vmdk`



#### Task spooler and Qemu: speed vs reliability

[`hook-virtual`](https://github.com/drivebadger/hook-virtual) hook uses [task-spooler](https://github.com/justanhduc/task-spooler) to queue exfiltration tasks for each VHD/VHDX/VMDK container. By default, it runs only 1 task at a time (except when container needs to be copied as raw file).

To speed up the exfiltration process, you can set task spooler to execute 2 (or more) simultaneous tasks, by executing the following command on console:

`tsp -S 2`

However, exfiltration of VHD/VHDX/VMDK container relies on Qemu, which is very susceptible to all sorts of problems with these containers, or filesystems inside them. And error handling of Qemu running in multiple instances is very unreliable, so running multiple tasks simultaneously can cause random rsync failures, and in the worst scenario can even lock the whole exfiltration process.

Also, running more than 3 simultaneous tasks for Hyper-V, or more than 4 for VMware will almost certainly cause data loss.

#### Compression methods

When VHD/VHDX/VMDK container cannot be fully exfiltrated for some reason:

- listing internal filesystems fails
- exfiltrating any of these filesystems fails or ends prematurely (eg. rsync or Qemu is killed)

then such container is copied to your target drive as a file. Since it was already excluded by [rules](Reguły-wykluczające) from [`exclude-virtual`](https://github.com/drivebadger/exclude-virtual), it needs to be copied separately - this is done by [`copy-compress.sh`](https://github.com/drivebadger/hook-virtual/blob/master/helpers/copy-compress.sh) script, which compresses copied images on-the-fly.

There are many possible compression methods and levels available:

- `lz4` - the fastest one, minimal memory footprint, still achieves very good compression ratio
- `gzip` - the most compatible and universal, quite fast
- `pigz` - multi-core alternative to gzip (best performance when compressing small number of images on big CPUs, but problematic otherwise)
- `xz` - the best compression, but very slow (impractical in most cases)
- `bzip2` - very good compression (worse than `xz`/LZMA2), still very slow

What you should choose and when:

- in most cases, or **when you don't know the exact characteristics of exfiltrated server(s)**, you should use either `lz4` or `gzip`
- `pigz` might be better for big CPUs and small number of virtual machines, but with large virtual drives
- `xz` might be better for big CPUs, lots of RAM and big number of virtual machines, having small virtual drives
- `bzip2` is better than `xz` for big CPUs but small RAM

### Performance

Performance comparison for fresh installed 80GB Solaris 11 drive image, compressed on Core i7-3770:

- `lz4 -1` - 12 minutes
- `gzip -6` - 31 minutes
- size difference: ~0.8GB (1%)

### Default settings

The current default is `lz4 -1`. You can change it:

- by forking [this repository](https://github.com/drivebadger/hook-virtual) and adjusting [this script](https://github.com/drivebadger/hook-virtual/blob/master/helpers/copy-compress.sh) - and then deploying your fork instead of the original repository to your devices
- by changing this script locally on selected devices - **this is the preferred way, when you have already seen the victim's servers and want to adjust the exact behavior of each Drive Badger device to each virtualization server**
