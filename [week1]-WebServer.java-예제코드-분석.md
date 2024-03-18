## 소켓

### 소켓이란

- 소켓은 두 기기간의 소통을 위한 끝점을 의미합니다.
- java의 Socket 클래스는 클라이언트의 소켓을 구현합니다.
- SocketImpl 클래스의 인스턴스로 실제 동작이 수행됩니다

Socket 클래스 공식문서를 확인해보면, UDP에 대한 사용은 Deprecated 되었으며 DatagramSocket 클래스를 사용하는 것을 권장하고 있다.

따라서 일반적으로 TCP/IP 프로토콜에 대해서만 사용된다고 생각하고 넘어간다.

### 예제 코드 내에서의 소켓의 동작

```java
public static void main(String[] args) throws Exception {
        int port = 0;
        if (args == null || args.length == 0) {
            port = DEFAULT_PORT;
        } else {
            port = Integer.parseInt(args[0]);
        }

        // 서버소켓을 생성한다. 웹서버는 기본적으로 8080번 포트를 사용한다.
        try (ServerSocket listenSocket = new ServerSocket(port)) {
            logger.info("Web Application Server started {} port.", port);

            // 클라이언트가 연결될때까지 대기한다.
            Socket connection;
            while ((connection = listenSocket.accept()) != null) {
                executorService.execute(new RequestHandler(connection));
            }
        }
}
```

Socket은 클라이언트 소켓, ServerSocket은 서버 소켓이라고 생각하면 됩니다. 

ServerSocket이 기본 8080포트로 만들어지면, 해당 서버소켓은 accept() 메소드로 클라이언트의 연결 요청을 대기하고, 클라이언트에서 연결 요청을 보내면 해당 요청을 수락해 클라이언트와의 통신을 위한 Socket 개체를 반환합니다.

whille문 안에 해당 동작을 수행하면 서버가 클라이언트가 연결 요청을 보낼 때마다 해당 요청을 수락하고 새로운 스레드를 생성해 해당 클라이언트와의 통신을 처리합니다. 

