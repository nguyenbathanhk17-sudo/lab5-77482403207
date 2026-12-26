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
| 1   |         PASS                   | FAIL (303 loi, 149/308 ket qua)          |
| 2   |         PASS                   | FAIL (416 loi, 109/308 ket qua)          |
| 3   |         FAIL                   | FAIL (453 loi)                           |
| 4   |         FAIL                   | FAIL (307 loi)                           |
| 5   |         PASS                   | FAIL (286 loi)                           |
Smoke test khong bao gio thu: backpressure (vi resp_ready luon bang 1) va gui yeu cau lien tuc khi mach dang ban (vi chi gui khi req_ready = 1 va giu nguyen a, b den khi xong).
## Ban 1

- Dong LOI dau tien: LOI A1 t=215000: dang bi giu ma resp_valid=0, p=0x0000008f (canh truoc p=0x0000008f)
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4): A1 va scoreboard (mat ket qua: gui 308, nhan 149)
- Tren dang song: o 205 ns resp_valid=1, resp_ready=0, p=0x0000008f; den 215 ns mach tu roi DONE nen resp_valid ha xuong 0 du chua bat tay. Vi ket qua thu 1 bi mat nen den 385 ns scoreboard nhan 0x00000000 nhung van mong doi 0x0000008f.
- Gia thuyet (dong RTL nao sai, vi sao): nhanh DONE trong FSM khong cho resp_ready ma chuyen thang ve IDLE, lam mat ket qua khi co backpressure (smoke test khong bat duoc vi resp_ready luon bang 1).
- Xac nhan: rtl_loi/mul16_l1.sv dong 44 ghi `DONE: state_next = IDLE;` (thieu `if (resp_ready)`).

## Ban 2

- Dong LOI dau tien: LOI A2 t=205000: req_ready va resp_valid cung bang 1
- Kiem tra nao bat duoc: A2, A3 va scoreboard (gui 308, nhan 109)
- Tren dang song: o 205 ns (state=DONE) ca req_ready va resp_valid deu bang 1; den 215 ns tiep tuc LOI A2 va bao LOI A3 (do tre 0 chu ky) vi driver gui yeu cau moi ngay trong luc mach dang o DONE, roi den 405 ns scoreboard lech thu tu (p=0xfffe0001, mong doi 0x00000000).
- Gia thuyet: logic gan req_ready sai dieu kien, van bang 1 khi state=DONE (smoke test khong bat duoc vi khong bao gio dat req_valid=1 trong luc DONE).
- Xac nhan: rtl_loi/mul16_l2.sv dong 65 ghi `assign req_ready = (state != CALC);` thay vi `(state == IDLE)`.

## Ban 3

- Dong LOI dau tien: LOI A3 t=195000: do tre 15 chu ky, dac ta la 16
- Kiem tra nao bat duoc: A3 va scoreboard
- Tren dang song: o 195 ns resp_valid len 1 som 1 chu ky (sau 15 chu ky CALC thay vi 16). Phep thu 4 (0xFFFF x 0xFFFF) tai 765 ns cho p=0x7ffe8001 thay vi 0xfffe0001 (thieu 0x7fff8000 = 0xFFFF << 15); phep thu 6 (3 x 0x8001) tai 1155 ns cho p=0x00000003 thay vi 0x00018003 (thieu 0x00018000 = 3 << 15).
- Gia thuyet: dieu kien roi CALC dung som 1 vong, bo qua buoc cnt=15 nen sai voi moi phep nhan co b[15]=1.
- Xac nhan: rtl_loi/mul16_l3.sv dong 23 ghi `localparam int LAST = W - 2;` thay vi `W - 1`.

## Ban 4

- Dong LOI dau tien: LOI t=405000: ket qua thu 2 p=0x0000008f, mong doi 0x00000000
- Kiem tra nao bat duoc: chi scoreboard (khong vi pham A1-A4; do phu giong ban sach)
- Tren dang song: phep thu 1 (13 x 11) dung 0x0000008f vi sau reset acc=0; khi nap yeu cau thu 2 (0 x 0) acc khong duoc xoa ve 0 nen ket qua tai 405 ns giu nguyen 0x0000008f. Cac phep sau cong don mod 2^32 (0x90, 0xfffe0091, 0xffff0091, 0x00008094).
- Gia thuyet: nhanh nap du lieu cua datapath (IDLE && req_valid) thieu lenh xoa thanh ghi acc ve 0.
- Xac nhan: rtl_loi/mul16_l4.sv thieu dong `acc <= '0;` tai dong 52 trong khoi `if (state == IDLE && req_valid)`.

## Ban 5

- Dong LOI dau tien: LOI A1 t=215000: dang bi giu ma resp_valid=1, p=0x00000000 (canh truoc p=0x0000008f)
- Kiem tra nao bat duoc: A1 va scoreboard
- Tren dang song: o 205 ns resp_valid=1, resp_ready=0, p=0x0000008f; den 215 ns resp_valid van bang 1 nhung p bi xoa ve 0x00000000 do req_valid dang bang 1 trong luc cho o DONE. Tai 1135 ns cung bao LOI A1 (0x00018003 -> 0x00000000) truoc khi scoreboard nhan ket qua sai tai 1155 ns.
- Gia thuyet: dieu kien nap datapath sai nen van ghi de acc/mcand/mplier/cnt khi dang o DONE ma co req_valid=1 (smoke test khong bat duoc vi chi bat req_valid khi req_ready=1).
- Xac nhan: rtl_loi/mul16_l5.sv dong 51 ghi `if (state != CALC && req_valid)` thay vi `if (state == IDLE && req_valid)`.

Do phu: backpressure 293, yeu cau phai cho 5392, b[15]=1 159, co so 0 3, 0xFFFF x 0xFFFF 1
