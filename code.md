const int DHT_PIN     = 2;
const int DS18B20_PIN = 3;
const int RAIN_DO_PIN = 4;

const int TFT_RST     = 8;
const int TFT_DC      = 9;
const int TFT_CS      = 10;
const int TFT_MOSI    = 11;
const int TFT_SCLK    = 13;

const int MQ135_PIN   = A1;
const int I2C_SDA     = A4;
const int I2C_SCL     = A5;

const long BAUD_RATE  = 9600;
const int LOOP_DELAY  = 2000;
const int BMP_ADDR    = 0x77;

int ac1, ac2, ac3;
unsigned int ac4, ac5, ac6;
int b1, b2, mb, mc, md;

void spiWriteByte(byte data) {
  for (int i = 7; i >= 0; i--) {
    digitalWrite(TFT_SCLK, LOW);
    digitalWrite(TFT_MOSI, (data & (1 << i)) ? HIGH : LOW);
    digitalWrite(TFT_SCLK, HIGH);
  }
  digitalWrite(TFT_SCLK, LOW);
}

void tftWriteCmd(byte cmd) {
  digitalWrite(TFT_CS, LOW);
  digitalWrite(TFT_DC, LOW);
  spiWriteByte(cmd);
  digitalWrite(TFT_CS, HIGH);
}

void tftWriteData(byte data) {
  digitalWrite(TFT_CS, LOW);
  digitalWrite(TFT_DC, HIGH);
  spiWriteByte(data);
  digitalWrite(TFT_CS, HIGH);
}

void tftInitBasic() {
  pinMode(TFT_CS, OUTPUT);
  pinMode(TFT_DC, OUTPUT);
  pinMode(TFT_RST, OUTPUT);
  pinMode(TFT_MOSI, OUTPUT);
  pinMode(TFT_SCLK, OUTPUT);

  digitalWrite(TFT_CS, HIGH);
  digitalWrite(TFT_RST, LOW);
  delay(50);
  digitalWrite(TFT_RST, HIGH);
  delay(120);

  tftWriteCmd(0x01);
  delay(120);
  tftWriteCmd(0x11);
  delay(120);
  tftWriteCmd(0x3A);
  tftWriteData(0x55);
  tftWriteCmd(0x29);
}

void tftFillColor(unsigned int color) {
  tftWriteCmd(0x2A);
  tftWriteData(0x00); tftWriteData(0x00);
  tftWriteData(0x00); tftWriteData(0xA9);

  tftWriteCmd(0x2B);
  tftWriteData(0x00); tftWriteData(0x00);
  tftWriteData(0x01); tftWriteData(0x3F);

  tftWriteCmd(0x2C);
  digitalWrite(TFT_CS, LOW);
  digitalWrite(TFT_DC, HIGH);
  byte hi = (color >> 8) & 0xFF;
  byte lo = color & 0xFF;
  for (unsigned long i = 0; i < 170UL * 320UL; i++) {
    spiWriteByte(hi);
    spiWriteByte(lo);
  }
  digitalWrite(TFT_CS, HIGH);
}

void i2cStart() {
  pinMode(I2C_SDA, INPUT_PULLUP);
  pinMode(I2C_SCL, INPUT_PULLUP);
  delayMicroseconds(5);
  pinMode(I2C_SDA, OUTPUT);
  digitalWrite(I2C_SDA, LOW);
  delayMicroseconds(5);
  pinMode(I2C_SCL, OUTPUT);
  digitalWrite(I2C_SCL, LOW);
  delayMicroseconds(5);
}

void i2cStop() {
  pinMode(I2C_SDA, OUTPUT);
  digitalWrite(I2C_SDA, LOW);
  delayMicroseconds(5);
  pinMode(I2C_SCL, INPUT_PULLUP);
  delayMicroseconds(5);
  pinMode(I2C_SDA, INPUT_PULLUP);
  delayMicroseconds(5);
}

bool i2cWriteByte(byte b) {
  for (int i = 7; i >= 0; i--) {
    pinMode(I2C_SDA, (b & (1 << i)) ? INPUT_PULLUP : OUTPUT);
    if (!(b & (1 << i))) digitalWrite(I2C_SDA, LOW);
    delayMicroseconds(2);
    pinMode(I2C_SCL, INPUT_PULLUP);
    delayMicroseconds(5);
    pinMode(I2C_SCL, OUTPUT);
    digitalWrite(I2C_SCL, LOW);
    delayMicroseconds(3);
  }
  pinMode(I2C_SDA, INPUT_PULLUP);
  delayMicroseconds(2);
  pinMode(I2C_SCL, INPUT_PULLUP);
  delayMicroseconds(5);
  bool ack = (digitalRead(I2C_SDA) == LOW);
  pinMode(I2C_SCL, OUTPUT);
  digitalWrite(I2C_SCL, LOW);
  delayMicroseconds(3);
  return ack;
}

