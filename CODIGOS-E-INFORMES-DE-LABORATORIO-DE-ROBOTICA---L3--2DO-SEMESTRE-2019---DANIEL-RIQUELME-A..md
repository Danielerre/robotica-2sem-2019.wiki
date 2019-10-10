# INFORME 2 - LABORATORIO ROBOTICA L3 SEGUNDO SEMESTRE 2019.

## CODIGO PRUEBA ARDUINO UNO - SOLO LED
### POTENCIA DE TRABAJO LED: 1.7 Y 3.3 VOLTS

int i=1;
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(12, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {

 
    for (i = 0; i <= 255; i++)
    {
      analogWrite(11,i);   // turn the LED on (HIGH is the voltage level)
      delay(10);                       // wait for a second
      analogWrite(11, 0);    // turn the LED off by making the voltage LOW
      delay(10);
    }
    for (i = 255; i >= 0; i--)
    {
      analogWrite(11,i);   // turn the LED on (HIGH is the voltage level)
      delay(10);                       // wait for a second
      analogWrite(11, 0);    // turn the LED off by making the voltage LOW
      delay(10);
    }
       
    // wait for a second
}

## ESQUEMA PROTOBOARD:

https://drive.google.com/file/d/1_jetgTsFoFiKmjEYOW43Bq8xvTnUPQRJ/view?usp=sharing

## CODIGO II - POTENCIOMETRO

//Variable donde almacenaremos el valor del potenciometro
long valor;
 
void setup() {
  //Inicializamos la comunicación serial
  Serial.begin(9600);
 
  //Escribimos por el monitor serie mensaje de inicio
  Serial.println("Inicio de sketch - valores del potenciometro");
 
}
 
void loop() {
  // leemos del pin A0 valor
  valor = analogRead(A0);
 
  //Imprimimos por el monitor serie
  Serial.print("El valor es = ");
  Serial.println(valor);
  delay(100);


