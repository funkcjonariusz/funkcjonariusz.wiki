Ta strona opisuje typowe problemy związane z uruchomieniem procesu eksfiltracji danych, dotyczące tylko serwerów HP ProLiant.

Jeśli masz problem i nie możesz znaleźć tu jego opisu, zajrzyj też do [tego artykułu](Problemy-ze-sprzetem-(uniwersalne)) (opisuje on problemy uniwersalne, które występują **również** na serwerach HP ProLiant).

## Porty USB nie działają (albo nie pozwalają na rozruch systemu)

Serwery HP ProLiant (wszystkie modele z wyjątkiem HP Microserver G7 i G10) mają w konfiguracji BIOS opcję całkowitego wyłączenia wszystkich **zewnętrznych** portów USB, lub zablokowania na nich możliwości rozruchu systemu.

**Rozwiązanie:** wejdź do konfiguracji BIOS (naciskając F9 po uruchomieniu serwera) i sprawdź, czy poniższe opcje są włączone:

<img src="https://payload.pl/wp-content/uploads/2021/04/hp-g8-usb2.jpg" height="250">
&nbsp;
<img src="https://payload.pl/wp-content/uploads/2021/04/hp-g8-usb1.jpg" height="250">


## Kali Linux nie wykrywa żadnych dysków poza swoim własnym i ewentualnie napędem DVD


This problem is related mostly to HP Smart Array P410 RAID controller. Fortunately, this controller is used almost exclusively for Windows+RAID1 configurations.

**Solution:** open the server front panel and remove the drive(s). **Connect them to normal desktop computer** and run Drive Badger there:

- drives being part of P410-managed **RAID1 should be seen as normal standalone drives** (if you connect both of them, data will be exfiltrated twice)
- drives being part of P410-managed RAID0 should be also seen, when both are connected - also manual RAID rescan using `mdadm` tool may be required
- drives being part of other configuration may require additional. manual reconfiguration, which would prevent them from working with P410 anymore - so instead of trying to exfiltrate them in-field, better just make block copies of them, and reassemble into working RAID later

Alternatively, you can download and install the latest version of `ssacli` package from [this page](http://downloads.linux.hpe.com/SDR/repo/mcp/ubuntu/pool/non-free/) (latest version [here](http://downloads.linux.hpe.com/SDR/repo/mcp/ubuntu/pool/non-free/ssacli-4.17-6.0_amd64.deb)), and try to assemble the original RAID manually (**don't try this, if you don't know this tool**).


## My console on HP ProLiant ML110 G7 gets flooded with lots of error messages:

```
DMAR: [DMA Read] Request device [01:00.2] PASID ffffffff fault addr f1fe4000 [fault reason 06] PTE Read access is not set
DMAR: DRHD: handling fault status reg 2
dmar_fault: 18311 callbacks suppressed
```

**Solution:** switch to root on console, and run:

`sysctl -w kernel.printk="3 4 1 3"`

This won't fix the source problem, but should stop further flooding the console.
