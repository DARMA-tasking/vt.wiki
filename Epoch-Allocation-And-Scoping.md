The current epoch allocation/bit layout follows this pattern:

```
========================= Layout of the Epoch =========================

   w-1 .............. w-h-1 ...............w-h-c-1 ....................0
   | <EpochHeader> ... | <EpochCategory> ... | <Sequential Epoch ID>   |

      *where*    h = epoch_header_num_bits,
                 c = epoch_category_num_bits,
                 w = sizeof(EpochType) * 8
                 n = sizeof(NodeType)        ^             ^           ^
                                             | .... n .... | ..........|
                                               <NodeType>  <SeqEpochID>

  +++++++++++++++++++++++++++++++++++++++++++  Rooted Extended Layout ++

   <EpochHeader>   = <IsRooted> <HasCategory> <IsUser>
   ....3 bits...   = ..bit 1..   ...bit 2...  ..bit 3..

========================================================================
```