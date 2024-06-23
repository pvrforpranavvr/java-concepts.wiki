A race condition is a situation on concurrent programming where two or more concurrent threads needs to work with some shared resources which result in unexpected behavior. 

Also known as 

* Thread interference
* Race hazards 
* Data races.

Eg: In the below example multiple threads are depositing and withdrawing money from a shared resource. In our example the shared resource is **initialValue** variable. Since conccurrent threads modifying the same variable wich results in un-expected results which is called as race condition.

```
public class Banking {
    
    private int initialValue = 0;

    private void depositMoney(int value) {

        initialValue = initialValue + value;
    }


    private void withdrawMoney(int value) {


        initialValue = initialValue - value;
    }

    /**
     * Deposit value= 1000 * 100 = 100000
     * Withdraw value= 100 * 50 = 5000
     * So final value will be 95000
     */
    private void doOperations() {

        for (int i = 0; i < 100; i++) {
            new Thread(() -> depositMoney(1000)).start();
        }

        for (int i = 0; i < 50; i++) {
            new Thread(() -> withdrawMoney(100)).start();
        }
        try {
            Thread.sleep(6000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println("Current balance: " + initialValue);
    }

    public static void main(String[] args) {

        Banking banking = new Banking();

        banking.doOperations();
    }
}

```

Note: Run multiple times to see the variation in result. There is no guarantee that you can experince race condition all times. 

##### How to prevent
* You can prevent race condition, if you use "Atomic" classes
* Use synchronized keyword for method blocks (Proper synchronization)
* Using concurrent data structures
* Use immutable as much as possible
* Use semaphore with permit=1
* Use locks
##### How to handle
Race condition can be handled by **Mutex** or **Semaphores**

##### How to detect
* Multi threaded unit tests
* Code review
##### References
https://docs.oracle.com/javase/tutorial/essential/concurrency/interfere.html
