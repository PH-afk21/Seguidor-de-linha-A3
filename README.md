# Seguidor-de-linha-A3
Código para o protótipo seguidor de linha para A3

// Desliga o LED de feedback (usaria o pino 13, que é do motor B)
#define NO_LED_FEEDBACK_CODE
#define IR_RECEIVE_PIN 2        // sinal (S) do receptor IR
#include "TinyIRReceiver.hpp"

//Motores
int motorA_PWM = 10;  // Esquerdo
int motorB_PWM = 11;  // Direito
int motorA_EN = 12;
int motorB_EN = 13;
//Sensores TCRT5000
int sensorDireito = 7;
int sensorCentro = 6;
int sensorEsquerdo = 5;
int leituraDireito, leituraCentro, leituraEsquerdo;

//Velocidades (agora globais)
int veloc0 = 0;
int veloc1 = 160;
int veloc2 = 160;
int veloc3 = 110;
int veloc4 = 110;

// Controle remoto: botão OK liga/desliga
const uint8_t CMD_TOGGLE = 0x1C;
bool ligado = false;                 // começa parado
unsigned long ultimoToggle = 0;

// Perda de linha
const unsigned long TEMPO_PERDIDO = 500;  // ms sem ver a linha para parar
unsigned long ultimoVisto = 0;

void setup() {
  Serial.begin(9600);
  pinMode(motorA_PWM, OUTPUT);
  pinMode(motorA_EN, OUTPUT);
  pinMode(motorB_PWM, OUTPUT);
  pinMode(motorB_EN, OUTPUT);
  pinMode(sensorDireito, INPUT);
  pinMode(sensorCentro, INPUT);
  pinMode(sensorEsquerdo, INPUT);
  initPCIInterruptForTinyIRReceiver();
  parar();
}

void loop() {
  lerControle();
  if (!ligado) { parar(); return; }
  leitura();
  seguidor();
}

void lerControle() {
  if (TinyIRReceiverDecode()) {
    uint8_t cmd = TinyIRReceiverData.Command;
    Serial.println(cmd, HEX);   // para conferir o código do botão
    if (cmd == CMD_TOGGLE && millis() - ultimoToggle > 500) {
      ultimoToggle = millis();
      ligado = !ligado;
      if (ligado) ultimoVisto = millis();
    }
  }
}

void leitura() {
  leituraDireito = digitalRead(sensorDireito);
  leituraCentro = digitalRead(sensorCentro);
  leituraEsquerdo = digitalRead(sensorEsquerdo);
}

void seguidor() {
  bool viuLinha = (leituraDireito == 1) || (leituraCentro == 1) || (leituraEsquerdo == 1);
  if (viuLinha) ultimoVisto = millis();

  if ((leituraDireito == 0) && (leituraCentro == 1) && (leituraEsquerdo == 0)) {
    frente();
  }
  if ((leituraDireito == 1) && (leituraCentro == 0) && (leituraEsquerdo == 0)) {
    esquerda();
  }
  if ((leituraDireito == 0) && (leituraCentro == 0) && (leituraEsquerdo == 1)) {
    direita();
  }
  // Perdeu a linha por mais de 0,5 s: para
  if (!viuLinha && millis() - ultimoVisto > TEMPO_PERDIDO) {
    parar();
  }
}

void frente() {
  digitalWrite(motorA_EN, HIGH);
  digitalWrite(motorB_EN, HIGH);
  analogWrite(motorA_PWM, veloc1);
  analogWrite(motorB_PWM, veloc2);
}

void direita() {
  digitalWrite(motorA_EN, HIGH);
  digitalWrite(motorB_EN, LOW);
  analogWrite(motorA_PWM, veloc3);
  analogWrite(motorB_PWM, veloc0);
}

void esquerda() {
  digitalWrite(motorA_EN, LOW);
  digitalWrite(motorB_EN, HIGH);
  analogWrite(motorA_PWM, veloc0);
  analogWrite(motorB_PWM, veloc4);
}

void parar() {
  analogWrite(motorA_PWM, 0);
  analogWrite(motorB_PWM, 0);
}
