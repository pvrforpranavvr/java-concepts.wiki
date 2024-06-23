Mutex is the simplest type of synchronizer.Also known as Mutual Exclusion.

## Where to use

* To avoid race condition

## How to implment mutex

* Using synchronized keyword (Provides intrinsic lock)
* Using ReentrantLock (Explicit locking)
* Using semaphore (setting permit count as 1)