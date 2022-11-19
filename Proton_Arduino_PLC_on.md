## on

Set relay 1..5 to ON.

### **Syntax**

```cpp
.on(relay_pin);
```

### **Parameters**

relay_pin: REL1, REL2, REL3, REL4, REL5.

### **Returns**

Nothing.

### **Example**

```cpp
Proton_Arduino_PLC plc;
void loop() {
  plc.on(REL1); //
}
```
