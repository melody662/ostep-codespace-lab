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
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 3
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：


## 4
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：


## 5
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：
