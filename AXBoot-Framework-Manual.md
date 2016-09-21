# 1장 - 서론

##1.1 웹 애플리케이션 개요
- 웹애플리케이션은 인터넷을 통해 웹 브라우저에서 이용할 수 있는 응용소프트웨어의 한 종류입니다. 애플리케이션 클라이언트로 웹 브라우저를 사용하기 때문에, 접근성이 뛰어나며 유지 관리하기가 매우 편리하다는 장점이 있습니다.

---

## 1.2 웹 애플리케이션 개발 기술 스택
- 웹 애플리케이션은 크게 클라이언트와 서버영역으로 나뉩니다. 클라이언트영역은 서버에서 수신한 데이터를 화면에 표시하고, 사용자 인터페이스를 담당하는 영역으로 HTML, CSS, JavaScript, Flash, Active-X 등의 기술이 사용됩니다. 서버영역은 클라이언트에 표시할 데이터를 여려가지 형태의 컨텐트 타입에 따라 제공합니다. 이는 동적 웹 컨텐츠 기술(ASP, ASP.NET, CGI, PHP, JSP, Python, Ruby on Rails 등과 여러가지 프로그래밍 언어를 사용하여 구현할 수 있으며 만들어진 데이터가 클라이언트에 전송되기 위해서는 Apache, Nginx 와 같은 웹 서버가 사용됩니다.

    - 클라이언트
        - User Interaction (User Interface)
        - Drawing & Animating Web Content
    - 서버
        - Web Server
        - Dynamic Web Content
---
## 1.3 웹 애플리케이션 역사와 AXBoot
- 인터넷과 CGI
1950년, 컴퓨터의 개발과 더불어 시작된 인터넷의 역사는 컴퓨터 간 점대점 연결에서 발전하여 패킷교환으로 확장되었고, 군사목적으로 사용되었던 아파넷을 말미암아 인터네트워크킹을 위한 프로토콜이 개발되었습니다. 이로인해 서로 떨어진 여러개의 망들이 하나의 네트워크로 결합될 수 있었으며(인터넷), 인터넷 망에서 더 효율적인 데이터(컨텐츠) 생성/전달을 위한 수단이 필요했습니다.
1989년 팀 버너스리 주도하에 하이퍼텍스트(HyperText)기반의 마크업 언어인 HTML(HyperText Markup Language)가 개발되었고, 이를 전송하기 위한 프로토콜로 HTTP(HyperText Transfer Protocol)이 탄생하자, 팀 버너스리는 월드와이드웹(WorldWideWeb)이라 불리는 최초의 웹 브라우저를 발표했습니다. 이후 보다 많은 데이터를 효율적으로 관리할 수 있으면서 다양한 검색을 지원하기 위한 방법을 찾게되었고, 그 결과로 웹과 데이터베이스를 연동하기 시작했습니다. 이를 위해 웹 서버상에서 데이터베이스를 비롯한 여러 사용자 프로그램을 동작시키기 위한 방법이 필요했는데, 이것이 바로 CGI(Common Gateway Interface)입니다. CGI는 프로그램의 입력과 출력을 웹과 연동해주는 기술로 초기에는 Perl, C와 같은 언어가 주로 사용되었습니다.

- 자바와 스프링
1996년, 처음에는 가전 제품을 위해 만들어진 자바가, 애플릿(웹 브라우저내에서 구동되는 또 하나의 애플리케이션으로, 서버에서 파일을 받아 브라우저에서 실행 됨) 스펙을 포함하면서 정적 페이지만 제공하던 기존 웹을 동적으로 변화시켰다. 이로인해 많은 개발자들이 자바에 관심을 갖기 시작했고, 이를 지켜본 썬마이크로 시스템즈는 1998년 12월, 기존 CGI가 가지던 성능적인 약점, 메모리 문제, 단일 인스턴스로 인한 병목등을 해결한 자바 서블릿을 JDK 1.2에 출시하며 메인프레임 기반이던 기업 전반의 시스템 구조를 유닉스 기반의 오픈환경으로 변화시키는데 많은 기여를 했다. 이로인해 자바는 엔터프라이즈 영역의 메인 언어로 부상했고, 지금까지도 수많은 기업의 웹 애플리케이션 개발에 사용되고 있다.
엔터프라이즈급 애플리케이션 개발에는 수많은 비즈니스로직뿐 아니라, 데이터베이스 처리, 트랜잭션처리 등 여러 애플리케이션들간의 상호작용이 필요하고 플랫폼과 제품간의 이동성을 실현하기 위해 비즈니스로직과 시스템 서비스를 이용하는 로직을 분리해야 했다. 이러한 요구사항을 충족시키기 위해 썬마이크로시스템즈는 EJB(Enterprise JavaBeans)라는 스펙을 J2EE (Java Enterprise Edition)에 포함했고, 수많은 엔터프라이즈 애플리케이션들이 EJB를 기반으로 개발되었다. 하지만 EJB가 훌륭한 스펙임에도 불구하고 실전에는 구현 난이도가 높고, 생산성, 성능, 유지보수, 테스트등 모든 면에서 많은 문제를 안고 있었다. 
당시 EJB를 기반으로 여러 엔터프라이즈 애플리케이션 개발에 참여했던 개발자 로드 존슨(Rod Johnson)은 J2EE와 EJB 문제점을 지적하며 J2EE없는 엔터프라이즈 애플리케이션 개발을 방법론을 본인의 저서인 Expert One-on-One J2EE Design and Development 에서 소개했다. 이 책에서 선보인 코드를 기반으로 시작된 스프링 프레임워크는 자바 기반의 웹 애플리케이션 패러다임을 바꾸어 놓았다. J2EE 없이도 간결하고, 빠르고, 유연한 애플리케이션 개발이 가능케 한 스프링은 전 세계 자바 개발자들의 주목을 받으며 현재까지도 자바 기술의 중심에서 핵심 프레임워크로 성장하고 있다.
2009년부터 대한민국 정부 또한 공공부문 정보사사업시에 스프링 프레임워크를 기반으로 만들어진 전자정보 표준 프레임워크를 표준 프레임워크로 사용하도록 하고 있으며, 2장에서 소개할 AXBoot 또한 스프링 프레임워크를 기반으로 만들어진 프레임워크 이다. 따라서 대한민국에서 웹 애플리케이션 개발은 자바와 스프링 프레임워크가 de facto(사실상 표준)로 이미 자리잡았으며 전 세계적으로도 스프링 프레임워크를 다양한 국가와 기업에서 사용하고 있기때문에, AXBoot를 통해 스프링 프레임워크에 대한 경험을 넓히고, 웹 애플리케이션 개발의 다양성을 경험해보기 바란다.

---
# 2장 - AXBoot 소개

## 2.1 AXBoot 탄생 배경
- 앞서 1장에서 이야기한것처럼, 웹 애플리케이션 개발에는 다양한 기술이 사용됩니다. 최근에는 더 급격한 속도로 웹 기술이 발전되고 있으며, 아름답고 편리한 UI/UX를 위한 프런트엔드 기술과, 대용량 데이터, 분산처리를 효율적으로 하기위한 백엔드 기술들이 더욱 중요시되고 있고, 각 기술들은 점점 세분화되어 전문성을 요구하고 있습니다. 

---

- 그림1) 프런트엔드 스펙트럼
![spectrum.png](quiver-image-url/3294546972B83DFE881C853B483E6654.png)
출처 : https://www.frontendhandbook.com

