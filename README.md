import java.util.ArrayList;

class Student implements Cloneable{

    String name;
    int roll;
                Student(String n,int r){
        name=n;
        roll=r;
    }

    public Object clone() throws CloneNotSupportedException{
        return super.clone();
    }

    void display(){
        System.out.println(name+" "+roll);
    }
}

public class CloneDemo{

    public static void main(String[] args) throws Exception{
       Student s1=new Student("Arun",101);
        Student s2=(Student)s1.clone();
        System.out.println("Original Object");
        s1.display();
        System.out.println("Cloned Object");
        s2.display();
        ArrayList<String> names=new ArrayList<>();
        names.add("Arun");
        names.add("Divya");

        for(String n:names)
            System.out.println(n.toUpperCase());
    }
}

