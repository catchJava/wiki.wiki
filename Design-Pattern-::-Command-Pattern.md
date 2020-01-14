![](http://mblogthumb3.phinf.naver.net/20111024_54/moonmare_sj_1319453881893riEfx_GIF/%C4%BF%B8%C7%B5%E5SCScrnShot_102111_195223.gif?type=w420)

# 커맨드 패턴(Command Pattern)  
> 요구사항을 객체로 캡슐화 할 수 있으며, 매개변수를 써서 여러 가지 다른 요구 사항을 집어넣을수 있다.
> 또한 요청 내역을 큐에 저장하거나 로그로 기록할수 도있으며 작업취소 기능도 지원가능 하다.  
> 커맨드 패턴에는 명령(command), 수신자(receiver), 발동자(invoker), 클라이언트(client)의 네개의 용어가 항상 따른다.  
> ![](https://upload.wikimedia.org/wikipedia/commons/8/8e/Command_Design_Pattern_Class_Diagram.png)  
> [위키백과](https://ko.wikipedia.org/wiki/%EC%BB%A4%EB%A7%A8%EB%93%9C_%ED%8C%A8%ED%84%B4)

    회사 업무를 예로 들어보자.

    1. 대표는 기획자에게 사이트 기능 추가를 요청한다.
    2. 기획자가 대표의 요청을 기획서에 적는다.
    3. 기획자는 기획서를 개발팀에 전달하여 개발을 요청한다.
    4. 개발자는 기획서에 적힌 요구대로 개발을 자신의 노하우로 개발한다.
    5. 기획서가 없는 기획자는 개발자에게 개발 요청을 할 수 없다.
    5. 단, 대표가 바로 개발자에게 요청하면 기획서 없이 개발한다.

    Client : 대표
    Receiver : 개발자  
    Invoker : 기획자  
    Command : 기획서  
    execute() : 개발 요청  
    Action() : 개발  
