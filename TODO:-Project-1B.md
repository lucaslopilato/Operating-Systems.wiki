# TODO: Project 1B
## Task 1:
1. Follow fine-grain mutex implementation (Part A). Use semaphore primitive to synchronize access to every hashtable entry. 

- Modify _ThreadTest()_ to test hashtable (_[threadtest-submit.cc](http://www.cs.ucsb.edu/~cs170/projects/nachos/threads/threadtest-submit.cc)_ as a starting point)

2. Copy/revise files - _hashchain.h, hashchain.cc, rwlock.h, rwlock.cc_ from Part A into _threads_ directory

- Replace & expand file _threadtest.cc_ w/ the revised file _[threadtest.cc](http://www.cs.ucsb.edu/~cs170/projects/nachos/threads/threadtest-submit.cc)_

- Makefile needs to be modified, replace Makefile.common w/ revised _[Makefile.common](http://www.cs.ucsb.edu/~cs170/projects/nachos/Makefile.common)_

3. Add hashtable function _increment_ in _hashchain.cc_

- accomplishes `put(get(key)+value)` in one call
- `void HashMap::increment(int key, int value)`
- If old key value DNE, treat old value as 0. Add fine-grain synchronization to function increment()
- Note: [hashchain.h](http://www.cs.ucsb.edu/~cs170/projects/nachos/threads/hashchain.h) is updated to include increment() signature

4. [threadtest-submit.cc](http://www.cs.ucsb.edu/~cs170/projects/nachos/threads/threadtest-submit.cc) contains HashMap global variable "m" that is shared by all threads

- Nachos lock should ensure synchronized access to hashmap as discussed below
- This file has function `void tfunc(int id)` which already includes a set of predefined tests, can add your own test routines to test synchronized access to each entry in the Hashtable
- Insert some thread Yield() calls so that thread switching occurs during the test.
- The autograding will run your test and also replace this threadtest.cc with its own to access your hashtable concurrently

5. File [synch.cc](http://www.cs.ucsb.edu/~cs170/projects/nachos/threads/synch.cc) contains an implementation of the semaphore operaations `Semaphore::P()` and 'Semaphore::V()`

- use #ifdef / #endif preprocessor construct to bracket synchronization code in (rwlock.h/rwlock.cc) so that its compilation is controlled by the preprocessor symbol P1_SEMAPHORE

## Task 2:
- Wesley (implement the 4 Lock methods in synch.cc and add any thing necessary for synch.h)

## Task 3:
- Lucas (implement the 5 Condition methods in synch.cc and add any thing necessary for synch.h)