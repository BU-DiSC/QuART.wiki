### main insert function

// key is an array of bytes

root <- tree.root\
leafValue <- tree.fp_leaf\
IF (root != NULL AND root is not a leaf node):\
&nbsp; &nbsp; FOR i = 0 to 2:\
&nbsp; &nbsp; &nbsp; &nbsp; leafByte <- i'th byte of leafValue\
&nbsp; &nbsp; &nbsp; &nbsp; IF (byte == key[i]):\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; continue\
&nbsp; &nbsp; &nbsp; &nbsp; ELSE IF (byte == key[i]):\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; insert from root, only update fp_path, fp_ref, and fp_depth information if they change 
&nbsp; &nbsp; &nbsp; &nbsp; ELSE:\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; reset fp_path, insert from root, append to fp_path when recursing, change fp_leaf, fp_ref and fp_depth at the end\
ELSE:\
&nbsp; &nbsp; do the first and second inserts of the workload

do fast path, only update fp_path, fp_ref, and fp_depth information if they change 

Bottlenecks:
* Minimal amount of fp inserts because key is rarely greater than fp_leaf
* During normal insertion, if the key is less than fp_leaf, storing temp fp path information is unnecessary



