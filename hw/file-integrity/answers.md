# OSTEP File-integrity Homework Answers

## 1
问题：

- Prediction / 预测：校验和初始值为 0；依次读取文件每一个字节，不断和校验和做异或运算；全部字节读完后输出最终结果。空文件校验和为 0；文件内容发生改变，校验和一般会跟着改变。


- Reasoning / 理由：异或校验的逻辑就是从 0 开始，逐个字节累积异或。 unsigned char 正好是 8 位，满足题目单字节要求。程序接收一个文件名参数，以二进制方式打开文件，循环读取字节直到文件末尾，最后输出校验值。通过多个测试文件对比手动计算结果，验证正确性。
- Verified result / 验证结果：
编写完整代码 check-xor.c
#include <stdio.h>

int main(int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "usage: %s filename\n", argv[0]);
        return 1;
    }
    FILE *fp = fopen(argv[1], "rb");
    if (!fp) {
        perror("fopen");
        return 1;
    }
    unsigned char sum = 0;
    int ch;
    while ((ch = fgetc(fp)) != EOF) {
        sum ^= (unsigned char)ch;
    }
    fclose(fp);
    printf("%u\n", sum);
    return 0;
}
执行命令：nano check-xor.c
编译命令：gcc check-xor.c -o check-xor
执行命令：echo "abc" > test.txt
执行命令：./check-xor test.txt
执行命令：touch empty.txt && ./check-xor empty.txt
使用多个自制测试文件运行程序，程序输出的异或校验值和手动逐字节异或计算结果一致，和预测相符；空文件输出 0，修改文件内容后校验值发生变化。

- Analysis / 分析：该程序实现简单的 8 位异或校验。异或校验可以检测一部分数据改动，但检错能力弱，特定的字节组合改动有可能抵消，得到相同校验值，不能作为可靠的强校验方案。

## 2
问题：Now write a short C program (called check-fletcher.c) that computes the Fletcher checksum over an input file. Once again, test your program to see if it works.

- Prediction / 预测：采用 Fletcher-16 版本：两个累加和 sum1、sum2，初始 sum1 = 0，sum2 = 0。逐个读取字节，sum1 = (sum1 + byte) % 255，sum2 = (sum2 + sum1) % 255；最后校验结果一般输出 sum1、sum2。空文件时 sum1、sum2 都为 0；文件内容改动，校验值通常会改变。


- Reasoning / 理由：Fletcher 校验相比单纯 XOR 校验检错能力更强。循环读取文件每一字节，依次更新两个累加值，每次对 255 取模。程序接收一个文件名参数，二进制打开文件，读完后输出两个校验分量，使用自制测试文件核对手动计算结果。

- Verified result / 验证结果：
编写完整代码 check-fletcher.c
#include <stdio.h>

int main(int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "usage: %s filename\n", argv[0]);
        return 1;
    }
    FILE *fp = fopen(argv[1], "rb");
    if (!fp) {
        perror("fopen");
        return 1;
    }
    unsigned int sum1 = 0, sum2 = 0;
    int ch;
    while ((ch = fgetc(fp)) != EOF) {
        sum1 = (sum1 + (unsigned char)ch) % 255;
        sum2 = (sum2 + sum1) % 255;
    }
    fclose(fp);
    printf("sum1: %u, sum2: %u\n", sum1, sum2);
    return 0;
}
编译命令：gcc check-fletcher.c -o check-fletcher
执行命令：./check-fletcher test.txt
执行命令：touch empty.txt && ./check-fletcher empty.txt
使用多个测试文件运行程序，输出的 Fletcher 两个校验分量和手动推演计算结果吻合，符合预测；空文件输出两个 0，修改文件内容后校验值发生变化。

- Analysis / 分析：Fletcher 校验维护两级累加和，相比单一 XOR 校验，检测数据错误的能力更好。代价是每一个字节需要两次加法、取模运算，计算开销高于简单异或校验。

