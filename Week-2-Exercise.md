float x =2;
float y=2;
float speed= 3;
void setup() {
  size(1000, 600);
  ellipseMode(CORNERS);

}
void draw(){
  background(100);
  stroke(255, 127, 200);
  strokeWeight(20);
  ellipse(x,y,20,40);
  x=x+speed;
}