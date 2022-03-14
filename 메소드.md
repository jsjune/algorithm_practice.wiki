# - Math.max()
- static int max(int a , int b)
- static double max(double a , double b)
- static float max(float a , float b)
- static long max(long a , long b)
- max() 함수는 두 인자 값 중 큰 값을 리턴하는 함수이다.

<br><br><br>

# - Math.min()
- static int min(int a , int b)
- static double min(double a , double b)
- static float min(float a , float b)
- static long min(long a , long b)
- min() 함수는 두 인자 값 중 작은 값을 리턴하는 함수이다.

<br><br><br>

# - 정규식 전방탐색
- (?=) : 전방탐색, 찾고자 하는 표현식 뒤에 전방탐색 표현식을 넣으며 (?=와 )사이에 표현식을 넣는다. 전방탐색 표현식을 통해 문자가 존재하고, 그 앞에 찾고자 하는 문자가 존재할 때 일치한다. 특정 문자가 포함된 문자를 찾고 싶지만 결과에 포함하고 싶지 않을 때 사용한다.
- (?<=) : 후방탐색, 후방탐색 표현식 (?<=와 )사이에 표현식을 넣고, 찾고자 하는 표현식을 작성한다. 후방탐색 표현식을 통해 문자가 존재하고, 그 뒤에 찾고자 하는 문자가 존재할 때 일치한다. 전방탐색과 유사
- (?!) : 부정형 전방탐색. 전방탐색과 반대로, 부정형 전방탐색 내의 표현식이 일치하고, 찾고자 하는 문자가 존재할 때 일치한다.
- (?<!) : 부정형 후방탐색. 후방탐새과 반대로, 부정형 후방탐색 내의 표현식이 일치하지 않고, 찾고자 하는 문자가 존재할 때 일치한다.

<br><br><br>

# - replace (객체.replace())
- String replace(char oldChar, char newChar)
   - 문자열내에 있는 모든 oldChar를 newChar로 바꾼 문자열을 반환합니다.
- String replace(CharSequence target, CharSequence replacement)
   - 문자열내에 있는 모든 target 문자열을 replacement문자열로 바꾼 문자열을 반환합니다.
- String replaceAll(String regex, String replacement)
   - 문자열내에 있는 정규식 regex와 매치되는 모든 문자열을 replacement문자열로 바꾼 문자열을 반환합니다.
- String replaceFirst(String regex, String replacement)
   - 문자열내에 있는 정규식 regex와 매치되는 첫번째 문자열을 replacement 문자열로 바꾼 문자열을 반환합니다.
<br><br>
- **regex**는 정규 표현식이다.
- **String Class**
   - JAVA에서 String 객체내 보관하는 문자열은 유니코드로 변형하여 보관하므로 HTML과 같이 마크업 문자를 입력하고 출력할 때 문제가 발생한다. 따라서 String 객체에 입력되는 문자열은 마크업 문자를 입력하여 사용할 수 없는 문자열이란 의미로 변경금지 문자
- **CharSequence**
   - CharSequence 객체내 보관하는 문자열은 같은 String 클래스와 같은 유니코드라 하더라도 마크업 문자를 사용하여 변형과 가공이 가능한 문자열이란 의미로 스타일 문자 또는 연속되는 문자

<br><br><br>

# - substring (객체.substring())
- String subString(int beginIndex, int endIndex)
- 특정 위치부터 특정 위치까지 문자열 파싱하는 법

<br><br><br>

# - equals() vs "=="
- equals() : 데이터 값 비교
- == : 주소값 비교
- 리터럴을 사용해서 String을 생성하면 String Constant Pool 영역에 존재하고
- new 연산자를 통해 String을 생성하면 Heap영역에 존재하게 된다.
```
String A = "JAVA"; // 리터럴(literal)
String B = "JAVA";
String C = new String("JAVA"); // new 연산자
String D = new String("JAVA");
```

<br><br><br>

# - contains vs matches

<br><br><br>

# - Scanner/BufferedReader

<br><br><br>

# - StringBuffer/StringBuilder

<br><br><br>

# - StringTokenizer/split

<br><br><br>