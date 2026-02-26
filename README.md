# IOT-ProjetoLed

## Video: 

https://github.com/user-attachments/assets/ca4934b9-0966-4823-b000-44d37305c59f

## Codigo:

int ledRed = T2;

void setup() {

pinMode(ledRed, OUTPUT);

}

void loop() {
  digitalWrite(ledRed, HIGH); //Led vermelho acende
  delay(100); //Delay de 1 segundo
  digitalWrite(ledRed, LOW);
  delay(100); // Apaga o led}
}
