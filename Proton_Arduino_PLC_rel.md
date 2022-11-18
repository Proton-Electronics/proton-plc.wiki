## rel1..rel5

Write a HIGH or a LOW value to a relay.

### **Syntax**

```cpp
.rel1(value);
.rel2(value);
.rel3(value);
.rel4(value);
.rel5(value);
```

### **Parameters**

value: HIGH or LOW or \_ON or \_OFF.

### **Returns**

Nothing

### **Example**

```cpp
Proton_Arduino_PLC plc;
void loop() {
  plc.rel1(_ON);  // sets the relay 1 on
  delay(1000);    // waits for a second
  plc.rel1(_OFF); // sets the relay 1 off
  delay(1000);    // waits for a second
}
```
