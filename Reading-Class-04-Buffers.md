A buffer is a region of memory used as temporary storage for data while it is being moved from one place to another. It is  primarily used as temporary storage between externals devices of varying operating speeds or with different sets of priorities. Each device can function without being "held up" by the other with buffers so they are used asynchronously, although there are synchronous methods too. Buffering can mean screening data from its final destination by editing before being stored in a regular file or database.
EX:
var buffer = Buffer.from('abc');
console.log(buffer)

Will convert into stream binary data from its string form