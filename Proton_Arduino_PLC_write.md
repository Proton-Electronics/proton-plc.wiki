## write

Writes an analog value to a pin AO1 or AO2.

### **Syntax**

```cpp
.write(pin, value);
```

### **Parameters**

pin: AO1, AO2.

### **Returns**

Nothing.

### **Example**

```cpp
Proton_Arduino_PLC plc;
void loop() {
  val = plc.a1();   // read the input pin A1
  plc.write(AO1, val / 4); // analogRead values go from 0 to 1023, analogWrite values from 0 to 255
}
```
