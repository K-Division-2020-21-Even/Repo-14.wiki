# 1.LED BLINK


![t725](https://user-images.githubusercontent.com/83573653/121651348-25172880-cab8-11eb-9506-f6dc284c35fa.png)
  <br/>
void setup()<br/>
{<br/>
pinMode(10, OUTPUT);<br/>
}<br/>
<br/>
void loop()<br/>
{<br/>
digitalWrite(10, HIGH);<br/>
delay((1153/500)*1000); // Wait for 2306 millisecond(s)<br/>
digitalWrite(10, LOW);<br/>
delay((1153/500)*1000); // Wait for 2306 millisecond(s)<br/>
}<br/>
<br/>





# 2.TRAFFIC LIGHT 

![t725 (1)](https://user-images.githubusercontent.com/83573653/121651455-4415ba80-cab8-11eb-85a6-39cf58a78ce2.png)

int red=12;<br/>
int yellow=8; <br/>
int green=13;<br/>
<br/>
void setup()<br/>
{<br/>
pinMode(red,OUTPUT);<br/>
pinMode(yellow,OUTPUT);<br/>
pinMode(green,OUTPUT);<br/>
<br/>
}<br/>
void loop()<br/>
{<br/>
digitalWrite(red,HIGH); //blink red led<br/>
delay(2500);<br/>
digitalWrite(red,LOW); //STOP BLINK<br/>
<br/>
digitalWrite(yellow,HIGH);//blink yellow led<br/>
delay(2500);<br/>
digitalWrite(yellow,LOW);//STOP BLINK<br/>
<br/>
digitalWrite(green,HIGH);//blink green led<br/>
delay(2500);<br/>
digitalWrite(green,LOW);//STOP BLINK<br/>
<br/>
}


# 2.a<br/>
![2021-06-11-14-07-19](https://user-images.githubusercontent.com/83573653/121768187-830c4480-cb7a-11eb-9d1e-9c9a0a2fd92d.png)
<br/>
// Arduino Two Way Traffic Light by Average Education<br/>
<br/>
// Traffic light one<br/>
int red1 = 10;<br/>
int yellow1 = 9;<br/>
int green1 = 8;<br/>
<br/>
// Traffic light two<br/>
int red2 = 13;<br/>
int yellow2 = 12;<br/>
int green2 = 11;<br/>
<br/>
void setup () {<br/>
// Traffic light one<br/>
pinMode (red1, OUTPUT);<br/>
pinMode (yellow1, OUTPUT);<br/>
pinMode (green1, OUTPUT);<br/>
<br/>
// Traffic light two<br/>
pinMode (red2, OUTPUT);<br/>
pinMode (yellow2, OUTPUT);<br/>
pinMode (green2, OUTPUT);<br/>
}<br/>
void loop () {<br/>
changeLights ();<br/>
delay(10000);<br/>
}<br/>
<br/>
void changeLights () {<br/>
// Both yellow lights turns on<br/>
digitalWrite(green1, LOW);<br/>
digitalWrite(yellow1, HIGH);<br/>
digitalWrite(yellow2, HIGH);<br/>
delay (7000);<br/>
<br/>
// turns off both yellow and turns on red1 and green2<br/>
digitalWrite(yellow1, LOW);<br/>
digitalWrite(red1, HIGH);<br/>
digitalWrite(yellow2, LOW);<br/>
digitalWrite(red2, LOW);<br/>
digitalWrite(green2, HIGH);<br/>
delay(7000);<br/>
<br/>
// both of the yellow lights turns on<br/> 
digitalWrite(yellow1, HIGH);<br/>
digitalWrite(yellow2, HIGH);<br/>
digitalWrite(green2, LOW);<br/>
delay(3000);<br/>
<br/>
// turns off both yellow light and turns on grren1 and red2<br/>
digitalWrite(green1, HIGH);<br/>
digitalWrite(yellow1, LOW);<br/>
digitalWrite(red1, LOW);<br/>
digitalWrite(yellow2, LOW);<br/>
digitalWrite(red2, HIGH);<br/>
delay(7000);<br/>
<br/>}
<br/>







# 2.b<br/>
![WhatsApp Image 2021-06-14 at 7 26 44 PM](https://user-images.githubusercontent.com/83573653/121907818-0b8d0f80-cd4a-11eb-9738-cc61032d5649.jpeg)

int WalkRequest = 0;  // Variable used to store the state of the Walk Push Button<br/>
const int WalkButton = 2;<br/>
const int RedPedLED = 6;<br/>
const int WhitePedLED = 4;<br/>

//  Setup Variables for Station 1 Traffic Light Components<br/>
const int Red1LED = 8;<br/>
const int Yellow1LED = 9;<br/>
const int Green1LED = 10;<br/>

//  Setup Variables for Station 2 Traffic Light Components<br/>
const int Red2LED = 11;<br/>
const int Yellow2LED = 12;<br/>
const int Green2LED = 13;<br/>
<br/>
// variables that will change:<br/>
volatile int buttonState = 0;  <br/>
<br/>



void setup() {<br/>
  pinMode(RedPedLED, OUTPUT);  //  Sets all LED's as OUTPUT<br/>
  pinMode(WhitePedLED, OUTPUT);<br/>
  pinMode(Red1LED, OUTPUT);<br/>
  pinMode(Yellow1LED, OUTPUT);<br/>
  pinMode(Green1LED, OUTPUT);<br/>
  pinMode(Red2LED, OUTPUT);<br/>
  pinMode(Yellow2LED, OUTPUT);<br/>
  pinMode(Green2LED, OUTPUT);<br/>
  pinMode(WalkButton, INPUT);  //  Sets Push Button as INPUT<br/>
<br/>
  attachInterrupt(0, pin_ISR, CHANGE);  <br/>
<br/>
  // Set Initial state of all red LED to HIGH<br/>
  digitalWrite (Red1LED, HIGH);<br/>
  digitalWrite (Red2LED, HIGH);<br/>
  digitalWrite (RedPedLED, HIGH);<br/>
}<br/>
<br/>


<br/>
void loop() {<br/>
  <br/>
  // Station 1 Timing<br/>
  delay(2500);  //  2.5 Seconds of Red<br/>
  digitalWrite(Red1LED, LOW);  //  Sets Red1 OFF Green ON<br/>
  digitalWrite(Green1LED, HIGH);<br/>
  delay(15000);  // 15 Seconds of Green<br/>
  digitalWrite(Green1LED, LOW);  //  Sets Green1 OFF Yellow ON<br/>
  digitalWrite(Yellow1LED, HIGH);<br/>
  delay(3500);  // 3.5 Seconds of Yellow<br/>
  digitalWrite(Yellow1LED, LOW);  //  Sets Yellow1 OFF Red ON<br/>
  digitalWrite(Red1LED, HIGH);<br/>
<br/>
  if (WalkRequest == 1) {  //  If the button has been pressed<br/>
    WalkCycle();  //  Exit main loop and run WalkCycle () function<br/>
  }<br/>

<br/>

  // Station 2 Timing<br/>
  delay(2500);  //  2.5 Seconds of Red<br/>
  digitalWrite(Red2LED, LOW); digitalWrite(Green2LED, HIGH);  //  Sets Red2 OFF Green ON<br/>
  delay(15000);  // 15 Seconds of Green<br/>
  digitalWrite(Green2LED, LOW); digitalWrite(Yellow2LED, HIGH);  //  Sets Green2 OFF Yellow ON<br/>
  delay(3500);  // 3.5 Seconds of Yellow<br/>
  digitalWrite(Yellow2LED, LOW); digitalWrite(Red2LED, HIGH);  //  Sets Yellow2 OFF Red ON<br/>
<br/>
  if (WalkRequest == 1) {  //  If the button has been pressed<br/>
    WalkCycle();  //  Exit main loop and run WalkCycle () function<br/>
  }<br/>
}<br/>


<br/>
void WalkCycle() {<br/>
  delay(3500);  //  3.5 Second delay before "WALK" begins<br/>
  digitalWrite (WhitePedLED, HIGH); digitalWrite (RedPedLED, LOW);  // Turn on White Pedestrian Light<br/>
  delay (15000);  // 15 Second delay to allow crossing street<br/>
  digitalWrite (WhitePedLED, LOW); digitalWrite(WalkButton, LOW);  // Turn off White Pedestrian Light<br/>
  delay(250);<br/>
  for (int x = 0; x < 5; x++) {  // Flash White Ped LED 5X<br/>
    digitalWrite(WhitePedLED, HIGH);<br/>
    delay(250);<br/>
    digitalWrite(WhitePedLED, LOW);<br/>
    delay(250);<br/>
  }<br/>
  digitalWrite(RedPedLED, HIGH);<br/>
  WalkRequest = 0; //  Reset Push Button<br/>
  asm volatile ("  jmp 0");  // Soft-reset of sketch. Makes sure Station 1 "MAIN" always gets Green after a walk cycle<br/>
}<br/>




void pin_ISR() {<br/>
  buttonState = digitalRead(WalkButton);<br/>
  (WalkRequest = 1);  //  Walk button has been pressed<br/>
  // digitalWrite(WhitePedLED, buttonState);  // Test Light for Interrupt use only during testing!<br/>
}<br/>
<br/>
<br/>