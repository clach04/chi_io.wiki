Everything is little-endian.

    4-bytes (32-bit), fixed header text `BF01`
    4-bytes (32-bit), Length of unencrypted data - 4-bytes (unsigned, little endian)
    8-bytes (64-bit) of IV/seed random data
    16-bytes (128-bit) MD5 hash (md5sum) (in raw bytes) of the unencrypted data
    enc_len * bytes of unencrypted data
    Padding bytes (potentially none)


