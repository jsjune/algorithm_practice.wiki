# - java.lang 패키지(Object)
- java.lang 패키지는 자바에서 가장 기본적인 동작을 수행하는 클래스들의 집합이다.
- 자바에서는 java.lang 패키지의 클래스들은 import문을 사용하지 않아도 클래스 이름만으로 바로 사용할 수 있도록 하고 있다.

<br><br>

### - java.lang.Object클래스
- java.lang 패키지 중에서도 가장 많이 사용되는 클래스는 바로 Object 클래스이다.
- Object 클래스는 모든 자바 클래스의 최고 조상 클래스가 된다.
- 따라서 자바의 모든 클래스는 Object 클래스의 모든 메소드를 바로 사용할 수 있다.

<br><br>

### - toString()
- toString() 메소드는 해당 인스턴스에 대한 정보를 문자열로 반환한다.
- 이때 반환되는 문자열은 클래스 이름과 함께 구분자로 '@'가 사용되며, 그 뒤로 16진수 해시 코드(hash code)가 추가된다.
- 16진수 해시 코드 값은 인스턴스의 주소를 가리키는 값으로, 인스턴스마다 모두 다르게 반환된다.

```
package algorithmn;
class Car{ }
public class Test {
    public static void main(String[] args) {
        Car car1 = new Car();
        Car car2 = new Car();
        System.out.println(car1.toString());
        System.out.println(car2.toString());
    }
}
```
```
> algorithmn.Car@3f3afe78
> algorithmn.Car@7f63425a
```

### - equals()
- equals() 메소드는 해당 인스턴스를 매개변수로 전달받는 참조 변수와 비교하여, 그 결과를 반환한다.
- 이때 참조 변수가 가리키는 값을 비교하므로, 서로 다른 두 객체는 언제나 false를 반환하게 된다.
```
package algorithmn;
class Car{ }
public class Test {
    public static void main(String[] args) {
        Car car1 = new Car();
        Car car2 = new Car();
        System.out.println(car1.equals(car2));
        car1=car2;
        System.out.println(car1.equals(car2));
    }
}
```
```
> false
> true
```

<br><br>

### - clone()
- clone() 메소드는 해당 인스턴스를 복제하여, 새로운 인스턴스를 생성해 반환한다.
- 하지만 Object 클래스의 clone() 메소드는 단지 필드의 값만을 복사하므로, 필드의 값이 배열이나 인스턴스면 제대로 복제할 수 없다.
- 따라서 이러한 경우에는 해당 클래스에서 clone() 메소드를 오버라딩하여, 복제가 제대로 이루어지도록 재정의해야 한다.
```
package algorithmn;

import java.util.ArrayList;

class Car implements Cloneable{
    private String modelName; // modelName 선언
    private ArrayList<String> owners = new ArrayList<String>(); // Arraylist 'owners' 선언

    public String getModelName(){return this.modelName;} // modelName의 값을 반환함
    public void setModelName(String modelName){this.modelName=modelName;} // modelName의 값을 설정함

    public ArrayList getOwners(){return this.owners;} // owners의 값을 반환함
    public void setOwners(String ownerName){this.owners.add(ownerName);} // owners의 값을 추가함

    public Object clone(){
        try {
            Car clonedCar = (Car)super.clone();
//            clonedCar.owners=(ArrayList)owners.clone();
            return clonedCar;
        } catch (CloneNotSupportedException ex) {
            ex.printStackTrace();
            return null;
        }
    }
}
public class Test {
    public static void main(String[] args) {
        Car car1 = new Car();
        car1.setModelName("아반떼");
        car1.setOwners("홍길동");
        System.out.println("Car1 : " + car1.getModelName() + ", " + car1.getOwners() + "\n");

        Car car2 = (Car)car1.clone();
        car2.setOwners("이순신");
        System.out.println("Car1 : " + car1.getModelName() + ", " + car1.getOwners());
        System.out.println("Car2 : " + car2.getModelName() + ", " + car2.getOwners());
    }
}
```
```
Car1 : 아반떼, [홍길동]

Car1 : 아반떼, [홍길동, 이순신]
Car2 : 아반떼, [홍길동, 이순신]
```
```
- 주석 지우면 -
Car1 : 아반떼, [홍길동]

Car1 : 아반떼, [홍길동]
Car2 : 아반떼, [홍길동, 이순신]
```
- 정확한 복제를 위해서는 위처럼 배열이나 인스턴스인 필드에 대해서는 별도로 clone()메소드를 구현하여 호출해야 한다.

<br><br>

### - Object 메소드
메소드|설명
---|---
Protected Object clone()|해당 객체의 복제본을 생성하여 반환함
boolean equals(Object obj)|해당 객체와 전달받은 객체가 같은지 여부를 반환함
Protected void finalize()|해당 객체를 더는 아무도 참조하지 않아 가비지 컬렉터가 객체의 리소스를 정리하기 위해 호출함.
Class<T> get Class()|해당 객체의 클래스 타입을 반환함.
int hashCode()|해당 객체의 해시 코드값을 반환함
void notify()|해당 객체의 대기(wait)하고 있는 하나의 스레드를 다시 실행할 때 호출함.
void notifyAll()|해당 객체의 대기(wait)하고 있는 모든 스레드를 다시 실행할 때 호출함.
String toString()|해당 객체의 정보를 문자열로 반환함.
void wait()|해당 객체의 다른 스레드가 notify()나 notifyAll() 메소드를 실행할때까지 현재 스레드를 일시적으로 대기(wait)시킬때 호출함.
void wait(long timeout)|해당 객체의 다른 스레드가 notify()나 notifyAll() 메소드를 실행하거나 전달받은 시간이 지날 때까지 현재 스레드를 일시적으로 대기(wait)시킬 때 호출함.
void wait(long timeout, int nanous)|해당 객체의 다른 스레드가 notify()나 notifyAll() 메소드를 실행하거나 전달받은 시간이 지나거나 다른 스레드가 현재 스레드를 인터럽트(interrrupt) 할 때까지 현재 스레드를 일시적으로 대기(wait)시킬 때 호출함.