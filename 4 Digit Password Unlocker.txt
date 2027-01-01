
/*===============================================
Digicrack -  4-Digit PIN Brute Force attack 
for USB-OTG Android devices. 
     By Yaswanth Maruthi
==================================================*/

int a = 0;
int b = 0;
int c = 0;
int d = 0;

void setup() {
  Serial.begin(9600);
  delay(1000);

  Serial.println("================================");
  Serial.println("   4-DIGIT PIN PRACTICE LAB");
  Serial.println("================================");
}

void loop() {

  if (a == 10) {
    Serial.println("All 4-digit combinations completed.");
    while (true);
  }

  Serial.print(a);
  Serial.print(b);
  Serial.print(c);
  Serial.println(d);

  d++;

  if (d == 10) {
    d = 0;
    c++;

    if (c == 10) {
      c = 0;
      b++;

      if (b == 10) {
        b = 0;
        a++;
      }
    }
  }

  delay(100);
}
