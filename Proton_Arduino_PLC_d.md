## d1..d6

Reads the value from a specified digital input, either HIGH or LOW.

### **Syntax**

```cpp
.d1();
.d2();
.d3();
.d4();
.d5();
.d6();
```

### **Parameters**

Nothing.

### **Returns**

HIGH or LOW.

### **Example**

```cpp
Proton_Arduino_PLC plc;
void loop() {
  int val = plc.d1();   // read the input D1
  plc.rel1(val);        // sets the relay 1 to the digital input 1
}
```