---

- 그림2) 프런트엔드 기술 트렌드
![front-end-skills.png](quiver-image-url/AFD4014AAED1F0B167C8430973368CFF.png)
출처 : https://www.frontendhandbook.com

---

- 그림3) 백엔드 영역 프레임워크 점유율
![report-screen-min.png](quiver-image-url/48E65A5F9D62235452EDF4FECA47C296.png)
출처 : https://zeroturnaround.com/


---

- 그림4) JVM 기반 언어 점유율
![TnT-2016-podium-jvm-languages-v1.jpg](quiver-image-url/4986752B3DAE5A4DC47A3F812CC0FC99.jpg)
출처 : https://zeroturnaround.com/
</그림4>

---

- 그림5) 백엔드 기술 도구
![Screen Shot 2016-09-18 at 3.50.40 PM.png](quiver-image-url/2C9D46174B758B88F24C9A4FBC83D010.png)
출처 : https://zeroturnaround.com/

이처럼 현대의 웹 애플리케이션은 수가지~수십가지의 기술들과 도구를 조합하여 개발하게 되며, 개발이 완료된 애플리케이션을 배포하여 운영 할 때에는 더 많은 기술과 도구가 필요합니다. 

더 많은 개발자들이 뛰어난 UI와 안정성을 가진 웹 애플리케이션 개발을 할 수 있도록 지원하고, 대한민국 산업 전반에 웹 애플리케이션 생태계를 바꾸어보고자 AXBoot팀은 수십년간 웹 애플리케이션을 개발하면서 얻게된 노하우와 수십가지의 오픈소스, 자체개발한 Web UI Framework를 하나로 묶어 풀 스택 웹 애플리케이션 프레임워크를 AXBoot 라는 이름으로 개발하여 오픈소스로 공개하게 되었습니다.
AXBoot를 사용하면 Java, Spring, HTML5 기반의 웹 애플리케이션을 빠르고 쉽게 개발할 수 있으며, 확장성과 유지보수성, 안정성이 뛰어난 웹 애플리케이션을 운영할 수 있습니다.

