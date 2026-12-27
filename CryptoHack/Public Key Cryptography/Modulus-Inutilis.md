# Modulus Inutilis
## Đề bài
> My primes should be more than large enough now!

**File đính kèm**
- modulus_inutilis.py
- output.txt

**Chall.py:**
```python
#!/usr/bin/env python3

from Crypto.Util.number import getPrime, inverse, bytes_to_long, long_to_bytes

e = 3
d = -1

while d == -1:
    p = getPrime(1024)
    q = getPrime(1024)
    phi = (p - 1) * (q - 1)
    d = inverse(e, phi)

n = p * q

flag = b"XXXXXXXXXXXXXXXXXXXXXXX"
pt = bytes_to_long(flag)
ct = pow(pt, e, n)

print(f"n = {n}")
print(f"e = {e}")
print(f"ct = {ct}")

pt = pow(ct, d, n)
decrypted = long_to_bytes(pt)
assert decrypted == flag
```
**output.txt:**
```python
n = 17258212916191948536348548470938004244269544560039009244721959293554822498047075403658429865201816363311805874117705688359853941515579440852166618074161313773416434156467811969628473425365608002907061241714688204565170146117869742910273064909154666642642308154422770994836108669814632309362483307560217924183202838588431342622551598499747369771295105890359290073146330677383341121242366368309126850094371525078749496850520075015636716490087482193603562501577348571256210991732071282478547626856068209192987351212490642903450263288650415552403935705444809043563866466823492258216747445926536608548665086042098252335883
e = 3
ct = 243251053617903760309941844835411292373350655973075480264001352919865180151222189820473358411037759381328642957324889519192337152355302808400638052620580409813222660643570085177957
```
## Phân tích đề bài
- Nhìn vào file output.txt, ta nhận ra một điểm rất sus là dộ dài của ciphertext có kích thước nhỏ hơn rất nhiều so với n
- Nhắc lại cách mà RSA mã hóa message là $c = m^e \bmod n$
- Nếu m^e < n thì phép mod n không có tác dụng, nên c = m^e đúng trên số nguyên, chỉ cần lấy căn bậc e là ra m. Nếu m^e > n thì không lấy căn trực tiếp được nữa, nhưng RSA vẫn cần padding ngẫu nhiên mới an toàn.
- Bài này y chang như vậy nên chỉ việc lấy căn bậc e của ciphertext là ra message rồi chuyển sang chữ đọc được bằng cách dùng long_to_bytes là ra flag
## Script giải
```python
from Crypto.Util.number import long_to_bytes
import gmpy2
ct = 243251053617903760309941844835411292373350655973075480264001352919865180151222189820473358411037759381328642957324889519192337152355302808400638052620580409813222660643570085177957
e = 3
root, exact = gmpy2.iroot(ct,e)
print(long_to_bytes(root).decode())
```
## Flag
crypto{N33d_m04R_p4dd1ng}
