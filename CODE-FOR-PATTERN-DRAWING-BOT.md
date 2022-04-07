# CODE

### void setup() {
###   // put your setup code here, to run once:
### pinMode(5, OUTPUT);

### pinMode(7, OUTPUT);

### pinMode(8,INPUT);

### pinMode(9,INPUT);

### }

### void loop()
### {
###   int ir = digitalRead(8);

###   int ir1 = digitalRead(9);

###   if(ir1==0)

###   {
###       if(ir == 0)
###       {
###            Serial.println("Obstacle is present");

###             digitalWrite(5, HIGH);

###            digitalWrite(7, LOW);



###       }
###      else
###       {
###             Serial.println("Obstacle is Absent");

###             digitalWrite(5, LOW);


###            digitalWrite(7, HIGH);

###       }
###   }
###    else

###    {
###     digitalWrite(5, LOW);

  ###   digitalWrite(7, LOW);  
###  
###    }
###      
###   
### }



###  