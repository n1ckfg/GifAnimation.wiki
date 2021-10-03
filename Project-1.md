float x = 10;
float speed = 3;
float y =30;
float speed2 = 7;
int r=60;
int xdirect =3;
int ydirect =5;


void setup() {
  size(500, 600);
  ellipseMode(CENTER);
  x=width/3-1.5;
  y=height/4+2;
}


void draw() {
  background(100);
  stroke(255, 127, 200);
  strokeWeight(20);
  ellipse(x, y, 60,60);
  x=x+(speed*xdirect);
  if(x > width-r || x< r){
  speed*=-1;
  y=y+(speed2*ydirect);
  if(y > height-r   || y < r){
  speed2*=-1;
  
}

}
}