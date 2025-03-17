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

    * G1 Garbage collector (GIGC)
        * G1GC is low latency, region based garbage collector. It is default GC Java 9 onwards
        * Instead of fix continuous regions, GC divides the heap memory into multiple small regions. 
        * It has Young Generation, PermGen, Humongous and unused regions