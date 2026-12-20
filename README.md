# LRU Cache Implementation in Java

## Project Description
This project implements a Least Recently Used (LRU) Cache using Java with a HashMap and Doubly Linked List.

The cache stores data up to a fixed capacity. When the capacity is full, the least recently used element is removed automatically.

## Technologies Used
- Java
- HashMap
- Doubly Linked List
- Multithreading
- Synchronization

## Implementation Details

1. **HashMap:** Stores keys and their corresponding nodes for fast lookup.
2. **Doubly Linked List:** Maintains the order of recently used elements.
3. **get(key):** Returns the value and moves the accessed element to the front.
4. **put(key, value):** Inserts a new element or updates an existing element.
5. **LRU Eviction:** Removes the least recently used element when the cache reaches its capacity.
6. **Thread Safety:** Uses synchronized methods to ensure safe access by multiple threads.

## How It Works

1. Newly inserted or accessed elements are placed at the front.
2. The most recently used element stays at the front.
3. The least recently used element stays at the end.
4. When the cache becomes full, the last element is removed.
5. Both get() and put() operations take O(1) time.

## Time and Space Complexity

| Operation | Complexity |
|---|---|
| get() | O(1) |
| put() | O(1) |
| Space Complexity | O(capacity) |

## How to Run

1. Install JDK 17 or later.
2. Save the program as `LRUCache.java`.
3. Open the terminal in the project folder.
4. Compile the program:
bash
javac LRUCache.java
5. Run the program:
bash
java LRUCache

## Sample Operations

java
LRUCache lru = new LRUCache(2);

lru.put(1, 10);
lru.put(2, 20);

System.out.println(lru.get(1));

lru.put(3, 30);

System.out.println(lru.get(2));
System.out.println(lru.get(3));


## Expected Output
10
-1
30

## Key Features
- Efficient cache management.
- Fixed cache capacity.
- O(1) get and put operations.
- Automatic removal of least recently used elements.
- Thread-safe operations using synchronized methods.
- Implemented without using LinkedHashMap.

## Conclusion

This project demonstrates the implementation of an LRU Cache using HashMap and Doubly Linked List, along with Java synchronization to achieve efficient and thread-safe cache operations.