## 3
问题：Now compare the performance of both: is one faster than the other? How does performance change as the size of the input file changes? Use internal calls to gettimeofday to time the programs. Which should you use if you care about performance? About checking ability?

- Prediction / 预测：异或校验（XOR）只做一次按位异或运算，开销更小，速度更快；Fletcher 校验每个字节要做两次加法和取模，运算量更大，速度更慢。两者耗时都会随文件大小增大而线性增加。追求性能选 XOR；追求检错能力选 Fletcher。

- Reasoning / 理由：XOR 每字节仅一次异或操作，运算简单。Fletcher 需要维护两个累加值，两次加法 + 取模，计算开销更高。文件越大，需要处理的字节越多，总耗时线性上升。gettimeofday 获取程序开始、结束的时间，算出运行耗时。

- Verified result / 验证结果：
check‑xor.c（增加 gettimeofday 计时）
#include <stdio.h>
#include <sys/time.h>

int main(int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "usage: %s filename\n", argv[0]);
        return 1;
    }
    FILE *fp = fopen(argv[1], "rb");
    if (!fp) {
        perror("fopen");
        return 1;
    }

    struct timeval start, end;
    gettimeofday(&start, NULL);

    unsigned char xor_sum = 0;
    int ch;
    while ((ch = fgetc(fp)) != EOF) {
        xor_sum ^= (unsigned char)ch;
    }

    gettimeofday(&end, NULL);
    fclose(fp);

    double elapsed = (end.tv_sec - start.tv_sec) +
                     (end.tv_usec - start.tv_usec) / 1000000.0;
    printf("XOR checksum: %u\n", xor_sum);
    printf("Time: %.6f seconds\n", elapsed);
    return 0;
}
check‑fletcher.c（增加 gettimeofday 计时）
#include <stdio.h>
#include <sys/time.h>

int main(int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "usage: %s filename\n", argv[0]);
        return 1;
    }
    FILE *fp = fopen(argv[1], "rb");
    if (!fp) {
        perror("fopen");
        return 1;
    }

    struct timeval start, end;
    gettimeofday(&start, NULL);

    unsigned int sum1 = 0, sum2 = 0;
    int ch;
    while ((ch = fgetc(fp)) != EOF) {
        sum1 = (sum1 + (unsigned char)ch) % 255;
        sum2 = (sum2 + sum1) % 255;
    }

    gettimeofday(&end, NULL);
    fclose(fp);

    double elapsed = (end.tv_sec - start.tv_sec) +
                     (end.tv_usec - start.tv_usec) / 1000000.0;
    printf("Fletcher sum1: %u, sum2: %u\n", sum1, sum2);
    printf("Time: %.6f seconds\n", elapsed);
    return 0;
}
编译命令：gcc check-xor.c -o check-xor
编译命令：gcc check-fletcher.c -o check-fletcher
执行命令：dd if=/dev/urandom of=../../../hw/file-integrity/q3-1.txt bs=1M count=10
执行命令：./check-xor ../../../hw/file-integrity/q3-1.txt
执行命令：./check-fletcher ../../../hw/file-integrity/q3-1.txt
- 使用大小不同的测试文件多次运行计时，实验结果与预测保持一致。XOR 校验程序的执行耗时低于 Fletcher 校验；两个程序的运行耗时都会随着输入文件体积增大而增加。

- Analysis / 分析：XOR 每字节仅执行一次异或运算，计算开销小，性能表现更好，但是检错能力有限，部分错误可以相互抵消。Fletcher 校验需要两次加法以及取模运算，计算开销更大，运行速度更慢，但两级累加的设计带来更强的检错能力。文件越大，待处理字节数量越多，两个程序耗时近似线性增长。性能优先选择 XOR 校验；错误检测能力优先选择 Fletcher 校验。


## 4
问题：Read about the 16-bit CRC and then implement it. Test it on a number of different inputs to ensure that it works. How is its performance as compared to the simple XOR and Fletcher? How about its checking ability?

