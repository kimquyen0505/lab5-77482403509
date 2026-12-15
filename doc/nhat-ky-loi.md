# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim): PASS: 206/206 phep nhan dung (khong phat hien loi).
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien:
  `LOI t=205000: ket qua thu 1 p=0x00000000, mong doi 0x0000008f`
- Tren dang song: phep nhan 13 x 11 (000d x 000b) nhan yeu cau o canh 35 ns.
  Sau canh 35 ns, den 36 ns driver doi a, b sang du lieu rac (lan chay nay la 0) va ha req_valid.
  Tai canh len 45 ns, mplier[0] = 1 nhung b[0] = 0 nen acc khong cong mcand = 13, van bang 0.
  Den 195 ns, ket qua p = 0 thay vi 143 (0x0000008f). Tin hieu sai: nhanh tinh dung b[cnt] (cong vao da doi)
  thay vi mplier[0] (bit da chot cua so nhan).
- Vi sao smoke test khong thay: smoke test giu nguyen a, b trong suot qua trinh tinh (chi doi sau khi da nhan ket qua),
  nen b[cnt] luon trung voi mplier[0] va van PASS 206/206.
- Dong RTL sai va cach sua: `rtl/mul16.sv` dong 57 `if (b[cnt]) acc <= acc + mcand;`
  sua thanh `if (mplier[0]) acc <= acc + mcand;`.

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   | PASS                           | FAIL (291 loi)                           |
| 2   | PASS                           | FAIL (348 loi)                           |
| 3   | FAIL (93/206 phep sai)         | FAIL (459 loi)                           |
| 4   | FAIL (204/206 phep sai)        | FAIL (307 loi)                           |
| 5   | PASS                           | FAIL (148 loi)                           |

Smoke test chi phat hien 2/5 ban RTL loi.

Smoke test khong thu truong hop resp_ready = 0 (backpressure) va khong gui yeu cau moi khi bo nhan dang ban
(req_valid luon = 0 trong luc tinh, chi bat lai sau khi da nhan ket qua). Do do cac ban 1, 2, 5 van PASS.

## Ban 1

- Dong LOI dau tien:
  `LOI A1 t=1475000: dang bi giu ma resp_valid=0, p=0x00000000 (canh truoc p=0x00000000)`
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4): A1 (sau do scoreboard cung bao ket qua lech:
  `LOI t=1825000: ket qua thu 8 p=0x4159f416, mong doi 0x00000000`).
- Tren dang song: tai canh 1465 ns, state = DONE, resp_valid = 1, resp_ready = 0, p = 0x00000000
  (ket qua thu 8, 0 x FFFF) dang bi giu; nhung DUT van chuyen DONE -> IDLE, nen sau canh 1465 ns
  state = IDLE, resp_valid = 0, req_ready = 1. Tai canh 1475 ns A1 thay giu_truoc = 1 ma resp_valid = 0
  (p van 0), bao LOI A1; cung canh nay DUT nhan yeu cau 9 (a = 0x86e4, b = 0x5eee; state = CALC, cnt = 0,
  mplier = 0x5eee, mcand = 0x000086e4) lam mat ket qua 8. Den 1825 ns scoreboard bao ket qua thu 8
  p = 0x4159f416, mong doi 0x00000000 (ket qua bi lech tu day).
- Gia thuyet (dong RTL nao sai, vi sao): `rtl_loi/mul16_l1.sv` dong 44 `DONE: state_next = IDLE;` luon roi DONE
  ma khong cho resp_ready; vi pham A1 / dac ta muc 4 (phai giu resp_valid = 1 va p khong doi den khi resp_ready = 1).
  Khi resp_ready = 0, DUT bo ket qua dang cho va nhan yeu cau moi, gay mat/dich ket qua.
- Xac nhan: mo `rtl_loi/mul16_l1.sv` thay dong 44 `DONE: state_next = IDLE;`;
  `diff` voi `rtl/mul16.sv` xac nhan ban dung la `DONE: if (resp_ready) state_next = IDLE;`
  (chi khac dong 44, ngoai comment va khoang trang).

## Ban 2

- Dong LOI dau tien:
  `LOI A2 t=205000: req_ready va resp_valid cung bang 1`
- Kiem tra nao bat duoc: A2 (scoreboard cung bao
  `LOI t=385000: ket qua thu 2 p=0x00000001, mong doi 0x00000000`; A2 lap lai o cac ket qua sau).
- Tren dang song: sau canh 195 ns, ket qua 1 (13 x 11) duoc dua ra: state = DONE, resp_valid = 1,
  p = 0x0000008f; nhung req_ready cung = 1 ngay trong DONE (dang le chi = 1 o IDLE). Tai canh 205 ns
  A2 thay req_ready = 1 va resp_valid = 1 cung luc -> LOI A2. Do req_ready = 1 o DONE, driver/scoreboard
  tuong yeu cau 2 (0 x 0, dang cho voi req_valid = 1) da duoc nhan; nhung datapath chi nap yeu cau khi
  state == IDLE, nen 0 x 0 khong duoc nap. Canh 215 ns DUT nap nham yeu cau 3 (1 x 1: a = 0001, b = 0001,
  mplier = 0001, mcand = 0x00000001) -> ket qua 2 thanh 1. Den 385 ns scoreboard bao
  ket qua thu 2 p = 0x00000001, mong doi 0x00000000.
- Gia thuyet: `rtl_loi/mul16_l2.sv` dong 65 `assign req_ready = (state != CALC);` bi nham thanh 1 ca o DONE
  (phai la `assign req_ready = (state == IDLE);`), vi pham A2 / dac ta muc 5 (req_ready chi o IDLE,
  resp_valid chi o DONE). Vi datapath chi nap yeu cau o IDLE, yeu cau moi bi tuong la da nhan o DONE
  nhung thuc te bi bo qua -> ket qua lech.
