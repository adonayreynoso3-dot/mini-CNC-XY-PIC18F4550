//================ LCD ================================
sbit LCD_RS at RB0_bit;
sbit LCD_EN at RB1_bit;
sbit LCD_D4 at RB2_bit;
sbit LCD_D5 at RB3_bit;
sbit LCD_D6 at RB4_bit;
sbit LCD_D7 at RB5_bit;

sbit LCD_RS_Direction at TRISB0_bit;
sbit LCD_EN_Direction at TRISB1_bit;
sbit LCD_D4_Direction at TRISB2_bit;
sbit LCD_D5_Direction at TRISB3_bit;
sbit LCD_D6_Direction at TRISB4_bit;
sbit LCD_D7_Direction at TRISB5_bit;

//=====================================================
// DRIVERS
//=====================================================
#define X_STEP LATA.F0
#define Y_STEP LATA.F2

#define X_DIR  LATD.F0
#define Y_DIR  LATD.F1

//=====================================================
// BOTONES
//=====================================================
#define BTN_CUADRADO  PORTC.F0
#define BTN_TRIANGULO PORTC.F1
#define BTN_ROMBO     PORTC.F2

//=====================================================
long i;

//=====================================================
// PASO MOTOR X
//=====================================================
void PasoX(){
   X_STEP = 1;
   Delay_us(1500);
   X_STEP = 0;
   Delay_us(1500);
}

//=====================================================
// PASO MOTOR Y
//=====================================================
void PasoY(){
   Y_STEP = 1;
   Delay_us(1500);
   Y_STEP = 0;
   Delay_us(1500);
}

//=====================================================
// PASO XY
//=====================================================
void PasoXY(){
   X_STEP = 1;
   Y_STEP = 1;
   Delay_us(1500);
   X_STEP = 0;
   Y_STEP = 0;
   Delay_us(1500);
}

//=====================================================
// MOVER X
//=====================================================
void MoverX(long pasos, char dir){
   X_DIR = dir;
   for(i=0; i<pasos; i++){
      PasoX();
   }
}

//=====================================================
// MOVER Y
//=====================================================
void MoverY(long pasos, char dir){
   Y_DIR = dir;
   for(i=0; i<pasos; i++){
      PasoY();
   }
}

//=====================================================
// MOVER XY
//=====================================================
void MoverXY(long pasos, char dirX, char dirY){
   X_DIR = dirX;
   Y_DIR = dirY;
   for(i=0; i<pasos; i++){
      PasoXY();
   }
}

//=====================================================
// CUADRADO ~8cm
//=====================================================
void DibujarCuadrado(){
   Lcd_Cmd(_LCD_CLEAR);
   Lcd_Out(1,1,"DIBUJANDO");
   Lcd_Out(2,1,"CUADRADO");

   MoverX(2000,1);
   MoverY(2000,1);
   MoverX(2000,0);
   MoverY(2000,0);
}

//=====================================================
// TRIANGULO ~8cm
//=====================================================
void DibujarTriangulo(){
   Lcd_Cmd(_LCD_CLEAR);
   Lcd_Out(1,1,"DIBUJANDO");
   Lcd_Out(2,1,"TRIANGULO");


   MoverX(2000, 1);

   MoverXY(1000, 0, 1);

   MoverXY(1000, 0, 0);
}

//=====================================================
// ROMBO ~5cm
//=====================================================
void DibujarRombo(){
   Lcd_Cmd(_LCD_CLEAR);
   Lcd_Out(1,1,"DIBUJANDO");
   Lcd_Out(2,1,"ROMBO");

   MoverXY(1000,1,1);
   MoverXY(1000,1,0);
   MoverXY(1000,0,0);
   MoverXY(1000,0,1);
}

void main() {
   ADCON1 = 0x0F;
   CMCON  = 0x07;


   TRISA = 0x00;
   TRISD = 0x00;

   TRISC.F0 = 1;
   TRISC.F1 = 1;
   TRISC.F2 = 1;

   LATA = 0x00;
   LATD = 0x00;

   Lcd_Init();
   Lcd_Cmd(_LCD_CLEAR);
   Lcd_Cmd(_LCD_CURSOR_OFF);

   Lcd_Out(1,1," MINI CNC XY ");
   Lcd_Out(2,1," PIC18F4550 ");
   Delay_ms(2000);

   Lcd_Cmd(_LCD_CLEAR);
   Lcd_Out(1,1," SISTEMA OK ");

   while(1){
      //=================================
      // CUADRADO
      //=================================
      if(BTN_CUADRADO == 0){
         Delay_ms(200);
         DibujarCuadrado();
         while(BTN_CUADRADO == 0);
         Lcd_Cmd(_LCD_CLEAR);
         Lcd_Out(1,1," SISTEMA OK ");
      }

      //=================================
      // TRIANGULO
      //=================================
      if(BTN_TRIANGULO == 0){
         Delay_ms(200);
         DibujarTriangulo();
         while(BTN_TRIANGULO == 0);
         Lcd_Cmd(_LCD_CLEAR);
         Lcd_Out(1,1," SISTEMA OK ");
      }

      //=================================
      // ROMBO
      //=================================
      if(BTN_ROMBO == 0){
         Delay_ms(200);
         DibujarRombo();
         while(BTN_ROMBO == 0);
         Lcd_Cmd(_LCD_CLEAR);
         Lcd_Out(1,1," SISTEMA OK ");
      }
   }
}
