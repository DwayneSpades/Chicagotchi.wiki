By default the Arduino IDE doesn't output any exception info when you crash. ESP32-S3's have a Joint Test Action Group (JTAG) debugger that will output exception info if configured correctly. The output is not human readable though, and you'll need an Exception Decoder to get the stack trace from where you crashed back

# Installation
- get the `.vsix` from [dankeboy36's github](https://github.com/dankeboy36/esp-exception-decoder/releases/download/1.0.2/esp-exception-decoder-1.0.2.vsix)
- install to `.arduinoIDE/plugins`, creating the folder if it does not exist
  - on Windows, under `C:\Users\{username}\`
  - on Linux, under `home/{username}/`
 
# Settings
- Tools/Core Level Debug : Debug
- Tools/USB Mode : Hardware CDC and JTAG

Then, Verify + Push
You might error with "Device not found at port" or something similar. This is because the device may switch to its alt port when using these settings -- check the dropdown and switch to the other one to fix.

When you crash you should see an exception

# Exception Decoder
`[Ctrl] + [Alt] + P` -> `ESP Exception Decoder`
- It may ask you to recompile, then it will say "Paste Exception to Decode"

An exception might look like 

```
Core  1 register dump:
PC      : 0x42006189  PS      : 0x00060230  A0      : 0x82006184  A1      : 0x3fcebc20  
A2      : 0x00000001  A3      : 0x3fca868c  A4      : 0x00000003  A5      : 0x00000001  
A6      : 0x0000000a  A7      : 0x00000001  A8      : 0x00000000  A9      : 0x3fcebc10  
A10     : 0x3fcebc84  A11     : 0x00000003  A12     : 0xffffffff  A13     : 0x00000000  
A14     : 0x0000000a  A15     : 0x3fca868c  SAR     : 0x0000001e  EXCCAUSE: 0x0000001d  
EXCVADDR: 0x00000009  LBEG    : 0x40056f5c  LEND    : 0x40056f72  LCOUNT  : 0x00000000  


Backtrace: 0x42006186:0x3fcebc20 0x42006181:0x3fcebc50 0x420054a3:0x3fcebc70 0x4200c481:0x3fcebce0 0x42015329:0x3fcebd20 0x4200c532:0x3fcebd80 0x420078f1:0x3fcebda0 0x4200be21:0x3fcebdc0 0x4200c626:0x3fcebe40 0x4200829b:0x3fcebe70 0x420037a0:0x3fcebea0 0x4200589a:0x3fcebec0 0x42023610:0x3fcebee0 0x4038258d:0x3fcebf00
```