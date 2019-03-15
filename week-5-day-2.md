/home/root123/Downloads/Screenshot from 2019-03-15 09-42-44.png
  The above figure consist of proposed system. 
In our project we reduce the holdup,we tend to propose our plan of dominant the road divider for an additional lane as per would like with the assistance of iot.
1. As per the holdup ascertioned in our lifestyle through the time period cameras
2. we gather the info collected from the cameras and send them to cloud for analyzing the traffic.
3. In analysis half,the info are going to be analyzed mistreatment raspberry pi through image process 
4. After  analyzing the required action is performed whether or not to push/pop the divider.
5. To build the higher than aforesaid proposal we tend to need ton of funds and time

 code for push and pop of line devier

String inputString = "";       

boolean stringComplete = false;  



String incomingString ="";

int startIndex = 0;

int endIndex = 0;



int led1 = 13;



void setup() {

  

  Serial.begin(9600);





   pinMode(led1, OUTPUT);




   digitalWrite(led1, LOW);

 


  inputString.reserve(200);




  Serial.print("AT+CMGF=1\r");    

  delay(1000);



  //Serial.print("AT+CMGD=1,4\r"); 

  Serial.print("AT+CMGDA=\""); 

  Serial.println("DEL ALL\"");

  

  delay(1000);

  Serial.print("AT+CMGS=\"+918884325033\"\r");   



  delay(1000);

  Serial.print("Test SMS - It Started Working1..\r");  

  delay(1000);

  Serial.write(0x1A);

  delay(1000);



  Serial.print("AT+CNMI=2,2,0,0,0\r"); 

  delay(1000);



}



void loop() {

  

  if (stringComplete && inputString!="") {



    inputString.toLowerCase();



    if(inputString=="@push#")

    {

      digitalWrite(led1, HIGH); 

    }

    else if(inputString=="@pop#")

    {

      digitalWrite(led1, LOW); 

    }

   Serial.print("AT+CMGDA=\""); 

   Serial.println("DEL ALL\""); 

   delay(1000);


   inputString = "";

   stringComplete = false;

  }

}



void serialEvent() 
{
   if(stringComplete == false)
   { 
        incomingString = Serial.readString();
        if(incomingString!="")
        {
          startIndex = incomingString.indexOf("@");
          endIndex = incomingString.indexOf("#");
          if(startIndex>0 && endIndex>0)
          {
             inputString = incomingString.substring(startIndex,endIndex+1);
             stringComplete = true;
          }
        }
   }
}

