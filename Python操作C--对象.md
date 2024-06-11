# PyDroid破解
1. 定位exit函数,lldb&调试环境变量
```
settings set target.env-vars LD_LIBRARY_PATH=/data/local/tmp/xpython/aarch64-linux-android/lib:/data/local/tmp/xpython
```
2. 找到目标函数
![image](https://github.com/lpcdma/x_blog/assets/2943003/d6782361-ed64-47b8-9f83-cdd758035388)
3. 找到目标函数中getenv上部分代码patch掉
![image](https://github.com/lpcdma/x_blog/assets/2943003/8028f898-2110-4d17-8382-0c7828f99971)

# python代码
```
#loadso.py
import ctypes
lib = ctypes.cdll.LoadLibrary('./test.so')
lib.my_calculate.restype = ctypes.c_long

if __name__ == '__main__':
    addr = lib.my_calculate()
    print(hex(addr))
    import cppyy
    cppyy.cppdef("""
    class MyClass {
    public:
        int x;
        int y;
    };""")
    from cppyy.gbl import MyClass
    sobj = cppyy.bind_object(addr, 'MyClass')
    print(hex(sobj.x))
    print(hex(sobj.y))
    sobj.x += 1
    sobj.y *= 2
    print(hex(sobj.x))
    print(hex(sobj.y))

    lib.my_calculate1()
```
# C++代码
```
#include <iostream>
#include <string>
#include <cstdlib>
#include <vector>
#include <stdio.h>


class Test{
    private:
        double _calculate(int a, double b);
    public:
        double calculate(int a, double b, char c[], int * d, double * e, char ** f);
        int x = 0x9527;
        int y = 0x9528;
};

double Test::_calculate(int a, double b){
    double res = a+b;
    std::cout<<"res: "<<res<<std::endl;
    return res;
}

double Test::calculate(int a, double b, char c[], int * d, double * e, char ** f){
    std::cout<<"a: "<<a<<std::endl;
    std::cout<<"b: "<<b<<std::endl;
    std::cout<<"c: "<<c<<std::endl;
    std::cout<<"d: "<<d[0]<<d[1]<<std::endl;
    std::cout<<"e: "<<e[0]<<e[1]<<std::endl;
    std::cout<<"f: "<<f[0]<<f[1]<<std::endl;
    return this->_calculate(a, b);
}


static Test* gTest = nullptr;

// 封装C接口
extern "C"{
// 创建对象
    Test* test_new(){
        Test* ret = new Test;
        // printf("cpp test addr %p\n", ret);
        return ret;
    }
    int64_t my_calculate(){
        Test* ret = new Test;
        printf("cpp test addr %p\n", ret);
        gTest = ret;
        return (int64_t)ret;
    }

    int64_t my_calculate1(){
        Test* ret = gTest;
        printf("cpp test addr %p\n", ret);
        printf("cpp test addr %x\n", ret->x);
        printf("cpp test addr %x\n", ret->y);
        return (int64_t)ret;
    }
}
```
# 编译执行

```
g++ -shared -Wl,-soname,test -o test.so -fPIC test.cpp
python loadso.py
```