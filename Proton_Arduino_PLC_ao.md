## ao1..ao2

Writes an analog value to a pin AO1 or AO2.

### **Syntax**

```cpp
.ao1(value);
.ao2(value);
```

### **Parameters**

value: the duty cycle: between 0 (0v) and 255 (10v). Allowed data types: int.

### **Returns**

Nothing.

### **Example**

```cpp
Proton_Arduino_PLC plc;
void loop() {
  val = plc.a1();   // read the input pin A1
  plc.ao1(val / 4); // analogRead values go from 0 to 1023, analogWrite values from 0 to 255
}
```
