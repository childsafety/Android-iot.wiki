import java .util.Scanner ;
public class child satfety {
public static void main (String [] args){
Scanner input = new scanner (System.in);
String username;
String password ;
System .out println("Log in:");
    System.out.println("username: ");
    username = input.nextLine();

    System.out.println(" password: ");
    password = input.nextLine();

    users check = new users(username, password);

    if(check.auth()) 
        System.out.println("You are logged in");



}

}

public class users{
private string username ;
private string password;

public users (srting  user, string pass){
username =user;
password=pass;
}
public boolean auth (){
if ((username == accounts[0][0])&&(paasword==accounts[0][1]))
return true ;
else 
return false;
}
}