- Xac nhan: mo `rtl_loi/mul16_l2.sv` thay dong 65 `assign req_ready = (state != CALC);`;
  `diff` voi `rtl/mul16.sv` xac nhan ban dung la `assign req_ready = (state == IDLE);`.

## Ban 3

- Dong LOI dau tien:
  `LOI A3 t=195000: do tre 15 chu ky, dac ta la 16`
- Kiem tra nao bat duoc: A3 (sau do scoreboard cung bao
  `LOI t=735000: ket qua thu 4 p=0x7ffe8001, mong doi 0xfffe0001`; A3 lap lai voi moi ket qua).
- Tren dang song: yeu cau 1 nhan o canh 35 ns; sau canh 185 ns state da chuyen DONE (resp_valid = 1,
  cnt = 15, mplier = 0, mcand = 0x00068000, acc = 0x0000008f), tuc chi sau 15 chu ky. Tai canh 195 ns
  A3 thay resp_valid = 1 voi cho = 15 khac W = 16 -> LOI A3. Voi ket qua 4 (FFFF x FFFF), sau canh 705 ns
  state = DONE nhung mplier = 0x0001, mcand = 0x7fff8000, acc = 0x7ffe8001: bit cuoi mplier[0] = 1 chua
  duoc cong (thieu hang 0x7fff8000) da dung tinh. Tai canh 735 ns scoreboard bao p = 0x7ffe8001,
  mong doi 0xfffe0001.
- Gia thuyet: `rtl_loi/mul16_l3.sv` dong 23 `localparam int LAST = W - 2;` (phai la `W - 1`).
  FSM roi CALC khi cnt == 14 thay vi cnt == 15: chi chay 15 vong (mat 1 chu ky -> A3 bao do tre 15
  thay vi 16) va bo vong cuoi (bit 15 cua mplier chua duoc cong) -> ket qua thieu hang tuong ung bit 15.
- Xac nhan: mo `rtl_loi/mul16_l3.sv` thay dong 23 `localparam int LAST = W - 2;`;
  `diff` voi `rtl/mul16.sv` xac nhan ban dung la `localparam int LAST = W - 1;`.

## Ban 4

- Dong LOI dau tien:
  `LOI t=385000: ket qua thu 2 p=0x0000008f, mong doi 0x00000000`
- Kiem tra nao bat duoc: scoreboard (khong co LOI A1-A4; giao thuc van dung).
- Tren dang song: tai canh 215 ns yeu cau 2 (a = 0000, b = 0000) duoc nhan: state chuyen IDLE -> CALC,
  cnt = 0, mplier = 0000, mcand = 00000000, nhung acc van la 0x0000008f (143 cua phep 13 x 11) thay vi
  duoc xoa ve 0. Vi acc khong duoc xoa dau phep, ket qua tiep tuc cong don (ket qua 3 la 0x00000090
  = 0x8f + 1). Den canh 385 ns, state = DONE, p = 0x0000008f trong khi scoreboard mong doi 0x00000000
  -> LOI scoreboard.
- Gia thuyet: `rtl_loi/mul16_l4.sv` nhanh nap (dong 51-55) thieu `acc <= '0;` (o `rtl/mul16.sv` la dong 52).
  Khi bat dau yeu cau moi, acc khong duoc xoa ve 0 nen cong don ket qua cu vao ket qua moi.
- Xac nhan: mo `rtl_loi/mul16_l4.sv` thay sau dong 51 `if (state == IDLE && req_valid) begin` khong co
  `acc <= '0;`; `diff` voi `rtl/mul16.sv` xac nhan chi thieu dong 52 nay (ngoai comment va dinh dang).

## Ban 5

- Dong LOI dau tien:
  `LOI A1 t=3845000: dang bi giu ma resp_valid=1, p=0x00000000 (canh truoc p=0x599f047b)`
- Kiem tra nao bat duoc: A1 (scoreboard cung bao cung thoi diem:
  `LOI t=3845000: ket qua thu 21 p=0x00000000, mong doi 0x599f047b`).
- Tren dang song: ket qua 21 sau canh 3825 ns o state = DONE co resp_valid = 1, p = 0x599f047b.
  Tai canh 3835 ns, resp_ready = 0 (dang bi giu) va req_valid = 1; dang le p phai giu nguyen, nhung ngay sau
  canh 3835 ns acc/p bi xoa ve 0x00000000, mplier = 0x529a, mcand = 0x00001edf, cnt = 0 trong khi state van DONE
  va resp_valid van 1. Tai canh 3845 ns A1 thay p = 0 khac canh truoc 0x599f047b -> LOI A1; scoreboard cung bao
  ket qua thu 21 p = 0x00000000, mong doi 0x599f047b.
- Gia thuyet: `rtl_loi/mul16_l5.sv` dong 51 `if (state != CALC && req_valid) begin` (phai la
  `if (state == IDLE && req_valid) begin`). Nhanh nap datapath chay ca khi state = DONE; khi DONE dang giu
  ket qua (resp_ready = 0, resp_valid = 1) ma req_valid = 1, no nap de lam acc = 0, xoa mat ket qua dang cho
  (vi pham A1 / dac ta muc 4: giu p va resp_valid den khi resp_ready = 1).
- Xac nhan: mo `rtl_loi/mul16_l5.sv` thay dong 51 `if (state != CALC && req_valid) begin`;
  `diff` voi `rtl/mul16.sv` xac nhan ban dung la `if (state == IDLE && req_valid) begin`.

Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
