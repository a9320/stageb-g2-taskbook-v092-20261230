# CHUNKS_MANIFEST · givegpt.rar · base64 分块（4 块）

**目标文件**：`givegpt.rar`，18205 字节，SHA-256 `454beadb4e63120cde600b702119e58d903a73c67472d5fc1d7b55af0e916f12`。
**拼法**：按 part01 → part04 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 24276 个字符的 base64 串；`base64.b64decode(...)` 后应为 18205 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `261100a453ed40e9944eaef941ebb8c261aaaebd680d2388fda5d2c061143b32` | 6000 | `c1feede3fdaeb2b6adc9b2b61797182b863423475379ad401a67ff48b3b0ae4c` |
| `part02.txt` | 8000 | `9824ab06c226ed782f3412ce6ae00f2266a91fa824ae5f5722fcceaf2931cd02` | 6000 | `734aa474e952d878ea1b51b97b3e3c721208805d6a9e916d8de21880654509a4` |
| `part03.txt` | 8000 | `d15018fd15d2195320011ecab94e3b14a6f013aea6f72564d5ece69e16f04259` | 6000 | `1874e31d8c7cbf398f220d135100e45f91c7ba70581059f9c9a1f2d5ec8cc1d9` |
| `part04.txt` | 276 | `ed8dc84a6efc8b4e2b8b7899ceef1f88f5f08b1942133b2bd4c16370460fc230` | 205 | `a72174d69afa462dcf58264e1dabd3cbd8c1ed8f93f7e2217cb419a359dbbb2d` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "261100a453ed40e9944eaef941ebb8c261aaaebd680d2388fda5d2c061143b32", "decoded_bytes": 6000, "decoded_sha256": "c1feede3fdaeb2b6adc9b2b61797182b863423475379ad401a67ff48b3b0ae4c"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "9824ab06c226ed782f3412ce6ae00f2266a91fa824ae5f5722fcceaf2931cd02", "decoded_bytes": 6000, "decoded_sha256": "734aa474e952d878ea1b51b97b3e3c721208805d6a9e916d8de21880654509a4"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "d15018fd15d2195320011ecab94e3b14a6f013aea6f72564d5ece69e16f04259", "decoded_bytes": 6000, "decoded_sha256": "1874e31d8c7cbf398f220d135100e45f91c7ba70581059f9c9a1f2d5ec8cc1d9"}, {"part": "part04.txt", "chars": 276, "text_sha256": "ed8dc84a6efc8b4e2b8b7899ceef1f88f5f08b1942133b2bd4c16370460fc230", "decoded_bytes": 205, "decoded_sha256": "a72174d69afa462dcf58264e1dabd3cbd8c1ed8f93f7e2217cb419a359dbbb2d"}]
```

