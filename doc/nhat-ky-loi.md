# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)
Quan sat dang song: 
    Tai 35ns: bo nhan a=13, b=11
    Tai 36ns, a va b thay doi ve 0
    Tai canh len 45ns, mplier[0] =1 truoc canh nhung acc khong cong them 14
    Den 195ns, ket qua p=0 thay vi 143
Nguyen nhan do dung b[cnt] thay vi mplier[0], khien bo nhan phu thuoc vao du lieu dau vao da thay doi 
Cach sua thay b[cnt] bang mplier[0]
Vi Smoke Test giu nguyen du lieu dau vai a,b tron suot qua trinh tinh toan nen loi khong boc lo

- Smoke test (make sim):
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien:
- Tren dang song: phep nhan nao, thoi diem, tin hieu nao khac voi dac ta:
- Vi sao smoke test khong thay:
- Dong RTL sai va cach sua:

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   | PASS                           |                                          |
| 2   | PASS                           |                                          |
| 3   | FAIL (93/206 phep sai)         |                                          |
| 4   | FAIL (204/206 phep sai)        |                                          |
| 5   | PASS                           |                                          |
Smoke test chi phat hien 2/5 ban RTL loi
Smoke test khong thu truong hop resp_ready va khong gui yeu cau moi khi bo nhan dang ban. Do do cac ban 1 2 5 van PASS 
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

Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
