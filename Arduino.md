```c++
#include <Keyboard.h>
int state = 0; //  0: idle, 1: push, 2: pull

void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}


void loop() {
  // int voltage = 1;
  boolean A1_value = digitalRead(A1);
  boolean A2_value = digitalRead(A2);
  
  if(A1_value == 1){
    if (state == 0 ){
      Serial.println("git push");
      state = 1;
    }
  }
  else if(A2_value == 1){
    if (state == 0 ){
      Serial.println("git pull");
      state = 2;
    }
  }
  else{  
    state = 0;
  }
  delay(200);
}

```