---
# 3장 - AXBoot 강점 및 장점

- AXBoot는 자체개발한 UI Framework와 스프링 프레임워크, 수십개의 오픈소스 컴포넌트들로 이루어진 풀 스택 웹 애플리케이션 개발 프레임워크 입니다. 또한 사용자관리, 시스템 메뉴, 권한 관리, 세션관리 등의 이미 구현된 어드민 팩을 기반으로 즉시 사용가능한 관리 시스템(어드민)을 개발할 수 있습니다. 또한 HTML5, CSS3, JavaScript, Java8, Spring Framework, Maven 등의 표준화된 기술과 널리 사용되는 오픈소스를 기반으로 개발하였기 때문에 기존 웹 애플리케이션 개발자들에게 친숙하고 편리한 프레임워크로 느껴집니다.

- 운영시 발생하는 여러가지 에러들을 사용자 정보와 파라미터, 로그들과 함께 추적하고, 실시간으로 알람을 제공하는 AXBoot 로깅 시스템이 내장되어 있어, 중(소) 규모의 애플리케이션 운영시에는 별도의 로그 수집, 관리, 모니터링 시스템 없이도 안정적인 시스템 운영이 가능합니다.

- Dialog, Toast, Modal, Calendar, Picker, Formatter, Menu, Selector, Combobox, Grid 등 10여가지의 웹 컴포넌트를 제공하고 있으며 해당 컴포넌트들은 CSS를 통해 일관된 룩앤필(Look&Feel) 제어가 가능합니다.

- 자바 기반의 웹 애플리케이션 개발자들이 익숙한 JSP를 템플릿 엔진으로 사용했고, UI 컴포넌트들을 JSP 내에서 쉽고 편리하게 사용할 수 있는 JSTL 확장 태그를 제공합니다.

- Multiline SQL, SQL Mapper, ORM 등 다양한 방식으로 데이터를 영속화 할 수 있으며, 기존 생성된 테이블에 대해서는 Reverse Engineering을 통해 해당 테이블에 CRUD를 위한 Controller, Service, Entity, Repository를 자동으로 생성해주는 Schema Exporter 기능을 제공합니다.

---
# 4장 - AXBoot 동작 환경
![env.jpg](quiver-image-url/DD33823FBF7DACE5BA716AA0BC475698.jpg)

- Browser
    - Internet Explorer : 9 버전 이상
    - Google Chrome : 32.0.1700 이상
    - Opera : Opera 2014 이상
    - Safari : Safari 7 이상
    - Firefox : 32.0 버전 이상

- Web Server
    - 웹 서버는 AXBoot로 개발한 애플리케이션을 운영시에 부가적으로 필요한 Proxy, Load Balancer의 역할로 버전에 대한 제한이 없습니다.
    
- Web Application Server
    - Servlet 3.0 스펙을 준수하는 WAS라면 사용가능합니다.
    - Tomcat 7.x 이상
    - JBoss EAP 7 이상
    - Wildfly 8 이상
    - WebLogic 12c 이상
    - WebSphere 8 이상
    - JEUS 7 이상

- Database
    - 데이터베이스에 대한 별도의 제한은 없습니다. 기본적으로 H2 데이터베이스를 내장하고 있으며, 개발 및 테스트 용도로 H2를 사용할 수 있습니다. 구현하고자 하는 시스템에 맞는 데이터베이스 종류 및 버전을 사용하면 됩니다.

