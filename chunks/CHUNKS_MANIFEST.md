# CHUNKS_MANIFEST · givegpt.rar · base64 分块（9 块）

**目标文件**：`givegpt.rar`，48995 字节，SHA-256 `b16b6b51a8bf862d150b0436d0a38444250744d260e803c9c4e60cac274c43fa`。
**拼法**：按 part01 → part09 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 65328 个字符的 base64 串；`base64.b64decode(...)` 后应为 48995 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `103f2ce13a09aceb7253ad7723172dfdcfe014652de8860801d869a4bdcae7fe` | 6000 | `d962e63e9463b3cfc7f597a16cc831e341a2d948fa72adc01afe721741b9507b` |
| `part02.txt` | 8000 | `2738b644dc975474f718c374020baf65a99f34b68497a351d75c0ad0addb82b5` | 6000 | `9610ce1ffbca26bca4baeaec51fe116cecc0456e868c043bfc197c0e06f3e150` |
| `part03.txt` | 8000 | `d2205b28bd52bdc194ea616dc039ddc956a199d0d56caeff51e0e9a7c68e0f15` | 6000 | `e5d0839e85e8334f91f13f7f08647af660c37587bc70c087f07b3151dc5c9fe0` |
| `part04.txt` | 8000 | `922d864cfd699f9d9693587220448614054e9186eb1d5a7f94bf68377bb8d1a9` | 6000 | `9dd6a19ffc45353653e3315cfcdcb66e1222afb86ef2a206b33f1efe3a1bf2e8` |
| `part05.txt` | 8000 | `a26737c40103609c9d4d343bf6dc100a1214f7d36e0af2d0b5335cabac9288ab` | 6000 | `8cc86dfea8a3888b888b46a3d9df45f6bc2adf29884f6a456d3ea804d8c69c06` |
| `part06.txt` | 8000 | `67b5c077772304b9bb7fceb4dceba0712c62cc74d8db2fa1d3e3e7d7835cd778` | 6000 | `451c83a27eb31213247520d2bbfa6facfc4c2e96618416e6d8046acf6c7f1bbf` |
| `part07.txt` | 8000 | `bcca5d99be5abf62aba26026a60a2cf0fb5e53d97dba37a1f64ca0b76f8c1ba8` | 6000 | `a27bb2e6fbae25b6ae839da56c099c5b06a302cc053ae858090fa01e6e9a932d` |
| `part08.txt` | 8000 | `946f0025126f8270eb7f2c32a34e2353bef946df2290bd3a81b4f28db1509598` | 6000 | `f9284536feb2d07a5b14d8dd0601749f8521f7f4d1f6fb91acfc87496558d8a8` |
| `part09.txt` | 1328 | `95187699c9b12af2284603742945261e87989ee5c363e322f1a6f2edfa1431bf` | 995 | `146e9581ba30b9a203b3dece1fbc7f3d69a222575041724c59af5ffbaed050c7` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "103f2ce13a09aceb7253ad7723172dfdcfe014652de8860801d869a4bdcae7fe", "decoded_bytes": 6000, "decoded_sha256": "d962e63e9463b3cfc7f597a16cc831e341a2d948fa72adc01afe721741b9507b"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "2738b644dc975474f718c374020baf65a99f34b68497a351d75c0ad0addb82b5", "decoded_bytes": 6000, "decoded_sha256": "9610ce1ffbca26bca4baeaec51fe116cecc0456e868c043bfc197c0e06f3e150"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "d2205b28bd52bdc194ea616dc039ddc956a199d0d56caeff51e0e9a7c68e0f15", "decoded_bytes": 6000, "decoded_sha256": "e5d0839e85e8334f91f13f7f08647af660c37587bc70c087f07b3151dc5c9fe0"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "922d864cfd699f9d9693587220448614054e9186eb1d5a7f94bf68377bb8d1a9", "decoded_bytes": 6000, "decoded_sha256": "9dd6a19ffc45353653e3315cfcdcb66e1222afb86ef2a206b33f1efe3a1bf2e8"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "a26737c40103609c9d4d343bf6dc100a1214f7d36e0af2d0b5335cabac9288ab", "decoded_bytes": 6000, "decoded_sha256": "8cc86dfea8a3888b888b46a3d9df45f6bc2adf29884f6a456d3ea804d8c69c06"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "67b5c077772304b9bb7fceb4dceba0712c62cc74d8db2fa1d3e3e7d7835cd778", "decoded_bytes": 6000, "decoded_sha256": "451c83a27eb31213247520d2bbfa6facfc4c2e96618416e6d8046acf6c7f1bbf"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "bcca5d99be5abf62aba26026a60a2cf0fb5e53d97dba37a1f64ca0b76f8c1ba8", "decoded_bytes": 6000, "decoded_sha256": "a27bb2e6fbae25b6ae839da56c099c5b06a302cc053ae858090fa01e6e9a932d"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "946f0025126f8270eb7f2c32a34e2353bef946df2290bd3a81b4f28db1509598", "decoded_bytes": 6000, "decoded_sha256": "f9284536feb2d07a5b14d8dd0601749f8521f7f4d1f6fb91acfc87496558d8a8"}, {"part": "part09.txt", "chars": 1328, "text_sha256": "95187699c9b12af2284603742945261e87989ee5c363e322f1a6f2edfa1431bf", "decoded_bytes": 995, "decoded_sha256": "146e9581ba30b9a203b3dece1fbc7f3d69a222575041724c59af5ffbaed050c7"}]
```

