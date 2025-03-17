Java Memory Management is crucial aspect of JVM which ensures memory allocation, garbage collection and performance optimisation
It has heap memory, stack memory and garbage collection mechanism.

# Memory Area

## Heap Memory 
 * The largest memory area which is used for dynamic memory allocation
 *  Divided into regions
      * Young Generation
          * Eden space - New objects are created here 
          * Survivour space - Objects survived in Garbage collection in Eden space is moved here 
      * Metaspace - Introduced in Java 8+. stores class structures, method data, runtime constant pools, and annotations.static varibales and methods are loaded in metaspace. static variable and methods are loaded once per class and remains loaded until class is garbage collected.
      * PermGen - this is deprecated after Java 8 and replaced by Metaspace.

## Stack Memory
 * Stores local method calls, variables and reference to objects in heap.
 
# Garbage Collector
   it is responsible for **automatic memory reclaiming** by removing unreachable objects.
   
   *  Serial GC
        * Uses single threaded approach 
        * Suitable for small applications (single-threaded or with a small heap).
        * Pause application execution while performing GC(Stop-the-world)
        * Enable GC option by setting up -  **-XX:+UseSerialGC**

   * Prallel GC 
        * Uses multiple threads to speed up GC.
        * Focuses on high throughput (reduces GC time but allows longer pauses).
        * Pause application execution while performing GC(Stop-the-world)
        * Suitable for batch processing or high-throughput applications.
        * Enable GC option by setting up - **-XX:+UseParallelGC**

   * G1 Garbage Collector (G1GC)
        * G1GC is low latency, region based garbage collector. It is default GC Java 9 onwards
        * Instead of fix continuous regions, GC divides the heap memory into multiple small regions.
        * It has Young Generation, PermGen, Humongous(**For very large objects (larger than 50% of a region)**) and unused(**Free memory that JVM can allocate when needed.**) regions. Heap is divided into 1MB to 32MB size each regions, depending on total heap size
        * Concurrent garbage collection reduces "Stop-The-World" (STW) pauses.
        * Automatically prioritizes GC on the most garbage-filled regions first (hence "Garbage First").
        * It is default Java 9 onwards but can enable explicitly using  **-XX:+UseG1GC**

        Important JVM options for G1GC tuning
        -XX:MaxGCPauseMillis=<N>  ( Target GC pause time (default: 200ms))
        -XX:InitiatingHeapOccupancyPercent=<N>.   (When to trigger GC (default: 45% of heap).
        -XX:G1HeapRegionSize=<N>    (Region size (default: 1MB to 32MB, set automatically))
        -XX:+G1UseAdaptiveIHOP       (Dynamically adjust InitiatingHeapOccupancyPercent (default: enabled))
        -XX:ConcGCThreads=<N>       Number of concurrent GC threads.
        -XX:ParallelGCThreads=<N>   Number of parallel GC threads.

✅ Use G1GC if:
✔ Application has heap sizes larger than 4GB.
✔ You need predictable pause times (e.g., real-time apps, web servers).
✔ You are running Java 9+ (G1GC is default).

❌ Avoid G1GC if:
✖ Application has very small heap (<4GB) (use Parallel GC instead).
✖ You need maximum throughput (Parallel GC may be better).

