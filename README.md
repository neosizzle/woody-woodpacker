# /dev/log for woody-woodpacker

## What is a binary packer?
A binary packer is a program that takes in an input executable, then generates a compressed version of said binary. That compressed binary is then stored in the structure of a new executable file. This new executable when executed, it will run a decompression routine and load the decompressed program in memory and execute it during its runtime. Encryption is optional when the compression process is ran.

## Components and general procedures of packers
Fundamentally a packer has only a few basic steps

1. Compression stage: This stage takes a binary as input and produces a compressed / encrypted version of it. It then uses this binary to create a new binary, which will be the output binary.

2. Decompression stage: This stageis done by the output binary of the compression stage, which reverts any operations and recovers the original binary.

3. Loading stage: after recovering the original binary, it needs to be loaded into memory somehow. This step depends on the host machines runtime thus making this the most complicated step.

4. Execution stage: After loading, the execution context is then transfered to the new binary.

The __packer__ program is responsible for preparing the stub executable and giving it the data required to decompress and execute later on. This is the program that does the compression stage. 

The __stub__ program si the output of the packer program, responsible for the decompressing, loading and executing stage.

## Compression
There are a few well-known algorithms for compression being used for general purposes - including binary packing. 

The two well-known packing compression algorithms are LZMA and deflate. On the surface LZMA provides a better compression rate, but has a slow compression/decompression time. Deflate on the other hand offers a short compression time for the price of a low compression rate.

Both of these algorithms utilize a more fundamental algorithm or a variant of it -- LZ77. It is a type of dictionary coder (replace string matching keys from a dictionary with a shorter string obtained as the value for the key) with a twist.

Instead of a fixed dictionary, LZ77 uses a sliding window technique that generates the keys and values dynamically. The keys would be sub strings at the uncompressed past string while the values will be a length - distance number pair.

Essentially, when a repeating sequence is found, it will replace with the numbers with the following intuition "each of the next __length__ characters is equal to the characters exact **distance** characters behind it"

 the deflate algorithm also uses Huffman coding, it is a scheme to convert character strings into binary values by generating a tree (Huffman tree) based on the frequency of the character appearing. In the tree, characters with lower frequency ends up at a lower level, resulting it being coded with more binary digits and vice versa. The tree also guarantees each character has a unique binary encoding. 

 LZ77 and Huffman coding are the main concepts of the flight, it uses LZ77 to encode the uncompress string into length offset pairs and layers a Huffman encoding on top of it to get the most optimized binary code.

 LZMA on the other hand, uses Arithmetic encoding instead of Huffman encoding to be more efficient. Below compares the 2 encoding schemes:

 ```
 _: 00
 D: 01
 A: 10
 E: 110
 C: 1110
 B: 1111
 ```

 > Huffman encoding where A, _, D are the common characters and B, C are the rarest characters.

These binary strings are special as repeating them in a string does not cause conflicts. HA owever it is not efficient as values like 101 are not used. The encoding is generated after Huffman Tree generation

