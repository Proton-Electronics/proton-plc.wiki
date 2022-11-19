## off

Set relay 1..5 to OFF.

### **Syntax**

```cpp
.off(relay_pin);
```

### **Parameters**

relay_pin: REL1, REL2, REL3, REL4, REL5.

### **Returns**

Nothing.

### **Example**

```cpp
Proton_Arduino_PLC plc;
void loop() {
  plc.off(REL1); //
}
```
