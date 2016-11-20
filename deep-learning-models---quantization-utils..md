Just adding some functions to explore "What If Quantized Analysis" to fchollet's deep-learning-models.

Running vgg16.py as an example shows:

  1) Memory used for weight storage can be reduced ~ 20 times by quantization without severely affecting performance, this implies that:

    1.1) 64, 32 bit calculations are over-sized if used for inferencing.

    1.2) unfeasible/unpractical implementations due to memory space could be turned to feasible/practical if weights were quantized.

    1.3) After heavy quantization many weights become 0 and this opens the possibility for e.g. RLE/Huffman coding when stored in memory, 
           decreasing even more the memory used for weights (at the expense, obviously, of having to decode them).

  2) Quantization affects more dense layers than convolutional ones. With 7 bits for conv layers and 3 for dense I get ~ 70% similarity with the original network (example runs over only 5 images).

  3) An additional layer might be trained on top of this new quantized network to flag differences between ideal 
and quantized implementations.

