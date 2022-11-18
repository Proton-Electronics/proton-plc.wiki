## a1..a4

Reads the value from the specified analog pin. A1 .. A4.

### **Syntax**

```cpp
.a1();
.a2();
.a3();
.a4();
```

### **Parameters**

Nothing.

### **Returns**

The analog reading on the pin. Although it is limited to the resolution of the analog to digital converter (0-1023 for 10 bits or 0-4095 for 12 bits). Data type: int.

### **Example**

```cpp
Proton_Arduino_PLC plc;

void setup() {
  Serial.begin(9600);           //  setup serial
}

void loop() {
  val = plc.a1();               // read the input pin
  Serial.println(val);          // debug value
}
```
