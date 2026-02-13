# C Programming

Chào mừng đến với kho lưu trữ bài tập thực hành C.
Repository này lưu trữ quá trình tự học và giải quyết các bài toán trong cuốn sách kinh điển **"C Programming: A Modern Approach" (2nd Edition)** của K.N. King.

**Mục tiêu chính:**
- Nắm vững tư duy quản lý bộ nhớ thủ công (Pointers, Heap, Stack).
- Rèn luyện kỹ năng thao tác Bitwise và cấu trúc dữ liệu cấp thấp.
- Xây dựng nền tảng vững chắc cho **Kiến trúc máy tính (CS61C)** và **Hệ điều hành (MIT xv6)**.

---

## Môi trường phát triển (Environment)

Sử dụng môi trường Linux tối giản để tối ưu hiệu suất và sát với thực tế lập trình hệ thống.

- **OS:** Linux (Lubuntu)
- **Compiler:** GCC (GNU Compiler Collection)
- **Editor:** Sublime Text 4
- **Build Tool:** Makefile / Terminal
- **Version Control:** Git

---

## Cấu trúc Dự án (Project Structure)

Dự án được tổ chức theo mô hình Monorepo, phân chia theo từng chương của sách:

```text
C_Modern_Approach_Workspace/
├── Chapter_08_Arrays/
│   ├── Exercises/          
│   │   ├── ex01.c
|   |   ├── bin/
│   │   └── Makefile
│   └── Projects/               
│       └── 09_random_walk/      
│           ├── src/             # Chứa code (.c)
│           │   └── main.c
│           ├── include/         # Chứa header (.h) - Nếu có
│           │   └── walk.h
│           ├── build/           # Chứa file .o
│           ├── bin/             # Chứa file chạy
│           └── Makefile
├── Chapter_11_Pointers/
│   └── ...
├── Chapter_17_Advanced_Pointers/
│   └── ...
└── README.md
```

---

## Cách biên dịch và chạy (Build & Run)

### 1. Đối với bài tập ngắn (Exercises)

Các bài tập ngắn thường nằm chung trong thư mục `Exercises`. Sử dụng Terminal để biên dịch nhanh:

Bash

```
# Di chuyển vào thư mục
cd Chapter_08_Arrays/Exercises

# Biên dịch file cụ thể (Ví dụ bài 01)
gcc ex01.c -o bin/ex01

# Chạy chương trình
./bin/ex01
```

### 2. Đối với bài tập lớn (Projects)

Mỗi bài tập lớn nằm trong một thư mục riêng biệt.

Bash

```
# Di chuyển vào thư mục dự án
cd Chapter_08_Arrays/Projects/09_random_walk

# Biên dịch
gcc -c src/main.c -o build/main.o

gcc build/main.o -o bin/app

# Chạy
./bin/app
```

---

## Lộ trình & Tiến độ (Roadmap)

Các chương quan trọng (Tier S) cần hoàn thành trước khi học OS/Architecture:

- [ ] **Chapter 08:** Arrays (Variable-Length Arrays)
    
- [ ] **Chapter 11:** Pointers (Address Arithmetic)
    
- [ ] **Chapter 12:** Pointers & Arrays
    
- [ ] **Chapter 13:** Strings
    
- [ ] **Chapter 16:** Structs, Unions, Enums
    
- [ ] **Chapter 17:** Advanced Pointers (Linked Lists, Memory Management)
    
- [ ] **Chapter 20:** Low-Level Programming (Bitwise Operations)
    
- [ ] **Chapter 22:** Input/Output
    

---

_Created by **Zanh** - 2026_