byte i2cReadByte(bool sendAck) {
  byte val = 0;
  pinMode(I2C_SDA, INPUT_PULLUP);
  for (int i = 7; i >= 0; i--) {
    delayMicroseconds(2);
    pinMode(I2C_SCL, INPUT_PULLUP);
    delayMicroseconds(5);
    if (digitalRead(I2C_SDA)) val |= (1 << i);
    pinMode(I2C_SCL, OUTPUT);
    digitalWrite(I2C_SCL, LOW);
    delayMicroseconds(3);
  }
  if (sendAck) {
    pinMode(I2C_SDA, OUTPUT);
    digitalWrite(I2C_SDA, LOW);
  } else {
    pinMode(I2C_SDA, INPUT_PULLUP);
  }
  delayMicroseconds(2);
  pinMode(I2C_SCL, INPUT_PULLUP);
  delayMicroseconds(5);
  pinMode(I2C_SCL, OUTPUT);
  digitalWrite(I2C_SCL, LOW);
  pinMode(I2C_SDA, INPUT_PULLUP);
  return val;
}

int bmpRead16(byte reg) {
  i2cStart();
  i2cWriteByte((BMP_ADDR << 1) | 0);
  i2cWriteByte(reg);
  i2cStart();
  i2cWriteByte((BMP_ADDR << 1) | 1);
  byte hi = i2cReadByte(true);
  byte lo = i2cReadByte(false);
  i2cStop();
  return (int)((hi << 8) | lo);
}

unsigned int bmpReadU16(byte reg) {
  return (unsigned int)bmpRead16(reg);
}

void bmpWriteReg(byte reg, byte val) {
  i2cStart();
  i2cWriteByte((BMP_ADDR << 1) | 0);
  i2cWriteByte(reg);
  i2cWriteByte(val);
  i2cStop();
}

void bmpInit() {
  ac1 = bmpRead16(0xAA);
  ac2 = bmpRead16(0xAC);
  ac3 = bmpRead16(0xAE);
  ac4 = bmpReadU16(0xB0);
  ac5 = bmpReadU16(0xB2);
  ac6 = bmpReadU16(0xB4);
  b1  = bmpRead16(0xB6);
  b2  = bmpRead16(0xB8);
  mb  = bmpRead16(0xBA);
  mc  = bmpRead16(0xBC);
  md  = bmpRead16(0xBE);
}

float bmpReadTempC() {
  bmpWriteReg(0xF4, 0x2E);
  delay(5);
  long ut = (unsigned int)bmpRead16(0xF6);
  long x1 = ((ut - (long)ac6) * (long)ac5) >> 15;
  long x2 = ((long)mc << 11) / (x1 + md);
  long b5 = x1 + x2;
  return ((b5 + 8) >> 4) / 10.0;
}

long bmpReadPressurePa() {
  bmpWriteReg(0xF4, 0x2E);
  delay(5);
  long ut = (unsigned int)bmpRead16(0xF6);

  bmpWriteReg(0xF4, 0x34);
  delay(5);
  byte msb = bmpRead16(0xF6) >> 8;
  byte lsb = bmpRead16(0xF7) >> 8;
  long up = (((long)msb << 8) | (long)lsb);

  long x1 = ((ut - (long)ac6) * (long)ac5) >> 15;
  long x2 = ((long)mc << 11) / (x1 + md);
  long b5 = x1 + x2;

  long b6 = b5 - 4000;
  x1 = ((long)b2 * ((b6 * b6) >> 12)) >> 11;
  x2 = ((long)ac2 * b6) >> 11;
  long x3 = x1 + x2;
  long b3 = ((((long)ac1 * 4 + x3)) + 2) >> 2;
  x1 = ((long)ac3 * b6) >> 13;
  x2 = ((long)b1 * ((b6 * b6) >> 12)) >> 16;
  x3 = ((x1 + x2) + 2) >> 2;
  unsigned long b4 = ((unsigned long)ac4 * (unsigned long)(x3 + 32768)) >> 15;
  unsigned long b7 = ((unsigned long)up - b3) * 50000UL;

  long p;
  if (b7 < 0x80000000UL) {
    p = (b7 * 2) / b4;
  } else {
    p = (b7 / b4) * 2;
  }
  x1 = (p >> 8) * (p >> 8);
  x1 = (x1 * 3038) >> 16;
  x2 = (-7357 * p) >> 16;
  p = p + ((x1 + x2 + 3791) >> 4);
  return p;
}

