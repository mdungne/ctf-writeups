# Flipping Cookie
## Đề bài
> You can get a cookie for my website, but it won't help you read the flag... I think.
>
> File đính kèm: một source code

Link bài: **https://aes.cryptohack.org/flipping_cookie/**

- Source code:
```python
from Crypto.Cipher import AES
import os
from Crypto.Util.Padding import pad, unpad
from datetime import datetime, timedelta


KEY = ?
FLAG = ?


@chal.route('/flipping_cookie/check_admin/<cookie>/<iv>/')
def check_admin(cookie, iv):
    cookie = bytes.fromhex(cookie)
    iv = bytes.fromhex(iv)

    try:
        cipher = AES.new(KEY, AES.MODE_CBC, iv)
        decrypted = cipher.decrypt(cookie)
        unpadded = unpad(decrypted, 16)
    except ValueError as e:
        return {"error": str(e)}

    if b"admin=True" in unpadded.split(b";"):
        return {"flag": FLAG}
    else:
        return {"error": "Only admin can read the flag"}


@chal.route('/flipping_cookie/get_cookie/')
def get_cookie():
    expires_at = (datetime.today() + timedelta(days=1)).strftime("%s")
    cookie = f"admin=False;expiry={expires_at}".encode()

    iv = os.urandom(16)
    padded = pad(cookie, 16)
    cipher = AES.new(KEY, AES.MODE_CBC, iv)
    encrypted = cipher.encrypt(padded)
    ciphertext = iv.hex() + encrypted.hex()

    return {"cookie": ciphertext}
```
## Phân tích đề bài
- Đầu tiên thì chúng ta phải hiểu rõ cách thức mà bộ giải mã CBC hoạt động
![](CBC-Mode-Decryption)
- Ta có thể thấy tại stage đầu tiên, khi đi qua block cipher decryption đầu tiên thì bộ dùng **Initialization Vector** để XOR với plaintext đầu tiên rồi các stage sau mới XOR cho khối ciphertext trước đó
- Ở đây, ta có thể khai thác một **lỗ hỏng** của bài này ở chỗ source code đã cho chúng ta thấy cookie gốc và cookie mà đề bài sẽ chấp nhận và nhả ra flag nên việc **Bit Flipping** các bit False thành True để đánh lừa chương trình EZZZZZZZZZZZZZZZZZZZZZZZZZZZ

- **MẤU CHỐT**: Phải XOR các bit trong ciphertext ở khối IV (Tức là khối đầu tiên) từ admin=False thành admin=True, các thành phần giữ nguyên thì chỉ việc XOR với 0, **LƯU Ý** False có 5 ký tự mà True chỉ có 4 ký tự nên đề bài split dấu ";" nên phải XOR với True;

- **GIẢI THÍCH**: Chương trình chỉ quan tâm trong 3 khối plaintext có khối nào có keywords hay không thôi thì việc dễ nhất là khai thác vào khối 1, nơi mà plaintext chỉ phụ thuộc vào IV, các khối sau thì quá phức tạp
## Script giải
```python
cookie = bytes.fromhex("386ef67cf49a64c24eac0a5fbd7f61f0b20e09c48199135664a5d81371a4ee4670eb5f1a9ce2376f9d26ebc269a8695d")
iv = bytes.fromhex("386ef67cf49a64c24eac0a5fbd7f61f0")
encrypted = bytes.fromhex("b20e09c48199135664a5d81371a4ee4670eb5f1a9ce2376f9d26ebc269a8695d")
old = b"False"
target = b"True;"
iv_moi = bytearray(iv)
for i in range(len(old)):
    iv_moi[6+i] ^= old[i] ^ target[i]
print(iv_moi.hex(), encrypted.hex())
```
**LỤMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM**
![](FlippingCookieFlag)
## Flag
crypto{4u7h3n71c4710n_15_3553n714l}