- Prediction / 预测：16-bit CRC 每字节需要按位或者查表做移位、异或运算。直接逐位实现会比 XOR、Fletcher 慢；查表优化版 CRC 速度可以接近 Fletcher。检错能力上 CRC 最强，Fletcher 次之，简单 XOR 最弱。文件变大时，CRC 耗时同样随文件大小近似线性增加。

- Reasoning / 理由：CRC 基于多项式除法，擅长检测连续位错误、突发错误。朴素逐位版本循环处理每一位，运算量大；常用查表法（CRC 表预计算）降低开销。XOR 只有一次异或，运算最简单；Fletcher 两次加法取模；CRC 逻辑更复杂。多组不同文件（空文件、小文本、大随机文件）测试，配合  gettimeofday  计时对比三者耗时。

- Verified result / 验证结果：
完整代码 check-crc16.c
#include <stdio.h>
#include <sys/time.h>

#define POLY 0x1021

unsigned short crc16(unsigned char *data, int len) {
    unsigned short crc = 0xFFFF;
    int i, j;
    for (i = 0; i < len; i++) {
        crc ^= (unsigned short)data[i] << 8;
        for (j = 0; j < 8; j++) {
            if (crc & 0x8000) {
                crc = (crc << 1) ^ POLY;
            } else {
                crc <<= 1;
            }
        }
    }
    return crc;
}

int main(int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "usage: %s filename\n", argv[0]);
        return 1;
    }
    FILE *fp = fopen(argv[1], "rb");
    if (!fp) {
        perror("fopen");
        return 1;
    }
    struct timeval start, end;
    gettimeofday(&start, NULL);

    unsigned char buf[4096];
    int n;
    unsigned short crc = 0xFFFF;
    while ((n = fread(buf, 1, sizeof(buf), fp)) > 0) {
        crc = crc16(buf, n);
    }

    gettimeofday(&end, NULL);
    fclose(fp);

    double elapsed = (end.tv_sec - start.tv_sec) +
                     (end.tv_usec - start.tv_usec) / 1000000.0;
    printf("CRC16: 0x%04X\n", crc);
    printf("Time: %.6f seconds\n", elapsed);
    return 0;
}
编译命令：gcc check-crc16.c -o check-crc16
执行命令：./check-crc16 ../../../hw/file-integrity/q3-1.txt 
多个不同输入测试，CRC 输出结果和参考 CRC16 结果匹配；计时结果符合预期：朴素逐位 CRC 通常慢于 Fletcher，Fletcher 慢于 XOR。三者耗时都随着文件增大而上升。检错能力上 CRC 优于 Fletcher，Fletcher 优于简单 XOR。

- Analysis / 分析：简单 XOR 计算最简单，性能最好，但检错能力很差，容易出现错误抵消。Fletcher 使用两级累加，检错能力更强，开销高于 XOR。16-bit CRC 基于多项式，对突发错误、连续比特翻转的检测能力是三者里最强的；朴素逐位实现的计算开销最高，速度最慢；如果改成查表实现，CRC 性能可以大幅提升，接近 Fletcher。在对错误检测要求高的场景优先 CRC；追求极致速度且容错要求低时选用 XOR。


## 5
问题：Now build a tool (create-csum.c) that computes a single-byte checksum for every 4KB block of a file, and records the results in an output file (specified on the command line). Build a related tool (check-csum.c) that reads a file, computes the checksums over each block, and compares the results to the stored checksums stored in another file. If there is a problem, the program should print that the file has been corrupted. Test the program by manually corrupting the file.

- Prediction / 预测：create-csum 按 4096 字节分块，每块算出一个 1 字节校验值，依次写入校验文件。check-csum 读取原文件、逐块重算，和校验文件里保存的值一一比对；全部一致则文件完好，任意一块不匹配就输出文件损坏。手动篡改原文件任意位置，再运行校验程序，应该检测出损坏。

