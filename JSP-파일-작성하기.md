![](https://github.com/irrationnelle/JSPworkspace/wiki/img/161014/m12.png)

 **Project Explorer - WebContent - 우클릭 - New - JSP File**

 JSP 파일의 이름을 적당히 쓰고 **Finish**

 그리고 아래와 같이 코드를 작성한다.


	<%@ page language="java" contentType="text/html; charset=EUC-KR"
	    pageEncoding="EUC-KR"%>
	<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
	<html>
	<head>
	<meta http-equiv="Content-Type" content="text/html; charset=EUC-KR">
	<title>Insert title here</title>
	</head>
	<body>
		<%
			Date now = new Date();
		%>
		
		이클립스에서 작성한 첫번째 jsp 파일<br>
		현재 시각: <%=now %><br>
	</body>
	</html>

![](https://github.com/irrationnelle/JSPworkspace/wiki/img/161014/m13.png)

  코드를 작성하면 위의 이미지처럼 Date 클래스 부분에 빨간줄이 그어진다. 

  Date 클래스를 사용하려면 Date 클래스 정보가 있는 자바 라이브러리를 import 해줘야 한다는 의미이다.

  하지만 기존에 자바에서 import 하듯 단축키 Ctrl + Shift + O 를 눌러줘도 자동 import가 되지 않는다.

  이 때, **Date 클래스의 type 선언 부분에 커서를 위치 시킨 뒤 Ctrl + Space키를 누르면** import가 가능하도록 여러 선택지가 뜬다.

![](https://github.com/irrationnelle/JSPworkspace/wiki/img/161014/m14.png)

  여기서 **java.util** 을 선택해주면 된다.

![](https://github.com/irrationnelle/JSPworkspace/wiki/img/161014/m15.png)

 import가 완료되면 제일 상단에 자바 라이브러리를 임포트 했음을 나타내는 코드가 JSP 형식으로 나타난다.