bool readDHT22(float &tempC, float &humidity) {
  byte data[5] = {0, 0, 0, 0, 0};

  pinMode(DHT_PIN, OUTPUT);
  digitalWrite(DHT_PIN, LOW);
  delay(18);
  digitalWrite(DHT_PIN, HIGH);
  delayMicroseconds(40);
  pinMode(DHT_PIN, INPUT_PULLUP);

  unsigned long timeout = micros();
  while (digitalRead(DHT_PIN) == HIGH) {
    if (micros() - timeout > 100) return false;
  }
  timeout = micros();
  while (digitalRead(DHT_PIN) == LOW) {
    if (micros() - timeout > 100) return false;
  }
  timeout = micros();
  while (digitalRead(DHT_PIN) == HIGH) {
    if (micros() - timeout > 100) return false;
  }

  for (int i = 0; i < 40; i++) {
    timeout = micros();
    while (digitalRead(DHT_PIN) == LOW) {
      if (micros() - timeout > 100) return false;
    }
    unsigned long highStart = micros();
    while (digitalRead(DHT_PIN) == HIGH) {
      if (micros() - highStart > 120) return false;
    }
    if ((micros() - highStart) > 45) {
      data[i / 8] |= (1 << (7 - (i % 8)));
    }
  }

  byte checksum = data[0] + data[1] + data[2] + data[3];
  if (checksum != data[4]) return false;

  int rawHum = (data[0] << 8) | data[1];
  humidity = rawHum / 10.0;

  int rawTemp = ((data[2] & 0x7F) << 8) | data[3];
  tempC = rawTemp / 10.0;
  if (data[2] & 0x80) tempC = -tempC;

  return true;
}

bool dsReset() {
  pinMode(DS18B20_PIN, OUTPUT);
  digitalWrite(DS18B20_PIN, LOW);
  delayMicroseconds(480);
  pinMode(DS18B20_PIN, INPUT);
  delayMicroseconds(70);
  bool presence = (digitalRead(DS18B20_PIN) == LOW);
  delayMicroseconds(410);
  return presence;
}

void dsWriteByte(byte b) {
  for (int i = 0; i < 8; i++) {
    pinMode(DS18B20_PIN, OUTPUT);
    digitalWrite(DS18B20_PIN, LOW);
    if (b & (1 << i)) {
      delayMicroseconds(6);
      pinMode(DS18B20_PIN, INPUT);
      delayMicroseconds(64);
    } else {
      delayMicroseconds(60);
      pinMode(DS18B20_PIN, INPUT);
      delayMicroseconds(10);
    }
  }
}

byte dsReadByte() {
  byte val = 0;
  for (int i = 0; i < 8; i++) {
    pinMode(DS18B20_PIN, OUTPUT);
    digitalWrite(DS18B20_PIN, LOW);
    delayMicroseconds(6);
    pinMode(DS18B20_PIN, INPUT);
    delayMicroseconds(9);
    if (digitalRead(DS18B20_PIN)) val |= (1 << i);
    delayMicroseconds(55);
  }
  return val;
}

float readDS18B20() {
  if (!dsReset()) return -999.0;
  dsWriteByte(0xCC);
  dsWriteByte(0x44);
  delay(750);

  if (!dsReset()) return -999.0;
  dsWriteByte(0xCC);
  dsWriteByte(0xBE);

  byte lsb = dsReadByte();
  byte msb = dsReadByte();
  int raw = (msb << 8) | lsb;
  return raw / 16.0;
}

void setup() {
  Serial.begin(BAUD_RATE);
  pinMode(RAIN_DO_PIN, INPUT);
  pinMode(MQ135_PIN, INPUT);

  tftInitBasic();
  tftFillColor(0x001F);
  bmpInit();

  Serial.println("System Ready");
}

void loop() {
  float dhtTemp = 0.0, dhtHum = 0.0;
  bool dhtOk = readDHT22(dhtTemp, dhtHum);

  float dsTemp = readDS18B20();
  float bmpTemp = bmpReadTempC();
  long pressurePa = bmpReadPressurePa();
  float pressureHpa = pressurePa / 100.0;

  bool isRaining = (digitalRead(RAIN_DO_PIN) == LOW);
  int airQualityRaw = analogRead(MQ135_PIN);

  Serial.println("---- Sensor Readings ----");
  if (dhtOk) {
    Serial.print("DHT22 Temp: "); Serial.print(dhtTemp); Serial.print(" C | ");
    Serial.print("Humidity: "); Serial.print(dhtHum); Serial.println(" %");
  } else {
    Serial.println("DHT22: Read Error");
  }

  Serial.print("DS18B20 Temp: "); Serial.print(dsTemp); Serial.println(" C");
  Serial.print("BMP180 Temp: "); Serial.print(bmpTemp); Serial.print(" C | ");
  Serial.print("Pressure: "); Serial.print(pressureHpa); Serial.println(" hPa");
  Serial.print("Rain Detected: "); Serial.println(isRaining ? "YES" : "NO");
  Serial.print("MQ-135 Raw: "); Serial.println(airQualityRaw);

  delay(LOOP_DELAY);
}
