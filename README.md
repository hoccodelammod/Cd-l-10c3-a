# Cd-l-10c3-a
https://canva.link/7to10islbo9wcid
thêm 
print("=== GỬI TẶNG TRÁI TIM BẰNG CODE ===")
ten = input("Nhập tên người bạn muốn gửi tặng (hoặc tên lớp mình): ")

print("\nĐang vẽ trái tim gửi tới " + ten + "...\n")


for i in range(2):
    print(" " * (2 - i) + "*" * (4 + 2 * i) + " " * (4 - 2 * i) + "*" * (4 + 2 * i))


for i in range(8, 0, -1):
    khoang_trang = " " * (8 - i)
    ngoi_sao = "*" * (2 * i)
    print(khoang_trang + ngoi_sao)

print("\n---> Gửi trọn trái tim này cho " + ten + " nhé! <---")
