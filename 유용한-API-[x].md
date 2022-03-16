# - String 클래스
메서드|설명
---|---
String(char[] value)|주어진 문자열(value)을 갖는 String 인스턴스를 생성한다.
String(StringBuffer buf)|StringBuffer 인스턴스가 갖고 있는 문자열과 같은 내용의 String 인스턴스를 생성한다.
char charAt(int index)|지정된 위치(index)에 있는 문자를 알려준다.
int compareTo(String str)|문자열(str)과 사전순서로 비교한다. 같으면 0을 사전순으로 이전이면 음수를 이후면 양수를 반환한다.
String concat(String str)|문자열(str)을 귀에 덧붙인다.
boolean contains(CharSequence s)|지정된 문자열(s)이 포함되었는지 검사한다.
boolean endsWith(String suffix)|지정된 문자열(suffix)로 끝나는지 검사한다.
boolean equals(Object obj)|매개변수로 받은 문자열(obj)과 String 인스턴스의 문자열을 비교한다. obj가 String이 아니거나 문자열이 다르면 false를 반환한다.
boolean equalsIgnoreCase(String str)|문자열과 String 인스턴스의 문자열을 대소문자 구분없이 비교한다.
int indexOf(int ch)|주어진 문자(ch)가 문자열에 존재하는지 확인하여 위치(index)를 알려준다. 못 찾으면 -1을 반환한다.(index는 0부터 시작)
int indexOf(int ch, int pos)|주어진 문자(ch)가 문자열에 존재하는지 지정된 위치(pos)부터 확인하여 위치(index)를 알려준다. 못 찾으면 -1을 반환.
int indexOf(String str)|주어진 문자열이 존재하는지 확인하여 그 위치(index)를 알려준다. 없으면 -1을 반환한다.
int length()|문자열의 길이를 알려준다.
String replace(char old,char nw)|문자열 중의 문자(old)를 새로운 문자(nw)로 바꾼 문자열을 반환한다.
String replace(CharSequence old, CharSequence nw)|문자열 중의 문자열(old)을 새로운 문자열(nw)로 모두 바꾼 문자열을 반환한다.
String replaceAll(String regex, String replacement)|문자열 중에서 지정된 문자열(regex)과 일치하는 것을 새로운 문자열(replacement)로 모두 변경한다.
String replaceFirst(String regex, String replacement)|문자열 중에서 지정된 문자열(regex)과 일치하는 것 중, 첫 번째 것만 새로운 문자열(replacement)로 모두 변경한다.
String[] split(String regex)|문자열을 지정된 분리자(regex)로 나누어 문자열 배열에 담아 반환한다.
String[] split(String regex, int limit)|문자열을 지정된 분리자(regex)로 나누어 문자열배열에 담아 반환한다. 단, 문자열 전체를 지정된 수(limit)로 자른다.
Stirng substring(int begin)<br>String substring(int begin, int end)|주어진 시작위치(begin)부터 끝 위치(end) 범위에 포함된 문자열을 얻는다. 이 때, 시작위치의 문자는 범위에 포함되지만, 끝 위치의 문자는 포함되지 않는다.(begin<=x<end)
String toLowerCase()|모든 문자열을 소문자로 변환하여 반환한다.
String toUpperCase()|모든 문자열을 대문자로 변환하여 반환한다.
String toString()|String 인스턴스에 저장되어 있는 문자열을 반환한다.
String trim()|문자열의 왼쪽 끝과 오른쪽 끝에 있는 공백을 없앤 결과를 반환한다. 이 때 문자열 중간에 있는 공백은 제거되지 않는다.
static String valueOf(boolean b)<br>static String valueOf(char c)<br>static String valueOf(int i)<br>static String valueOf(long l)<br>static String valueOf(float f)<br>static String valueOf(double d)<br>static String valueOf(object o)|지정된 값을 문자열로 변환하여 반환한다. 참조변수의 경우, toString()을 호출한 결과를 반환한다.

<br><br><br>

# - StringBuffer/StringBuiler
메소드|설명
---|---
StringBuffer()|16문자를 담을 수 있는 버퍼를 가진 StringBuffer 인스턴스를 생성한다.
StringBuffer(int length)|지정된 개수의 문자를 담을 수 있는 버퍼를 가진 StringBuffer 인스턴스를 생성한다.
StringBuffer(String str)StringBuffer append(boolean b)<br>StringBuffer append(char c)<br>StringBuffer append(char[] str)<br>StringBuffer append(double d)<br>StringBuffer append(float f)<br>StringBuffer append(int i)<br>StringBuffer append(long l)<br>StringBuffer append(Object obj)<br>StringBuffer append(String str)|매개변수로 입력된 값을 문자열로 변환하여 StringBuffer 인스턴스가 저장하고 있는 문자열의 뒤에 덧붙인다.
int capacity()|StringBuffer 인스턴스의 버퍼크기를 알려준다. length()는 버퍼에 담긴 문자열의 길이를 알려준다.
char charAt(int index)|지정된 위치(index)에 있는 문자를 반환한다.
StringBuffer delete(int start, int end)|시작위치(start)부터 끝 위치(end) 사이에 있는 문자를 제거한다. 단, 끝 위치의 문자는 제외
StringBuffer deleteCharAt(int index)|지정된 위치(index)의 문자를 제거한다.
StringBuffer insert(int pos, boolean b)<br>StringBuffer insert(int pos, char c)<br>StringBuffer insert(int pos, char[] str)<br>StringBuffer insert(int pos, double d)<br>StringBuffer insert(int pos, float f)<br>StringBuffer insert(int pos, int i)<br>StringBuffer insert(int pos, long l)<br>StringBuffer insert(int pos, Object obj)<br>StringBuffer insert(int pos, String str)|두 번째 매개변수로 받은 값을 문자열로 변환하여 지정된 위치(pos)에 추가한다. pos는 0부터 시작
int length()|StringBuffer 인스턴스에 저장되어 있는 문자열의 길이를 반환
StringBuffer replace(int start, int end, String str)|지정된 범위(start~end)의 문자들을 주어진 문자열로 바꾼다. end위치의 문자는 범위에 포함 되지 않음.
StringBuffer reverse()|StringBuffer 인스턴스에 저장되어 있는 문자열의 순서를 거꾸로 나열한다.
void setCharAt(int index, char ch)|지정된 위치의 문자를 주어진 문자(ch)로 바꾼다.
void setLength(int newLength)|지정된 길이로 문자열의 길이를 변경한다. 길이를 늘리는 경우에 나머지 빈 공간을 널문자 '\u0000'로 채운다.
String toString()|StringBuffer 인스턴스의 문자열을 String으로 반환
String substring(int start)<br>String subString(int start, int end)|지정된 범위 내의 문자열을 String으로 뽑아서 반환한다. 시작위치(start)만 지정하면 시작위치부터 문자열 끝까지 뽑아서 반환한다.

<br><br><br>

# - StringTokenizer
메소드|설명
---|---
StringTokenizer(String str, String delim)|문자열(str)을 지정된 구분자(delim)로 나누는 StringTokenizer를 생성한다. (구분자는 토큰으로 간주되지 않는다.)
StringTokenizer(String str, String delim, boolean returnDelims)|문자열(str)을 지정된 구분자(delim)로 나누는 StringTokenizer를 생성한다. returnDelims의 값을 true로 하면 구분자도 토큰으로 간주된다.
int countTokens()|전체 토큰의 수를 반환한다.
boolean hasMoreTokens()|토큰이 남아있는지 알려준다.
String nextToken()|다음 토큰을 반환한다.