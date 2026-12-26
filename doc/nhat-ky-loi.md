 Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim): PASS: 206/206 phep nhan dung
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien: LOI t=205000: ket qua thu 1 p=0x00000000, mong doi 0x0000008f (FAIL: tb_mul16 co 306 loi)
- Tren dang song: phep nhan 13 x 11, tu 35 ns den 205 ns. Sau khi bat tay o 35 ns (mplier = 0x000b), o 36 ns driver gui tiep yeu cau ke (0, 0) nen cong b doi thanh 0x0000 khi mach dang o CALC. Tai 45 ns (cnt = 0), theo make trace acc phai len 0x0000000d nhung thuc te van giu 0x00000000.
- Vi sao smoke test khong thay: smoke test giu nguyen a, b cho den khi nhan xong ket qua nen b[cnt] vo tinh luon bang mplier[0].
- Dong RTL sai va cach sua: rtl/mul16.sv dong 57 sai `if (b[cnt])` -> sua thanh `if (mplier[0])`. Sau khi sua: PASS: tb_mul16 308/308 phep nhan dung.

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   |         PASS                   |                                          |
| 2   |         PASS                   |                                          |
| 3   |         FAIL                   |                                          |
| 4   |         FAIL                   |                                          |
| 5   |         PASS                   |                                          |
Smoke test khong bao gio thu: backpressure (vi resp_ready luon bang 1) va gui yeu cau lien tuc khi mach dang ban (vi chi gui khi req_ready = 1 va giu nguyen a, b den khi xong).
## Ban 1

- Dong LOI dau tien:
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4):
- Tren dang song: thoi diem, tin hieu sai, gia tri:
- Gia thuyet (dong RTL nao sai, vi sao):
- Xac nhan:

## Ban 2

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 3

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 4

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 5

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

Do phu: backpressure 293, yeu cau phai cho 5392, b[15]=1 159, co so 0 3, 0xFFFF x 0xFFFF 1