- Java
     JDK 1.8.0 이상


# 5장 - AXBoot 설치 및 실행

## 5.1 준비
- 자바
    - http://www.oracle.com/technetwork/java/javase/downloads/index.html에 방문하여 Oracle JDK 1.8.0 이상을 설치합니다.

- Tomcat
    - http://tomcat.apache.org 에 방문하여 Tomcat 7.0 버전 이상을 설치합니다.

- Eclipse
    - IDE로 Eclipse를 사용할 경우, http://www.eclipse.org에 방문하여 Luna 이상의 버전(최신버전 권장)을 설치합니다.

- STS(Spring Tool Suite)
    - IDE로 STS를 사용할 경우 https://spring.io/tools에 방문하여 3.7.0 이상 (최신버전 권장)을 설치합니다.

- IntelliJ
    - IDE로 IntelliJ를 사용할 경우 12버전 이상의 Ultimate 버전 (최신버전 권장)을 설치합니다.

- Lombok
    - Eclipse를 사용할 경우 https://projectlombok.org에 방문하여 lombok.jar를 통해 Eclipse에 Lombok 플러그인을 설치합니다.
    - IntelliJ를 사용할 경우 Lombok Plugin을 설치합니다.
    ![Screen Shot 2016-09-18 at 8.16.36 PM.png](quiver-image-url/4C931C12EF473748B9764E3C577F1ADA.png)

- Git
    - https://git-scm.com에 방문하여 Git을 설치합니다.

## 5.2 소스코드 내려받기
1) AXBoot Github에 접속합니다. https://github.com/axboot/ax-boot-framework 
2) Clone or Download 버튼을 클릭한 후 해당 주소를 복사합니다.
![Screen Shot 2016-09-18 at 8.23.34 PM.png](quiver-image-url/D2F2363A1E2F15A1EBAD1C576C001B26.png)
3) Git 명령줄에서 다음과 같이 명령어를 입력하여 소스코드를 복사합니다.
![Screen Shot 2016-09-18 at 8.24.41 PM.png](quiver-image-url/A360CD6ACAB05200A104C669033208A3.png)

## 5.3 소스코드 열기 (Eclipse / STS)
1) File -> Import -> Maven -> Existing Maven Projects를 선택합니다.
![Screen Shot 2016-09-18 at 8.47.16 PM.png](quiver-image-url/051D52BAB831B343A689A158A1FA2059.png)
2) Git을 통해 내려받은 AXBoot 소스코드를 선택하고 Finish 버튼을 클릭합니다.
![Screen Shot 2016-09-18 at 8.47.50 PM.png](quiver-image-url/E184CBDA6EA5C2575F667185C3C47AC7.png)

## 5.4 소스코드 열기 (IntelliJ)
1) 시작화면에서 Open을 선택하고 Git을 통해 내려받은 AXBoot 소스코드를 선택합니다.

## 5.5 AXBoot 실행하기 (Eclipse / STS)
1) File -> New -> Other -> Server -> Server를 선택후 Next 버튼을 클릭합니다.
2) Apache -> Tomcat (설치한버전)을 선택합니다.
![Screen Shot 2016-09-18 at 8.52.34 PM.png](quiver-image-url/7F7DDEBD8CA199027EA572EFD1921509.png)
3) 톰캣이 설치된 디렉토리와 JRE를 선택하고 Finish를 클릭합니다.
![Screen Shot 2016-09-18 at 8.54.01 PM.png](quiver-image-url/3C3F26E62703EC665AEAFB3E915097A9.png)
4) Navigator에 있는 ax-boot-admin 프로젝트에서 마우스 우측버튼을 클릭한 후 Properties를 클릭합니다
5) Web Project Settings를 선택 후 Context root에 /를 입력 후 OK를 클릭합니다.
![Screen Shot 2016-09-18 at 8.55.27 PM.png](quiver-image-url/389946B551B2158389A712E8F4CA8F9C.png)
6) Servers 탭에 추가한 서버를 더블클릭 한 후, Modules 탭으로 이동합니다.
![Screen Shot 2016-09-18 at 8.56.35 PM.png](quiver-image-url/0B3C997C9CA1DFF9F75ACE600FD6C41D.png)
7) Add Web Module 버튼을 클릭 한 후 다음과 같은 화면이 나온면 OK를 클릭합니다.
![Screen Shot 2016-09-18 at 8.56.56 PM.png](quiver-image-url/DB4F006EE21B8C2ABE05719D6C7F7154.png)
8) 서버에서 마우스 우측 버튼을 클릭한 후 서버를 시작합니다.
![Screen Shot 2016-09-18 at 8.57.55 PM.png](quiver-image-url/5FA7768083A6E74B671C2DEA3909ED5F.png)