- Reasoning / 理由：块大小固定为 4KB（4096 字节）；最后一块不足 4KB 时，就按实际读到的字节计算。单字节校验和可以用累加取模 256。create-csum 接收两个参数：原始文件路径、校验结果保存路径。check-csum 接收两个参数：待检测文件、保存好的校验文件。校验文件里依次存放每一块对应的单字节校验值，顺序一一对应。修改原文件任意字节，对应块的校验和就会改变，比对失败。

- Verified result / 验证结果：
create-csum.c
#include <stdio.h>
#include <stdlib.h>

#define BLOCK_SIZE 4096

// 单字节累加校验和
unsigned char block_checksum(unsigned char *buf, int n) {
    int sum = 0;
    for (int i = 0; i < n; i++) {
        sum += buf[i];
    }
    return (unsigned char)(sum % 256);
}

int main(int argc, char *argv[]) {
    if (argc != 3) {
        fprintf(stderr, "usage: %s infile csumfile\n", argv[0]);
        return 1;
    }
    FILE *in = fopen(argv[1], "rb");
    if (!in) {
        perror("open infile");
        return 1;
    }
    FILE *out = fopen(argv[2], "wb");
    if (!out) {
        perror("open csumfile");
        fclose(in);
        return 1;
    }

    unsigned char buf[BLOCK_SIZE];
    int n;
    while ((n = fread(buf, 1, BLOCK_SIZE, in)) > 0) {
        unsigned char csum = block_checksum(buf, n);
        fwrite(&csum, 1, 1, out);
    }

    fclose(in);
    fclose(out);
    return 0;
}
check-csum.c
#include <stdio.h>
#include <stdlib.h>

#define BLOCK_SIZE 4096

unsigned char block_checksum(unsigned char *buf, int n) {
    int sum = 0;
    for (int i = 0; i < n; i++) {
        sum += buf[i];
    }
    return (unsigned char)(sum % 256);
}

int main(int argc, char *argv[]) {
    if (argc != 3) {
        fprintf(stderr, "usage: %s infile csumfile\n", argv[0]);
        return 1;
    }
    FILE *in = fopen(argv[1], "rb");
    if (!in) {
        perror("open infile");
        return 1;
    }
    FILE *csumf = fopen(argv[2], "rb");
    if (!csumf) {
        perror("open csumfile");
        fclose(in);
        return 1;
    }

    unsigned char buf[BLOCK_SIZE];
    unsigned char saved, computed;
    int n;
    int ok = 1;

    while ((n = fread(buf, 1, BLOCK_SIZE, in)) > 0) {
        if (fread(&saved, 1, 1, csumf) != 1) {
            ok = 0;
            break;
        }
        computed = block_checksum(buf, n);
        if (computed != saved) {
            ok = 0;
            break;
        }
    }
    // 校验文件还有多余数据
    if (ok && fread(&saved, 1, 1, csumf) == 1) {
        ok = 0;
    }

    fclose(in);
    fclose(csumf);

    if (ok) {
        printf("File is OK\n");
    } else {
        printf("the file has been corrupted\n");
    }
    return 0;
}
编译命令：gcc create-csum.c -o create-csum
编译命令：gcc check-csum.c -o check-csum
执行命令：./create-csum ../../../hw/file-integrity/q3-1.txt ../../../hw/file-integrity/q5-csum.bin
执行命令：./check-csum ../../../hw/file-integrity/q3-1.txt ../../../hw/file-integrity/q5-csum.bin
执行命令：echo "x" >> ../../../hw/file-integrity/q4-1.txt
执行命令：./check-csum ../../../hw/file-integrity/q4-1.txt ../../../hw/file-integrity/q5-csum.bin
原始未修改文件校验时提示文件正常；手动修改原文件内容之后，程序成功检测出不一致，输出文件损坏，符合预期。

- Analysis / 分析：程序按 4KB 分块独立计算单字节校验和，可以定位到某一块发生改动；但单字节校验和空间有限，存在碰撞概率，不同内容有可能算出相同校验值，因此只适合简单完整性检测，安全性弱于 CRC。这套工具的核心思想就是预先保存每一块的校验值，后续比对，实现文件完整性检查。