![AC.png](https://raw.githubusercontent.com/neosizzle/woody-woodpacker/refs/heads/main/pictures/Screenshot%202026-05-08%20at%2011.49.25%E2%80%AFPM.png)

Above shows the splitting of the sequence 210 with known probabilities, we get a range of numbers, upper bound 0.712, lower bound 0.68. We can compute the binary representation that falls within this range with the least amount of data needed to encode the message. (Its 101101)

since knowing that probabilities is involved, LZMA also has a context based model where the probabilities can also be sampled from previous bytes, whereas traditional models only sample from the current byte. 

LZMA also has a more robust LZ77 type rolling window with greater size; up to gigabytes and additional modifications, making it more robust and optimize for compression rate.

## Encryption
Among the plenty of inscription algorithms out there, like only a few are normally used in binary packing. The encryption method used needs to be computationally efficient in the decryption to not hinder runtime performance and should be secure to bypass antiviruses and pattern leakage. Algorithms like TEA and AES usually is sufficient for the requirements. for encryption algorithms with a key, obfustication of the key in the packed binary to prevent the key from being exposed by static analysis.

## Executable loading process
To understand how packers execute binaries in memory, we have to understand how our system reads and execute an ELF files.BBefore jumping into the programs main function, the system static ELF loade (kernel function) or dynamic linker / interpreter (ld-linux.so) ill do preeration procedures such as:
- Loading loadable segments
- static relocation
- prepare instruction buffer
- locate and load shared libraries
- dynamic relocation
- register thread local storage (TLS)
- hand over control to executable.

## Executable buffer preparation
The .text section of all ELF files contains binary assembly instructions; to be able to execute these instructions, the loader will have to copy the data into an executable, buffer and jump to this buffer after set up completion. To make a heap or any allocated buffer executable, when can call and mprotect and change the permissions offset region.

## Static segment loading
Programs may load/use fixed memory addresses during execution, e.g. a global static string variable. those variables are stored in the fall, on regions like .data. In the code, static position dependent executable may use a fixed address to access the variable, like 0x400010

However, when the program is run, normally, that address is arbitrary and may not be accessible post jump.

These related data information can be found in PT_load type program headers. The header contains the virtual address (address the progam uses), the file offset (part of the file that contains said segment) and the size.

This memory is not in the heap, but rather a dedicated region in the process of address space, back by files or anonymous pages. When the virtual address is access, the access is redirected to the map region.

## PIE relocations
When the executable is compiled with PIE, the base address will not be mapped and fixed, hence all addressing in the program will use relative addressing. 

To handle these, there are dynamic entry tables, which can be accessed by PT_DYNAMIC tag program headers. The dynamic entry specifies a d_Tag (type) and a d_val/d_ptr which will then refer to an ABI to change the addresses in the excecutable buffer only with sections values derived from the buffer address of the executable. 

## Dependency loading
To load symbols from other files, dynamic tags with the type 'Needed', 'Sections', 'RPath', 'Strtab' and 'Symtab' are looked into.

 The linkers scans libraries from the string table and a DT_NEEDED dynamic entry is encountered. The libraries are then open with a predefined search path ($ORIGIN env variable).

The linker then loads the segments of said binaries in memory before referencing the main programs needed symbols in DT_SYMTAB to match and copy against the shared libraries DT_SYNTAB for COPY type relocations.

## Indirect functins, PLT, GOT
The above results, relocations of variables and symbols. Resolution of library functions uses PLT and GOT mechanism instead.

Ifuncs (indirect functions) are fixed functions that contains runtime resolution logic that resolves to other unique functions. This process is similar to library functions, where the actual function location is only resolved via runtime.

when a library function or ifunc is called (printf@plt) a fixed address is jumped to (got + offset). At the first call, it contains the address of dynamic link routine, which is the hardcoded/pre-resolved, resolver function. (ld.so_dl_fixup()) which returns the actual address of printf. The printf address is then copied to the main process printf got + offset regon, caching it. Subsequent called does not need linker involvement.

## No std lib handling
Actual linkers do not link to libC / they are statically linked, and things liek argc argv are handled via assembly and calling convention

## TLS
Thread local storage is handled by first detecting DF_STATIC_TLS dynamic headers. The sections are then allocated per thread. The base address of the allocation is stored at %fs register. TLS relocations are like normal reloactions but they have %fs register in their formula, whcih is evaluated at runtime.

However, running executables without glibC will miss out on certain state transitions pre excecution as a safety and compatability feature (GLIBC_PRIVATE). Craeting a perfect laoder requires complete emulation with glibCs loader.

## Stub binary formation
Instead of trying to load the binary ourselves, we will just smartly copy the guest program's header so we dont need to handle too much edgecases. The only major differences of this new stub program is that
- Entry point is changed to our shellcode
- The sizes of segments and sections in the headers are changed to account for the added shellcode

All other irrelavant headers and sections will remain unchanged, this is where all the libc logic we would not want to tamper with.

The stub binary formation will follow the following steps:
1. Copy the ELF header of the old binary (guest) until the entry_point field and write the new entry point (which will be the end of the guests .text section, which originally was the start of the .text section)

![stp1.png](https://raw.githubusercontent.com/neosizzle/woody-woodpacker/refs/heads/main/pictures/Screenshot%202026-04-18%20at%209.47.08%E2%80%AFPM.png)

2. Copy the rest of the ELF header and copy the entire program header, but change the segment offsets of the segments after the code cave (the .text section of the best) to a value bigger value to fit the shellcode, key and padding for page alignment.

![step2.png](https://raw.githubusercontent.com/neosizzle/woody-woodpacker/refs/heads/main/pictures/Screenshot%202026-04-18%20at%209.47.19%E2%80%AFPM.png)

3. Encrypt the .text section (assuming ecrypted text section is the same length of the plaintext .text section) and copy it. Then copy the shellcode and the padding
![step3.png](https://raw.githubusercontent.com/neosizzle/woody-woodpacker/refs/heads/main/pictures/Screenshot%202026-04-18%20at%209.47.39%E2%80%AFPM.png)

4. Copy the rest of the program, be mindful of any offsets for the section headers since we added the shellcode.
![step4.png](https://raw.githubusercontent.com/neosizzle/woody-woodpacker/refs/heads/main/pictures/Screenshot%202026-04-18%20at%209.47.54%E2%80%AFPM.png)


## Shellcode formation
There will be a section of the shellcode where it will be empty space of 7 * 8 bytes. These bytes will be filled with data from the main program during stub creation. Each section of 8 bytes correspond to a variable which will be used to compute final offsets / values

The dynamic variables are 
- virtual address of first loadable section
- offset of first loadable section
- offset of .text section
- size of .text section
- new entry point address
- old entry point address
- size of the key

A common method to add arbitrary data into the stack with lesser instruction code, however relies on control flow operations is like so:
```
_init_woody_str:
        ; 0x401025
        ; 0x555555555175
        call _shell_main
        db `....WOODY....\n`;
```
This calls the section `shell_main` while pushing the address of `...WOODY...` into the stack.

Before doing anything else, the `rdx` register is pushed to the stack which contains an address used by glibc later on during the exit cleanup stage.

Normally, rdx will store the index for the current key byte for decryption, which will presist after the decryption is finished..
```
_decrypt_routine:
        mov r8b, byte[rsi + rdx] ; current key byte in r8
        xor byte[rax, rcx], r8b ; xor cipher byte and key 
        inc rcx
        inc rdx
        jmp _decrypt
```

However, in an exit routing by glibc further down the line, this value seems to be read and jumped to, causing a segfault:

![rdx_write.png](https://raw.githubusercontent.com/neosizzle/woody-woodpacker/refs/heads/main/pictures/Screenshot%202026-05-08%20at%2011.03.17%E2%80%AFPM.png)

> Notice how rax changes to an arbitrary value. This value here was in rdx.

![rdx_diff.png](https://raw.githubusercontent.com/neosizzle/woody-woodpacker/refs/heads/main/pictures/Screenshot%202026-05-08%20at%2011.04.29%E2%80%AFPM.png)

> Left, normal rdx value, an address. Right, the rdx value that ended up segfauting the routine

We can also see rdx being stored in another register when program executes, meaning the value of the register is read and will be used somewhere.

TODO: pic here of rdx read
![rdx_read.png](https://raw.githubusercontent.com/neosizzle/woody-woodpacker/refs/heads/main/pictures/Screenshot%202026-05-08%20at%2011.05.19%E2%80%AFPM.png)

This suggests that rdx is volatile in this context and should be preserved by our shellcode.

The `...WOODY...` string is printed out using the syscall instruction and adjusting the argument registers directly.

mprotect is then later called to the .text section which is calculated by using the address of `...WOODY...`, new entry point address and virtual address of first loadable section to allow the decryption to change the contents inside of the encrypted .text section.

The decryption sequence is ran, and the actual address of the old entry point is jumped to.