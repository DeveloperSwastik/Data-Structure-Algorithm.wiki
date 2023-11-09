# Sorting & Sorting Algorithms

## Table of Contents

01. [Definition](#definition)
02. [Key Concepts](#key-concepts)
03. [Common Sorting Algorithms](#common-sorting-algorithms)
04. [Applications](#applications)
05. [Sorting in Real Life](#sorting-in-real-life)
06. [Time and Space Complexity](#time-and-space-complexity)
07. [Optimizations](#optimizations)
08. [Selection of Sorting Algorithm](#selection-of-sorting-algorithm)
09. [Trade-offs](#trade-offs)
10. [Sorting as a Foundation](#sorting-as-a-foundation)
11. [Characteristics of Sorting](#characteristics-of-sorting)
    - [Internal Sorting VS External Sorting](#internal-sorting-vs-external-sorting)
    - [Stable Sorting VS Unstable Sorting](#stable-sorting-vs-unstable-sorting)
    - [Online Sorting VS. Offline Sorting](#online-sorting-vs-offline-sorting)
12. [Types of Sorting]()

## Definition
Sorting is a process of arranging elements systematically, typically in ascending or descending order, based on certain criteria. It brings order to a collection of items, making it easier to search, retrieve, and analyze the data.

## Key Concepts
- **Comparison:** Sorting often involves comparing elements using a defined relationship (less than, equal to, greater than).
- **Stability:** Some sorting algorithms maintain the relative order of equal elements, preserving patterns within the data.
- **In-place Sorting:** Sorting algorithms that rearrange elements within the existing data structure without requiring additional memory.

## Common Sorting Algorithms
Various sorting algorithms exist, each with its own advantages and disadvantages. Examples include Bubble Sort, Selection Sort, Insertion Sort, Merge Sort, Quick Sort, and more.

## Applications
- **Database Management:** Sorting is crucial for organizing and efficiently retrieving data in databases.
- **Search Algorithms:** Sorted data allows for more efficient search operations using algorithms like binary search.
- **User Interfaces:** In graphical interfaces, sorting is used to present information in a logical and user-friendly manner.

## Sorting in Real Life
Think of sorting as arranging books on a shelf. It's much easier to find a specific book when they are organized by author, title, or genre.

## [Time and Space Complexity](https://github.com/DeveloperSwastik/Data-Structure-Algorithm/wiki/Time-and-Space-Complexity)
- **Time Complexity:** Indicates how the sorting time grows concerning the size of the input data. It is often expressed using Big O notation.
- **Space Complexity:** Refers to the amount of additional memory a sorting algorithm needs relative to the size of the input data.

## Optimizations
Sorting algorithms can be optimized for specific scenarios. For example, some algorithms perform better on partially sorted data.

## Selection of Sorting Algorithm
The choice of sorting algorithm depends on factors like the size of the dataset, the nature of the data, and the available computing resources.

## Trade-offs
Different sorting algorithms have trade-offs between time complexity, space complexity, and adaptability to certain types of data.

## Sorting as a Foundation
Sorting is a foundational concept in computer science. Many other algorithms and operations build upon the sorted order of data.

## Characteristics of Sorting

### Internal Sorting VS External Sorting

| **Aspect**                | **Internal Sorting**                                          | **External Sorting**                                      |
|---------------------------|---------------------------------------------------------------|-----------------------------------------------------------|
| **Definition**            | Sorting of data in RAM.                                       | Sorting of data too large for RAM, using external storage.|
| **Data Size**             | Small datasets fitting entirely in RAM.                       | Large datasets exceeding RAM capacity.                    |
| **Memory Usage**          | Entire dataset is loaded into RAM.                            | Data is read and written in blocks, with partial loading. |
| **Performance**           | Generally faster due to quick RAM access.                     | Optimized for slower external storage access.             |
| **Use Cases**             | Small to moderately-sized datasets in RAM.                    | Large datasets requiring external storage.                |
| **Primary Storage**       | RAM                                                           | External storage devices (e.g., hard drives, SSDs)        |
| **Data Movement**         | Data movement within RAM.                                     | Reading/writing data to external storage (I/O operations) |
| **Examples**              | Quick Sort, Merge Sort, Heap Sort, Insertion Sort, Bubble Sort| External Merge Sort, Polyphase Merge Sort, ...            |

### Stable Sorting VS Unstable Sorting

| **Aspect**          | **Stable Sorting**                                                                          | **Unstable Sorting**                                                                               |
|---------------------|---------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| **Definition**      | Preserves the relative order of equal elements.                                             | Does not guarantee the relative order of equals.                                                   |
| **Applications**    | Beneficial in scenarios where the original order of equal elements holds significance.      | Suitable when the original order is not important.                                                 |
| **Stability in**    | Sorting algorithms like Merge Sort, Insertion Sort                                          | Sorting algorithms like Quick Sort, Heap Sort,                                                     |
| **Common Sorting**  | Bubble Sort, and Tim Sort are often stable.                                                 | Selection Sort are often unstable.                                                                 |
| **Use Cases**       | Useful when maintaining input order is critical, such as sorting a list of names or records.| When the original order of equal elements is not  a concern, and efficiency is a higher priority.  |
| **Example**         | If A comes before B and both have the same key,                                             | If A comes before B and both have the same key,                                                    |
|                     | they will remain in that order after sorting.                                               | their order after sorting might change.                                                            |

### Online Sorting VS. Offline Sorting

| **Aspect**          | **Online Sorting**                                                                              | **Offline Sorting**                                                                      |
|---------------------|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| **Definition**      | Adapts dynamically to continuously incoming data.                                               | Operates on the entire dataset from the beginning.                                       |
| **Data Arrival**    | Handles incoming data on-the-fly.                                                               | Requires all data to be available upfront.                                               |
| **Adjustment**      | Can dynamically adjust to changes in the dataset.                                               | Processing is based on the full dataset.                                                 |
| **Efficiency**      | May be less efficient than offline sorting due to constant adjustments and partial sorting.     | Generally more efficient as the entire dataset is considered during the sorting process. |
| **Use Cases**       | Suitable for scenarios where data is continuously arriving and needs to be sorted in real-time. | Ideal for scenarios with a complete dataset at the start, and efficiency is a priority.  |
| **Applications**    | Stream processing, real-time analytics, and continuously changing datasets.                     | Batch processing, traditional sorting scenarios.                                         |
| **Examples**        | External Sort-Merge, Online Quick Sort.                                                         | Merge Sort, Quick Sort, Bubble Sort, etc.                                                |

