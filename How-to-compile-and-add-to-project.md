

To compile, ensure you 

make clean
rm -rf build/
rm -rf /tmp/libtommath*

then

sh ios-build.sh

#2 Adding to xcode project
* include the build/libtommath.a in Build Phases : Link Binary With Library +
* include the path in your Library Search Path in Build Settings
* include the path in Header Search Path in Build Settings

example:
#import <tommath.h>

...

 mp_int number1, number2, number3;
    
    mp_init(&number1);
    mp_init(&number2);
    mp_init(&number3);
    
    mp_read_radix(&number1, "0a120edfff558c98a73015d5d67e8990", 16);
    mp_read_radix(&number2, "12e6f45d698c7b7009a841c1348d6ff4", 16);
    
    mp_mul(&number1, &number2, &number3);
    
    char output_bn[1000];
    mp_toradix(&number3, output_bn, 16);
    NSLog(@"number3:%s", output_bn);
    
    mp_div(&number3, &number1, &number2, NULL);
    mp_toradix(&number2, output_bn, 16);
    NSLog(@"number2:%s", output_bn);