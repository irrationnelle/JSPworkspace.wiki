![](https://github.com/irrationnelle/JSPworkspace/wiki/img/161016/a03.png)

Project Explorer에서 작업중인 프로젝트를 우클릭 - Java Resources 에 servlet 패키지를 만들고

패키지 내부에 TestServlet 클래스를 만든다.

해당 클래스에는 다음과 같이 코드를 작성한다.


	package servlet;
	
	import java.io.IOException;
	import java.io.PrintWriter;
	import java.util.Date;
	
	import javax.servlet.ServletException;
	import javax.servlet.http.HttpServlet;
	import javax.servlet.http.HttpServletRequest;
	import javax.servlet.http.HttpServletResponse;
	
	// Annotation을 아래와 같이 추가하는 것은 신식 방법이며 Annotation이나 구식 방법 중 한가지만 해야함
	//@WebServlet(urlPatterns = "/test02")
	public class TestServlet extends HttpServlet {
		@Override
		protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
			response.setCharacterEncoding("UTF-8");
			response.setContentType("text/html; charset=UTF-8"); 
			
			PrintWriter writer = response.getWriter();
			
			writer.println("<html>");
			writer.println("<head>");
			
			writer.println("<title> 자바로 만든 서블릿</title>");
			
			writer.println("</head>");
			
			writer.println("<body>");
			writer.println("이 화면은 자바로 작성된 서블릿이 만들어준");
			writer.println("html 문서입니다. <br>");
			writer.println("현재 시각:" + new Date());
			writer.println("</body>");
			
			writer.println("</html>");
			
		}
	}

코드를 작성 후 해당 프로젝트의 WebContent - WEB-INF 에서 web.xml 파일을 다음처럼 수정한다.

![](https://github.com/irrationnelle/JSPworkspace/wiki/img/161016/a02.png)


	<?xml version="1.0" encoding="UTF-8"?>
	<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://java.sun.com/xml/ns/javaee" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd" id="WebApp_ID" version="3.0">
	  <display-name>Day02</display-name>
	  <welcome-file-list>
	    <welcome-file>index.html</welcome-file>
	    <welcome-file>index.htm</welcome-file>
	    <welcome-file>index.jsp</welcome-file>
	    <welcome-file>default.html</welcome-file>
	    <welcome-file>default.htm</welcome-file>
	    <welcome-file>default.jsp</welcome-file>
	  </welcome-file-list>
	  
	  <!-- servlet-name은 변수 이름처럼 마음대로 지어줘도 되고 -->
	  <!-- servlet-class는 java파일로 작성한 클래스의 풀 패키지 이름이어야 함 -->
	  
	  <servlet>
	  	<!-- testServlet이라는 객체를 만든다. -->
	  	<servlet-name>testServlet</servlet-name>
	  	<servlet-class>servlet.TestServlet</servlet-class>
	  </servlet>
	  
	  <!-- servlet이 하는 행동을 하나하나 지정해주는 과정 -->
	  <servlet-mapping>
	  	<!-- 이 때 servlet-name은 위에 servlet에서 지정한 이름으로 해준다. -->
	  	<servlet-name>testServlet</servlet-name>
	  	<!-- 브라우저가 보내는 요청(Request) 중 /test02로 오는 요청은 testServlet에게 보내겠다는 의미 -->
	  	<url-pattern>/test02</url-pattern>
	  	<!-- 참고로 위의 방식은 구식 방법 -->
	  </servlet-mapping>
	  
	</web-app>

기존 JSP 파일이 서블릿 객체를 자동으로 생성하고 브라우저의 요청을 받으면 어떤 서블릿을 호출할지 알아서 결정한다면,

이런 순수 Java 클래스는 web.xml에 추가적인 코드를 작성하여 서블릿 객체를 수동으로 생성하고, 브라우저의 요청을 받을 경우

어떤 서블릿을 호출할지 작성자가 직접 지정해주어야 한다.