

jugador personaje1;
jugador personaje2;
jugador personaje3;
jugador personaje4;
jugador personaje5;

jugador p1;
jugador p2;

int pantalla=0;

int jug=0;
boolean j1,j2;

void setup(){
  background(#A22929);
  size(800,600);
    stroke(#A22929);
    
      for(int i=0; i<300; i+=20)
      {
          rect(i,i,800-(i*2),600-(i*2));
      }
       pushMatrix();
       textSize(30);
       fill(#E3EA1A);
       text("STARMAN vs Las fuerzas del mal", 170, 250);
       popMatrix();
       text("Presione numero 1 para iniciar", 190,480);
       fill(#E3EA1A);
}




void draw(){
  if(pantalla == 0){
      if(keyPressed){
        if(key == '1'){
          pantalla = 1;
        }
      }
    }
    if(pantalla == 1){
      background(255);
      noStroke();
    
      //STARMAN
fill(255, 255, 255);
stroke(0, 0, 0);
rect(107.3, 76.8, 72, 74.1);
rect(92.6, 150.8, 31.5, 46.7);
rect(164, 150.8, 31, 46.7);
rect(92.6, 197.6, 31.5, 37.8);
rect(164, 197.6, 31, 33.6);
beginShape();
vertex(118.4, 49);
vertex(118.4, 76.8);
vertex(166.2, 76.8);
vertex(165.6, 49.3);
endShape(CLOSE);
rect(179.3, 76.8, 22.1, 24.2);
rect(201.3, 76.8, 20, 24.2);
rect(221.3, 76.8, 16.8, 24.2);
rect(221.3, 101, 16.8, 17.9);
beginShape();
vertex(124.1, 49);
vertex(142.3, 29);
vertex(157.7, 49);
endShape(CLOSE);
rect(84.2, 76.8, 23.1, 24.2);
rect(63.7, 76.8, 20.5, 24.2);
rect(44.3, 76.8, 19.4, 24.2);
rect(44.3, 101, 19.4, 17.9);
beginShape();
vertex(95.8, 235.4);
vertex(107.3, 259);
vertex(121, 235.4);
endShape(CLOSE);
beginShape();
vertex(169.8, 231.2);
vertex(179.5, 252.7);
vertex(190.3, 231.2);
endShape(CLOSE);
beginShape();
vertex(130.9, 41.5);
vertex(136, 45.7);
vertex(134.1, 38);
endShape(CLOSE);
beginShape();
vertex(149.2, 38);
vertex(146.2, 45.7);
vertex(152.2, 41.9);
endShape(CLOSE);
beginShape();
vertex(142.3, 91.9);
vertex(148.1, 103.8);
vertex(161.1, 105.6);
vertex(151.7, 114.8);
vertex(153.9, 127.8);
vertex(142.3, 121.7);
vertex(130.6, 127.8);
vertex(132.8, 114.8);
vertex(123.4, 105.6);
vertex(136.4, 103.8);
endShape(CLOSE);
beginShape();
vertex(179.5, 207.2);
vertex(182.6, 213.3);
vertex(189.4, 214.3);
vertex(184.5, 219.1);
vertex(185.6, 225.9);
vertex(179.5, 222.7);
vertex(173.5, 225.9);
vertex(174.6, 219.1);
vertex(169.7, 214.3);
vertex(176.5, 213.3);
endShape(CLOSE);
beginShape();
vertex(54, 80.9);
vertex(56.6, 86.2);
vertex(62.4, 87);
vertex(58.2, 91.1);
vertex(59.2, 96.8);
vertex(54, 94.1);
vertex(48.9, 96.8);
vertex(49.8, 91.1);
vertex(45.7, 87);
vertex(51.4, 86.2);
endShape(CLOSE);
beginShape();
vertex(229.7, 82.6);
vertex(231.8, 86.7);
vertex(236.4, 87.4);
vertex(233, 90.6);
vertex(233.8, 95.2);
vertex(229.7, 93);
vertex(225.6, 95.2);
vertex(226.4, 90.6);
vertex(223.1, 87.4);
vertex(227.6, 86.7);
endShape(CLOSE);
beginShape();
vertex(108.4, 207.2);
vertex(111.4, 213.3);
vertex(118.2, 214.3);
vertex(113.3, 219.1);
vertex(114.5, 225.9);
vertex(108.4, 222.7);
vertex(102.3, 225.9);
vertex(103.5, 219.1);
vertex(98.5, 214.3);
vertex(105.3, 213.3);
endShape(CLOSE);

//TRIANGULO MALVADO

translate(230,50);
noStroke();
fill(255, 255, 255);
stroke(0, 0, 0);
beginShape();
vertex(144, 18);
vertex(57.5, 185);
vertex(229, 185);
endShape(CLOSE);
beginShape();
vertex(129.5, 147);
vertex(138, 173.5);
vertex(153.5, 147);
endShape(CLOSE);
beginShape();
vertex(109.5, 95.2);
vertex(109.5, 127);
vertex(132, 118.5);
endShape(CLOSE);
beginShape();
vertex(175.5, 95.2);
vertex(153.5, 118);
vertex(175.5, 125.5);
endShape(CLOSE);
beginShape();
vertex(57.5, 185);
vertex(25.5, 185);
vertex(105, 232.5);
endShape(CLOSE);
beginShape();
vertex(229, 185);
vertex(258, 185);
vertex(196.5, 232.5);
endShape(CLOSE);

//ADAM
translate(280,0);
noStroke();
fill(255, 255, 255);
stroke(0, 0, 0);
beginShape();
vertex(73.5, 103);
vertex(115.5, 200);
vertex(148, 103);

endShape(CLOSE);
beginShape();
vertex(222, 105.5);
vertex(201.5, 196);
vertex(148, 103);

endShape(CLOSE);
beginShape();
vertex(36.5, 211);
vertex(73.5, 103);
vertex(90.3, 141.7);

endShape(CLOSE);
beginShape();
vertex(222, 105.5);
vertex(254.5, 203);
vertex(215.6, 133.5);

endShape(CLOSE);
beginShape();
vertex(36.5, 211);
vertex(63.4, 240);
vertex(69, 211);

endShape(CLOSE);
beginShape();
vertex(254.5, 203);
vertex(241, 236.5);
vertex(225.5, 211);

endShape(CLOSE);
ellipse(146, 65.5, 37.5, 37.5);
rect(126.3, 49.5, 11.8, 9);
beginShape();
vertex(162.8, 59.5);
vertex(160, 59.5);
bezierVertex(157.5, 59.5, 155.5, 57.5, 155.5, 55);
vertex(155.5, 55);
bezierVertex(155.5, 52.5, 157.5, 50.5, 160, 50.5);
vertex(162.8, 50.5);
bezierVertex(165.3, 50.5, 167.3, 52.5, 167.3, 55);
vertex(167.3, 55);
bezierVertex(167.3, 57.4, 165.3, 59.5, 162.8, 59.5);
endShape();
beginShape();
vertex(160.1, 74);
vertex(160.1, 74);
bezierVertex(157.6, 74, 155.6, 72, 155.6, 69.5);
vertex(155.6, 69.5);
bezierVertex(155.6, 67, 157.6, 65, 160.1, 65);
vertex(160.1, 65);
bezierVertex(162.6, 65, 164.6, 67, 164.6, 69.5);
vertex(164.6, 69.5);
bezierVertex(164.6, 71.9, 162.6, 74, 160.1, 74);
endShape();
fill(0);
noStroke();
beginShape();
vertex(160.5, 56.5);
bezierVertex(162.4, 56.5, 162.4, 53.5, 160.5, 53.5);
bezierVertex(158.6, 53.5, 158.6, 56.5, 160.5, 56.5);
vertex(160.5, 56.5);
endShape();
beginShape();
vertex(159.5, 71.5);
bezierVertex(161.4, 71.5, 161.4, 68.5, 159.5, 68.5);
bezierVertex(157.6, 68.5, 157.6, 71.5, 159.5, 71.5);
vertex(159.5, 71.5);
endShape();
beginShape();
vertex(132, 55);
bezierVertex(133.9, 55, 133.9, 52, 132, 52);
bezierVertex(130.1, 52, 130.1, 55, 132, 55);
vertex(132, 55);
endShape();
noFill();
stroke(0, 0, 0);
beginShape();
vertex(141.7, 78.5);
vertex(146, 49.5);
vertex(153, 78.5);

endShape(CLOSE);

//CIRCULOMALVADO

translate(50,50);
noStroke();
fill(255, 255, 255);
stroke(0, 0, 0);
ellipse(144.2, 141.7, 92.7, 92.7);
beginShape();
vertex(88.8, 125.7);
vertex(124.6, 141.7);
vertex(109.5, 87.1);
endShape(CLOSE);
beginShape();
vertex(162.2, 141.7);
vertex(174.8, 87.1);
vertex(196.8, 123.1);
endShape(CLOSE);
ellipse(146.8, 189.1, 50, 26);
ellipse(106.8, 121.2, 10, 10.5);
ellipse(178.7, 120.2, 9.4, 10.5);
ellipse(148.7, 192.1, 20.6, 8.3);




      if(keyPressed){
        if(key == '2'){
          pantalla = 2;
        }
      }
    }
    if(pantalla == 2){
      size(800,600);
background(#1E0C89);

//FONDO
noStroke();
fill(25, 0, 85);
stroke(0, 0, 0);
translate(250,150);
rect(-0.9, 0, 284.2, 283.5);
fill(0, 106, 39);
beginShape();
vertex(2.4, 283.5);
bezierVertex(2.4, 283.5, 41.6, 110.8, 55, 110.8);
bezierVertex(68.4, 110.8, 100, 283.5, 100, 283.5);
vertex(2.4, 283.5);
endShape();
beginShape();
vertex(110.5, 283.5);
bezierVertex(110.5, 283.5, 131.7, 110.8, 145.9, 110.8);
bezierVertex(160.1, 110.8, 193.3, 283.5, 193.3, 283.5);
vertex(110.5, 283.5);
endShape();
beginShape();
vertex(200.5, 283.5);
bezierVertex(200.5, 283.5, 218.7, 110.8, 235.9, 110.8);
bezierVertex(253.1, 110.8, 283.3, 283.5, 283.3, 283.5);
vertex(200.5, 283.5);
endShape();
fill(255, 249, 85);
noStroke();
beginShape();
vertex(25.9, 21.2);
vertex(20.5, 21.2);
vertex(17.5, 25.5);
vertex(15.9, 20.5);
vertex(10.8, 18.9);
vertex(15.1, 15.8);
vertex(15, 10.5);
vertex(19.3, 13.6);
vertex(24.3, 11.9);
vertex(22.6, 16.9);
endShape(CLOSE);
beginShape();
vertex(89.6, 72);
vertex(84.2, 72);
vertex(81.1, 76.4);
vertex(79.5, 71.2);
vertex(74.3, 69.7);
vertex(78.7, 66.5);
vertex(78.6, 61.1);
vertex(82.9, 64.3);
vertex(88, 62.6);
vertex(86.3, 67.7);

endShape(CLOSE);
beginShape();
vertex(190.2, 25);
vertex(184.8, 25);
vertex(181.7, 29.4);
vertex(180.1, 24.3);
vertex(174.9, 22.7);
vertex(179.3, 19.6);
vertex(179.2, 14.2);
vertex(183.5, 17.4);
vertex(188.6, 15.6);
vertex(186.9, 20.7);
endShape(CLOSE);
beginShape();
vertex(258.9, 87.2);
vertex(253.4, 87.2);
vertex(250.3, 91.7);
vertex(248.6, 86.5);
vertex(243.4, 84.9);
vertex(247.8, 81.7);
vertex(247.7, 76.2);
vertex(252.1, 79.5);
vertex(257.3, 77.7);
vertex(255.6, 82.9);
endShape(CLOSE);
beginShape();
vertex(118.2, 25);
vertex(112.8, 25);
vertex(109.7, 29.4);
vertex(108.1, 24.3);
vertex(102.9, 22.7);
vertex(107.3, 19.6);
vertex(107.2, 14.2);
vertex(111.5, 17.4);
vertex(116.6, 15.6);
vertex(114.9, 20.7);
endShape(CLOSE);
beginShape();
vertex(190.2, 87.2);
vertex(184.8, 87.2);
vertex(181.7, 91.6);
vertex(180.1, 86.5);
vertex(174.9, 84.9);
vertex(179.3, 81.7);
vertex(179.2, 76.3);
vertex(183.5, 79.5);
vertex(188.6, 77.8);
vertex(186.9, 82.9);
endShape(CLOSE);
beginShape();
vertex(26, 106.3);
vertex(20.6, 106.3);
vertex(17.5, 110.7);
vertex(15.8, 105.6);
vertex(10.7, 104);
vertex(15, 100.9);
vertex(14.9, 95.5);
vertex(19.3, 98.7);
vertex(24.4, 96.9);
vertex(22.7, 102);
endShape(CLOSE);
beginShape();
vertex(269.1, 17.4);
vertex(263.7, 17.4);
vertex(260.6, 21.8);
vertex(259, 16.7);
vertex(253.8, 15.1);
vertex(258.2, 12);
vertex(258.1, 6.6);
vertex(262.4, 9.8);
vertex(267.5, 8);
vertex(265.8, 13.1);
endShape(CLOSE);
      
      if(keyPressed){
        if(key == '3'){
          pantalla = 3;
        }
      }
    }
    if(pantalla == 3){
      background(0,0,255);
      if(keyPressed){
        if(key == ENTER){
          pantalla = 0;
        }
      }
    }
}

class jugador{
  int x;
  int y;
  int ataque;
  int vida;
  
  jugador(int x_, int y_, int ataque_, int vida_){
    x = x_;
    y = y_;
    ataque = ataque_;
    vida = vida_;
  }
  jugador(){
  }
  
  void display(){
    
  }
  
  void pelea(){
  }
  
}