## 5.6 AXBoot 실행하기 (IntelliJ)
1) Run -> Edit Configuration을 선택합니다.
2) + 을 클릭 한 후 Tomcat Server -> Local을 선택합니다.
![Screen Shot 2016-09-18 at 9.06.40 PM.png](quiver-image-url/254E34097753EECA21A34EC37BD4C4E3.png)
3 Name에 적당한 이름을 입력한 후, Deployment 탭에서 + 버튼을 눌러 Artifact를 선택합니다.
![Screen Shot 2016-09-18 at 9.07.38 PM.png](quiver-image-url/C3BC6284E6352FDE906B021898D717E4.png)
4) ax-bot-admin:war exploded를 선택한 후 OK를 클릭합니다.
![Screen Shot 2016-09-18 at 9.08.19 PM.png](quiver-image-url/AFE48613BAECB32981879DF6CAA976B0.png)
5) Run -> Run 혹은 Debug로 서버를 시작하거나, 메뉴바에 있는 Run/Debug 아이콘으로 서버를 시작합니다.
![Screen Shot 2016-09-18 at 9.09.25 PM.png](quiver-image-url/D869FA1AB5865C57E39EF2D64AF2EFCB.png)

---
# 6장 - AXBoot 구성

## 6.1 AXBoot 프런트엔드
AXBoot 프런트엔드는 HTML5, CSS3 (SCSS), JavaScript를 기반으로 UI 프레임워크 및 레이아웃 시스템을 내장하고 있습니다. 
UI 프레임워크에는 다음과 같은 모듈이 포함되어 있습니다.

- Mask
    - 마스크는 요청을 처리하는 동안 사용자 인터랙션을 잠시동안 막고 UI에 변화를 주는 컴포넌트 입니다.
    - ![Screen Shot 2016-09-21 at 2.17.11 PM.png](quiver-image-url/5D5816FA378CF6F2D93146B886EC86D8.png)


- Dialog 
    - 레이어 다이얼로그 컴포넌트 입니다. 경고창, 확인창, 입력창등의 구현을 Dialog 확장하여 구현할 수 있습니다.
    - ![Screen Shot 2016-09-21 at 2.19.55 PM.png](quiver-image-url/255A9AD0F3A32F513DD003CE7ECBC219.png)
    - ![Screen Shot 2016-09-21 at 2.20.00 PM.png](quiver-image-url/AA2F115AF908A7AE00BE3487FFF8625D.png)
    - ![Screen Shot 2016-09-21 at 2.20.03 PM.png](quiver-image-url/749CCEEA0C8FA0E14702AA0A70441EF8.png)

- Toast
    - 처리완료, 알림 등을 표현할 수 있는 토스트 컴포넌트 입니다.
    - ![Screen Shot 2016-09-21 at 2.21.48 PM.png](quiver-image-url/FEEC6CABBC5204C894EB56C09447F88D.png)
    - ![Screen Shot 2016-09-21 at 2.21.53 PM.png](quiver-image-url/E094DF49AFB099FAEE5FABDAC12252AE.png)

- Modal
    - 레이어 모달 컴포넌트 입니다. 팝업 윈도우 보다 UI 인터랙션이 우수한 레이어 기반의 모달을 사용할 수 있습니다.
    - ![Screen Shot 2016-09-21 at 2.23.19 PM.png](quiver-image-url/92D74E0E7092444CC55B977C9696C8E7.png)

- Calendar
    - 달력 컴포넌트 입니다. 년/월/일 선택이 매우 편리하고 디자인이 우수한 달력을 제공합니다.
    - 기간선택 및 특정 기간만 활성화, 다중선택, 이벤트 표시 등의 기능이 있습니다.
    - ![Screen Shot 2016-09-21 at 2.25.18 PM.png](quiver-image-url/BF4C56B9338D5227B5A61D06D427FEAA.png)