- **궁금증** : 코드에서 ExecutorService.execute는 어떻게 RequestHandler(Runnable 상속) 객체 내부의 run()을 실행하는 걸까?
    
    이 코드에서의 ExecutorService는 Executors.newCachedThreadPool()을 통해 반환된 ExecutorService입니다. newCachedThreadPool은 내부적으로 ThreadPoolExecutor를 이용해 스레드 풀을 생성합니다. 
    
    ThreadPoolExecutor은 다음과 같은 상속 관계를 가지고 있습니다. Executor 인터페이스는 execute(Runnable command)라는 추상 메서드 하나만을 가집니다. 이를 ExecutorService가 상속하고, AbstractExecutorService가 일부를 구현하며, ThreadPoolExecutor가 그를 상속합니다.
    
    ![image](https://github.com/codesquad-members-2024/be-was-neon/assets/71365547/a056a271-f848-45fc-aaed-2034e22cc052)
    
    즉 ThreadPoolExecutor는 내부적으로 작업을 스레드 풀에서 실행시키는 방법을 제공합니다. execute() 메서드를 호출하면 내부 스레드 풀에서 작업을 실행합니다. 만약 스레드 풀에 사용 가능한 스레드가 없다면 새로운 스레드를 생성하고 이를 통해 작업을 실행합니다. (물론 최대 생성 스레드 수를 정해둔 경우는 예외)
    
    ThreadPoolExecutor에서 구현된 execute() 내부 코드를 살펴보면 addWorker()이라는 메서드를 사용합니다. 해당 메서드는 새로운 작업자(Worker) 스레드를 스레드 풀에 추가하고, 동시에 스레드를 시작해 작업을 수행하는 역할을 합니다. 
    
    ThreadPoolExecutor 클래스의 execute() 메서드 내부에는 실행되는 로직에 대한 설명이 주석으로 작성되어 있습니다. 다음은 그 내용입니다.
    
    1. **corePoolSize 이하의 스레드가 실행** 중이면, 주어진 작업을 **첫 번째 작업(firstTask)으로 하는 새로운 스레드를 시작하려** 합니다. addWorker를 호출해 원자적으로 runState와 workerCount를 확인하고, 이로 인해 잘못된 시점에 스레드가 추가되는 것을 방지해 잘못된 경보가 발생하지 않도록 합니다. 이때 addWorker가 false를 반환합니다. (여기서 “원자적으로”는 다른 스레드의 변화에 영향을 받지 않고 안전하게 상태를 확인한다는 의미입니다.)
    2. 작업을 **성공적으로 대기열에 추가**할 수 있다면(queued), 여전히 이전 확인 이후 스레드가 종료되었을 수 있으므로 스레드를 추가해야 하는지, 또는 풀이 종료되었는지를 다시 확인해야 합니다. 따라서 상태를 다시 확인하고, 중지된 경우 대기열을 롤백하거나, 스레드가 없는 경우 새로운 스레드를 시작합니다.
    3. 작업을 **대기열에 추가할 수 없는** 경우 새로운 스레드를 추가하려고 시도합니다. 이것이 실패하면 풀이 종료(shutdown)되었거나 포화(saturated)되었음을 알기 때문에 작업을 거부(reject)합니다. 
    - **조금 더 자세한 내용**
        - Worker 클래스는 ThreadPoolExecutor 안에 존재하는 Runnable을 구현하는 내부 클래스입니다. addWorker는 execute()에서 인자로 넘겨준 Runnable 객체로 새로운 Worker 객체를 생성하고, Worker 클래스의 thread 멤버 변수를 얻어 start()합니다.
        - Worker 클래스는 run() 메서드를 구현하고 있고, 해당 run() 메서드는 runWorker()라는 메서드를 실행합니다.
        - runWorker() 메서드에서는 Worker클래스의 firstTask라는 Runnable 객체를 task 변수에 저장하고, task.run()을 시도합니다. firstTask는 addWorker에서 Worker를 생성할 때 인자로 넘겨준 그 Runnable 객체입니다. 결국 코드에서 작성된 RequestHandler라는 Runnable 객체가 넘어가서 최종적으로 run()이 실행되는 것입니다.
    - **추가 궁금증** : start()를 하면 run()이 실행된다는 것을 어디서 확인할 수 있을까?
        - start() 메서드를 호출하면 새로운 스레드가 생성되고, run() 메서드가 실행됩니다. start() 메서드는 내부적으로 start0() 네이티브 메서드를 호출하고, 이 메서드가 새로운 스레드를 생성하여 run() 메서드를 실행합니다
        - 즉, start() 메서드의 내부 동작은 JVM에 의해 처리되므로 Java 코드 상에서 직접적으로 run() 메서드가 실행되는 시점을 확인하기는 어렵습니다.
        - 그러나 스레드의 생명주기를 이해한다면 스레드가 생성되고 시작되는 시점부터 run() 메서드가 실행되는 것을 알 수 있습니다.

---

### 소켓으로 들어오는 데이터는 HTTP 요청만 들어올 수 있을까?

소켓으로는 HTTP 요청 뿐만 아니라 다른 형태의 데이터도 들어올 수 있다. 클라이언트가 HTTP 요청을 전송하는 경우는 HTTP 프로토콜에 맞는 형식의 데이터가 전송되지만,  클라이언트가 다른 프로토콜을 사용하여 데이터를 전송할 수도 있다.

예를 들어 FTP, SMTP, Telnet 등의 프로토콜을 사용해 데이터를 전송할 수 있다.

웹 서버를 구현할 때 해당 소켓에 들어오는 형태를 항상 HTTP 요청으로 가정하는 것은 적절하지 않다. 만약 HTTP 요청이 아닌 데이터가 들어온 경우에는 이에 대한 예외 처리를 해 주자.

---

### 그럼 어떻게 검증할 수 있을까?

HTTP 요청이라는 것을 검증하기 위해서는 HTTP 프로토콜 규격에 맞는 형태인지 확인해야 한다. 

HTTP 요청은 다음과 같은 구조를 가지고 있다.

- HTTP 메서드
- URI
    - **토막 상식 : URL과 URI의 차이점이 무엇입니까?**
        - URI(Uniform Resource Identifier)
            - 인터넷 상의 자원을 고유하게 식별하는 일반적인 개념
            - URN(Uniform Resource Name)과 URL의 상위 개념 → 모든 URL과 URN은 URI지만, 모든 URI가 URL이나 URN은 아니다
            - **ex)** `mailto:someone@example.com`, `tel:+1234567890`, `urn:isbn:0451450523`
        - URL(Uniform Resource Locator)
            - 특정 인터넷 자원의 위치를 지정하는 형식화된 문자열
            - 프로토콜, 호스트, 포트, 경로 등의 요소를 포함
            - 주로 웹 페이지, 이미지, 비디오 등의 인터넷 자원을 찾는 데 사용
            - ex) [`http://www.example.com/index.html`](http://www.example.com/index.html), `ftp://ftp.example.com/files/file.txt`
        - URI는 자원을 식별하는 일반적인 형태로, 실제로 자원의 위치를 가리키지는 않는다. 반면 URL은 실제로 자원의 위치를 가리킨다.
        
- HTTP 버전
- 헤더
- 바디

→ 올바른 HTTP 메서드를 사용하고 있는지, URI가 유효한지, 올바른 HTTP 버전을 사용하고 있는지 등등을 확인한다.