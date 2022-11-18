## read

Reads the value from a specified digital input, either HIGH or LOW or Analog value.

### **Syntax**

```cpp
.read(pin);
```

### **Parameters**

pin: D1, D2, D3, D4, D5, D6, A1, A2, A3, A4.

### **Returns**

HIGH or LOW or Value 0 to 1024.

### **Example**

```cpp
Proton_Arduino_PLC plc;
void loop() {
  int val;
  val = plc.read(D1);           // read the digital input pin 1
  Serial.println(val);          // debug value
  val = plc.read(A1);           // read the analog input pin 1
  Serial.println(val);          // debug value
}
```
