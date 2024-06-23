Mutex is the simplest type of synchronizer.Also known as Mutual Exclusion.

## Where to use

* To avoid race condition
* They are often used for mutual exclusion, where only one thread can access a resource at a time.

## How to implment mutex

* Using synchronized keyword (Provides intrinsic lock)
* Using ReentrantLock (Explicit locking)
* Using semaphore (setting permit count as 1)