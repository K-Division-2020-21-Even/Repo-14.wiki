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

