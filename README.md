1. Memory Arrays
* **Tag RAM:** Stores the tag bits associated with the memory block currently occupying that specific cache index. 
* **Data RAM:** Holds the actual cached data blocks (lines) mapped to each index.
* **Valid Bit Array:** A dedicated bit-array registering whether a given cache line contains valid, up-to-date data (`1`) or uninitialized/stale data (`0`).

2. Control & Evaluation Logic
* **Address Splitter:** Deconstructs the incoming address bus into three distinct fields: Tag(for block identification), Index (for row selection), and Offset (for byte selection).
* **Comparator:** A hardware comparator that matches the tag of the requested address against the tag stored in the selected index row of the Tag RAM.
* **Hit/Miss Logic:** An `AND` gate that evaluates the output of the Comparator alongside the state of the Valid Bit. A cache Hit is asserted if and only if both conditions are met.
* **Output Multiplexer (MUX):** Uses the lower-order offset bits as selector lines to isolate and drive the exact target byte from the broader data word to the OUTPUT pin.
