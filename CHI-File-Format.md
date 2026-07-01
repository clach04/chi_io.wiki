See https://github.com/clach04/chi_io/#file-format-specification

Everything is little-endian.

    4-bytes (32-bit), fixed header text `BF01`
    4-bytes (32-bit), Length of unencrypted data - 4-bytes (unsigned, little endian)
    8-bytes (64-bit) of IV/seed random data
    16-bytes (128-bit) MD5 hash (md5sum) (in raw bytes) of the unencrypted data
    enc_len * bytes of unencrypted data
    Padding bytes (potentially none)

Also see

  * https://github.com/clach04/chi_io/issues/13

## Extracts [sic] From Tombo original source code:

With Google translations from Japanese into English on the right-hand side.

### Tombo GUI CryptManager.cpp

https://github.com/clach04/tombo/blob/8d0e95cd1cb51a2a6cbed1fa09fedac4c3c3f2c6/Src/CryptManager.cpp#L124

	//////////////////////////////////////////////////
	// Encrypt data and add header
	//////////////////////////////////////////////////
	// CryptManagerによる暗号化ファイルのフォーマット - Formatting encrypted files with CryptManager
	// The format of the container is:
	// 0-3  : BF01(4 bytes)
	// 4-7  : data length (include randum area + md5sum)(4 bytes)
	// 8-15 :* random data(8 bytes)
	//16-31 :* md5sum of plain text(16 bytes)
	//32-   :* data

	// '*' is encrypted.
	// 

### Tombo Command Line CryptManager.cpp

https://github.com/clach04/tombo/blob/8d0e95cd1cb51a2a6cbed1fa09fedac4c3c3f2c6/contrib/TomboCrypt/CryptManager.cpp#L9

	// CryptManagerによる暗号化ファイルのフォーマット - Formatting encrypted files using CryptManager
	// '*'は暗号化されたデータ - '*' is encrypted data
	// 
	// 0-3  : BF01(4 bytes)
	// 4-7  : データ長(含む rand + md5sum)(4 bytes) - Data length (including rand + md5sum) (4 bytes)
	// 8-15 :* random data(8 bytes)
	//16-31 :* 平文のmd5sum(16 bytes) - plaintext md5sum(16 bytes)
	//32-   :* data
