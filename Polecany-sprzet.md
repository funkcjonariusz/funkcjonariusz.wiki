## TODO: translate

**Funkcjonariusz jest instalowany na pojedynczym urządzeniu klasy USB Storage**:

- pen drivie
- dysku zewnętrznym SSD
- dysku zewnętrznym magnetycznym
- zwykłym dysku SATA podłączonym przez mostek USB

## Pen drive czy dysk zewnętrzny SSD?



In theory, SSD drives and pen drives work in the same way: inside they have a flash memory, a controller to manage operations on this memory, and USB bridge. But at a closer look:

- SSD drives have completely different types of memory, with different (much better) parameters (allowing faster writes, degrading much slower, because of bigger size, better heat management and optimizations to work parallel) - while memory chips for pen drives are designed mainly for miniaturization at all cost
- SSD drives mostly have a few separate memory chips, to allow parallel writes and slow down the degradation process
- SSD controller itself is also different, more powerful, often with dedicated RAM memory for buffering write operations

These differences make **SSD drives much more powerful in means of write performance and durability, than pen drives**. On the other hand, SSD drives are more expensive, and bigger, harder to hide and operate, especially comparing to models like SanDisk Ultra Fit or Samsung Fit Plus.

### UASP support

UASP (USB Attached SCSI Protocol) is a data transmission protocol, allowing USB Storage devices to communicate using SCSI standard and achieve faster data transfers. It was introduced a part of USB 3.0 standard, however it can also work with USB 2.0, assuming use of compatible hardware, firmware and drivers.

You can read more about UASP on [Wikipedia](https://en.wikipedia.org/wiki/USB_Attached_SCSI).

#### Checking, if the USB device supports UASP

On Linux console, run `lsusb -t`, and look at the `Driver` field:

```
Port 3: Dev 9, If 0, Class=Mass Storage, Driver=uas, 5000M          # UASP on USB 3.0
Port 3: Dev 14, If 0, Class=Mass Storage, Driver=uas, 480M          # UASP on USB 2.0
Port 1: Dev 6, If 0, Class=Mass Storage, Driver=usb-storage, 5000M  # no UASP support
```

Then run `lsusb` and match `Port` and `Dev` numbers, to read the device name.

### Magnetic drives

Magnetic (classic) hard drives are not suitable for "production" use with Drive Badger because of several reasons: bigger weight and size, fragility and relatively low performance are the most important ones.

On the other hand, magnetic drives can handle theoretically unlimited number of write operations, where both pen drives and SSD drives are degrading. This makes magnetic drives a good choice for development/testing use, if you eg. develop functional extensions for Drive Badger and want to test each code revision: they are cheaper, more durable for rewriting over and over again, and slower, which makes it easier to spot any problems.


## Recommended pen drive models

1. SanDisk Ultra Fit, first generation models:

- size up to 128 GB
- great write performance at the beginning, but quickly degrading with each write cycle
- metal enclosure
- discrete look, easy to confuse with Bluetooth dongle for wireless mouse etc.
- hard to buy (replaced by second generation)

<img src="https://encrypted-tbn2.gstatic.com/shopping?q=tbn:ANd9GcRM8ptE9vwE--VHcx2vUSqwO0epPjJ5MHgRCGAaZ7qR3i9pFJ7u&usqp=CAE" width="200">

2. SanDisk Ultra Fit, second generation models:

- size up to 256 GB
- black plastic enclosure, less durable physically
- a bit less discrete look

<img src="https://encrypted-tbn0.gstatic.com/shopping?q=tbn:ANd9GcQ5jNcjqWs18VgZuEq9MJ_c0Tt1Yl4zI-gKfqZtjFRqw0NjMS26665u8JFjRUTMeUFXUXdCOv4&usqp=CAE" width="200">

3. Samsung Fit Plus:

- size up to 256 GB
- faster than SanDisk Ultra Fit, degrading slower
- much more noticeable, when connected

<img src="https://images.samsung.com/is/image/samsung/pl-usb-3-1-flash-drive-fit-plus-muf-256ab-eu-rperspectiveblack-thumb-109059145" width="200">

## Recommended external SSD drive universal models

1. Samsung Portable SSD T5:

- size up to 2 TB
- supports UASP

<img src="https://images.samsung.com/is/image/samsung/pl-portable-ssd-t5-b2b-mu-pa1t0b-eu-dynamicblack-94614801?$684_547_PNG$" width="300">

2. SanDisk Extreme 500 Portable SSD:

- size up to 1 TB
- most resistant to negative external conditions (waterproof, dustproof etc.)
- hard to buy, replaced by the newer generation below

<img src="https://www.storagereview.com/wp-content/uploads/2016/05/StroageReview-SanDisk-Extreme-510.jpg" width="300">

3. SanDisk Extreme Portable SSD:

- size up to 2 TB
- supports UASP
- very similar hardware to Samsung Portable SSD T5 (see [detailed comparison](https://www.mbreviews.com/samsung-t5-vs-sandisk-extreme-ssd/))

<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSh7Xh_s7U7jB_x2WRe4hxXnMhRICxLTszjug&usqp=CAU" width="300">


## Recommended external SSD drive NVMe models

These drives are NVMe models, not SATA.

Theoretically NVMe standard is backwards compatible with SATA, but there are many older motherboards that don't work properly with NVMe, even when attached via USB - so using NVMe models is recommended only for bigger operations, where you have several computers to exfiltrate, several target drives, and an option to choose an alternative drive for any particular computer, that doesn't work with NVMe drive.

1. Samsung Portable SSD T7 (and T7 Touch):

- size up to 2 TB
- similar look as T5, a bit bigger

2. SanDisk Extreme Pro Portable SSD:

- size up to 2 TB

<img src="https://images.mymemory.co.uk/resize/ZT0xMjA5NjAwJmg9NTAwJnE9NzUmdD1vdXRib3VuZCZ1cmw9aHR0cHMlM0ElMkYlMkZzdGF0aWMubXltZW1vcnkuY28udWslMkZtZWRpYSUyRmNhdGFsb2clMkZwcm9kdWN0JTJGRSUyRnglMkZFeHRyZW1lLVByby1TU0QtM18yLmpwZyZ3PTUwMA==/" width="250">


## Recommended external SSD drive Thunderbolt models

**These are Thunderbolt 3 drives, not USB** - they work only with Apple computers.

1. Samsung Portable SSD X5 Thunderbolt 3:

- size up to 2 TB
- the fastest possible model

<img src="https://images.samsung.com/is/image/samsung/pl-portable-ssd-x5-mu-pb2t0b-eu-dynamicgray-115090430?$684_547_PNG$" width="300">



## Additional materials

- [Recommended and not recommended SSD models (article in polish language)](https://payload.pl/pen-drive-czy-ssd/)
- [SSD Buying Guide + lots of other related links](https://ssd.borecraft.com/)
- [Spreadsheet with SSD models and their technical parameters](https://docs.google.com/spreadsheets/d/1B27_j9NDPU3cNlj2HKcrfpJKHkOf-Oi1DbuuQva2gT4/edit#gid=0)
- [How Reliable are SSDs? (by BackBlaze)](https://www.backblaze.com/blog/how-reliable-are-ssds/)