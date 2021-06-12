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
<br/>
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
