    4-bytes, fixed header text `BF01`
    4-bytes, Length of unencrypted data - 4-bytes (unsigned, little endian)
    8-bytes of IV/seed random data
    16-bytes of an md5sum of the unencrypted data
    enc_len * bytes of unencrypted data
    Padding bytes (potentially none)