- Picker 
    - Input, Button 등에 피커기능을 확장할 수는 피커 컴포넌트 입니다. 날짜, 기간, 가상키보드, 가상키패드 등의 피커를 사용할 수 있습니다.
    - ![Screen Shot 2016-09-21 at 2.27.17 PM.png](quiver-image-url/259A79A5453AF822E15E637D3CE1204A.png)
    - ![Screen Shot 2016-09-21 at 2.27.22 PM.png](quiver-image-url/FEC20ACD1685A2715965CDCB5D802FB6.png)
    - ![Screen Shot 2016-09-21 at 2.27.26 PM.png](quiver-image-url/1DBFBE75DC8627AF445DD59E9950CA4A.png)

- Formatter
    - Input값에 포맷을 지정할 수 있는 컴포넌트 입니다. 화폐, 날짜, 시간 등의 기본제공 포맷을 비롯해 필요한 포맷기능을 확장하여 사용할 수 있습니다.
    - ![Screen Shot 2016-09-21 at 2.29.14 PM.png](quiver-image-url/E9293126CEF58CF6002681185A022EE7.png)
    - ![Screen Shot 2016-09-21 at 2.29.20 PM.png](quiver-image-url/30B858148E07466365A5E3C713CD5E54.png)

- Menu
    - 메뉴 기능을 제공하는 컴포넌트 입니다. 컨텍스트 메뉴(마우스 우측 클릭)과 드롭다운 메뉴를 제공합니다. 
    - ![Screen Shot 2016-09-21 at 2.30.25 PM.png](quiver-image-url/22ACD285EC59616C873232227CDA8A21.png)
    - ![Screen Shot 2016-09-21 at 2.31.10 PM.png](quiver-image-url/519EFB7C5F5E49EBC682B8386156B3B2.png)

- Media-Viwer
    - 미디어(동영상, 사진)를 모아서 볼 수 있는 미디어 뷰 컴포넌트 입니다. Youtube, Vimeo, 사진 등의 미디어를 추가하면 슬라이드 뷰 형태로 미디어를 볼 수 있도록 해줍니다.
    - ![Screen Shot 2016-09-21 at 2.32.45 PM.png](quiver-image-url/413A7F6B2CD2A5D4C99E279D9CB73C39.png)

- Select
    - HTML의 Select 기능을 구현한 컴포넌트 입니다. JavaScript를 통해 간편하게 이벤트를 주고 받을 수 있으며, 선택, 다중선택, 연쇄 선택, 그룹기능을 제공합니다.
    - ![Screen Shot 2016-09-21 at 2.34.30 PM.png](quiver-image-url/6D21510D320E2A36722F6C6C4797CEA3.png)
    - ![Screen Shot 2016-09-21 at 2.35.07 PM.png](quiver-image-url/5EF6053C42078E3F41F31A28E4CF3E6B.png)

- Layout
    - 동적 레이아웃을 제공하는 컴포넌트 입니다. 각 영역의 크기를 동적으로 제어할 수 있습니다.
    - ![Screen Shot 2016-09-21 at 2.36.45 PM.png](quiver-image-url/09CDFA02A31A9049651EE652F7F2D79B.png)

- Combobox
    - 단일, 다중선택이 가능한 콤보박스 컴포넌트 입니다. 
    - ![Screen Shot 2016-09-21 at 2.38.10 PM.png](quiver-image-url/58F8E5CA435CE834C18A8EA1995281DA.png)
    
- AutoComplete
    - 자동완성 기능을 제공하는 컴포넌트 입니다. 
    - ![Screen Shot 2016-09-21 at 2.48.12 PM.png](quiver-image-url/F0D56332B05460FA793C887B23EA443A.png)
    
- Grid
    - 그리드 컴포넌트 입니다. 다중 컬럼그룹, 틀고정, 정렬, 소계, 합계 기능을 제공합니다.
    - ![Screen Shot 2016-09-21 at 2.48.45 PM.png](quiver-image-url/799D5C8C1641AC0184EB3DC746F05808.png)
    - ![Screen Shot 2016-09-21 at 2.50.26 PM.png](quiver-image-url/E54BE4908EBECBD633671F66539807C3.png)

- 


# 7장 - 애플리케이션 개발 예제

---
# 8장 - 애플리케이션 배포
---
# 9장 - 개발 팁