# POST로 사용자 저장 요청하기

## 개요
이전에는 GET 메서드와, url의 query parameter 값을 가지고 데이터베이스 클래스에 유저 정보를 저장했다면, 이번에는 POST 메서드와 함께 전송된 Http Request Body 값을 가지고 데이터베이스에 유저 정보를 저장해 보려고 합니다.

## 구현 내용

개발하며 잡았던 구현 목표는 다음과 같습니다.
- 기존에 만들었던 CustomException을 상속해 보다 세밀한 예외 클래스로 나누기
- 동적 페이지 처리에 어노테이션과 java reflection 활용하기
- 정적 페이지 요청인지를 먼저 확인하고, 아니라면 동적 페이지 요청인지 확인하도록 순서 변경
- Http Request Body를 BufferedReader가 아닌 BufferedInputStream으로 읽기
- Content-Length가 int 정수의 범위를 벗어나면, 요청을 처리할 수 없다는 응답 반환하기
- 테스트 코드 작성하기

해당 구현 목표 사항을 어떻게 구현하고 문제를 해결했는지 이 문서에서 작성하고자 합니다.

### CustomException
CustomException 클래스는 상태코드, 에러코드, 에러 메시지, 예외 클래스를 필드로 갖습니다.
해당 클래스 내에는 상태코드만 인자로 받는 생성자부터 상태코드, 에러코드, 예외 클래스를 받는 생성자까지 여러 개의 생성자가 존재합니다.

ExceptionType 클래스는 에러코드, 에러메시지, 예외 클래스를 필드로 가지는 enum 타입입니다.
에러코드 번호 순으로 선언한 상수가 정렬되어 있습니다.

공통 에러 클래스로 BadRequestException (400 에러 처리), NotFoundException (404 에러 처리), MethodNotAllowedException (405 에러 처리), ConflictException (409 에러 처리)를 만들고,  CustomException 클래스를 상속하도록 했습니다.

이런 공통 에러 클래스에서 파생해서 세부적인 예외 클래스를 확장해 나갈 수 있도록 구현했습니다.
만약 로직 내에서 "페이지를 찾을 수 없습니다."와 같은 예외를 발생시키고 싶다면, PathNotFoundException이라는 클래스가 NotFoundException을 상속하도록 선언해 사용할 수 있습니다.

### 정적 페이지 -> 동적 페이지
Http 웹 서버의 동작은 기본적으로 정적 페이지 응답을 우선적으로 처리합니다.
하지만 기존의 코드에서는 /user/create와 같은 동적 요청에 해당하는지 먼저 확인한 뒤, 파일 시스템에서 해당 경로가 있는지 찾고, 없으면 404 에러를 응답하는 식의 동작을 했습니다.

정적 페이지 먼저 처리하고 동적 페이지를 처리할 수 있도록, DynamicPageRouter 클래스와 StaticPageRouter 클래스를 별도로 구성했습니다. 또한 매번 같은 동작을 하기 때문에 싱글톤 객체로 만들었습니다.

```java
    private String getFilePath(String path) {
        // 파일 요청이면 기본 경로와 합쳐서 그대로 리턴
        if (!URLUtils.getExtension(path).isEmpty()) {
            return STATIC_SOURCE_PATH.concat(path);
        }

        // 해당 url 매핑이 있는지 확인
        String requestPath = STATIC_MAPPING.keySet().stream()
                .filter(key -> key.equals(path))
                .findAny()
                .orElse("default");

        // 매칭되는 url이 없으면 그대로 반환
        if (requestPath.equals("default")) {
            return requestPath;
        }

        return STATIC_SOURCE_PATH.concat(path)
                .concat("/")    // 구분자
                .concat(STATIC_MAPPING.get(requestPath));
    }
```

Route 클래스에서는 route 메서드에서 위와 같은 getFilePath 메서드를 먼저 실행해 파일 경로를 얻습니다.
확장자가 있는 url인 경우 기본 경로와 합쳐 응답하고, 매칭되는 url이 없으면 default라는 문자열을 응답합니다. 또 매칭되는 url이 있다면 기본 파일 이름과 기본 경로를 합쳐 응답합니다.

```java
    public HttpResponse route(HttpRequest httpRequest) throws Exception{
        String filePath = getFilePath(URLUtils.getPath(httpRequest.getRequestLine().getURL()));

        // GET 요청이고, STATIC_MAPPING에서 경로 조회한 결과가 default인 경우에만 정적 페이지 라우팅
        if (httpRequest.getRequestLine().getHttpMethod().equals(HttpMethod.GET) &&
                !filePath.equals("default")) {
            return staticPageRouter.routeStaticPage(httpRequest, filePath);
        }

        return dynamicPageRouter.routeDynamicPage(httpRequest);
    }
```
이렇게 되면 GET 요청이거나 응답이 default가 아닐 때만 정적 페이지 라우팅, 그 외일 때에는 동적 페이지 라우팅을 할 수 있습니다.

### RequestMapping 어노테이션
RequestMapping이라는 어노테이션을 만들어, 클라이언트가 요청한 동적 요청에 대한 비즈니스 로직을 처리하는 메서드에 RequestMapping 어노테이션을 붙여주었습니다.

DynamicPageRouter에서는 생성 시에 RequestManager 클래스 목록에 대해서 해당 클래스 내에 있는 RequestMapping 어노테이션이 붙어있는 메서드들을 찾고, 어노테이션 내에 적혀있는 HTTP 메서드와 경로 정보를 읽어 map에 미리 저장해 둡니다.

따라서 요청으로 들어오는 url path로 해당 map에 저장된 값을 읽어 메서드를 실행해 동적 요청을 처리할 수 있습니다.

```java
    // java reflection 활용, 요청 url path와 메서드 매칭
    private void init() {
        // RequestManager 클래스들에 대해서만
        for (Class<?> clazz : RequestManagerClasses) {
            RequestMappingFinder requestMappingFinder = new RequestMappingFinder(clazz);
            Method[] methods = clazz.getMethods();
            for (Method method : methods) {
                //RequestMapping 어노테이션이 붙은 메서드만
                if (method.isAnnotationPresent(RequestMapping.class)) {
                    RequestMapping annotation = method.getAnnotation(RequestMapping.class);
                    HttpMethod httpMethod = annotation.method();
                    String[] paths = annotation.path();

                    // path로 매칭된 값이 있는지 조회할 수 있도록 하는 과정
                    // e.g. /user/create => POST, createUser() 매핑
                    for (String path : paths) {
                        // 해당 path가 이미 map에 있으면
                        if (REQUEST_MAPPING_MAP.containsKey(path)) {
                            REQUEST_MAPPING_MAP.get(path).set(path, httpMethod, method);
                        } else {
                            requestMappingFinder.set(path, httpMethod, method);
                            REQUEST_MAPPING_MAP.put(path, requestMappingFinder);
                        }
                    }
                }
            }
        }
    }
```

### BufferedInputStream으로 변경하기
BufferedReader의 경우 입력 스트림을 문자로 읽어들입니다. 따라서 만약 HTTP 요청의 바디가 이미지와 같은 바이너리 데이터인 경우에는 바이트 스트림을 읽는 BufferedInputStream 클래스 사용이 필요합니다.

하지만 BufferedInputStream는 readLine 메서드를 제공하지 않습니다. 따라서 다음과 같이 직접 readLine을 구현해 사용했습니다.
```java
private String readLine(BufferedInputStream bis) throws IOException {
        StringBuilder sb = new StringBuilder();
        int read;
        while ((read = bis.read()) != -1) {
            char readChar = (char) read;
            if (readChar == '\r') {
                continue;
            }

            if (readChar == '\n') {
                break;
            }

            sb.append(readChar);
        }
        return sb.toString();
    }
```

한 가지 문제가 남았습니다. body를 읽는 경우입니다.
우선 동시 요청 수가 많은 경우를 대비해, 1024바이트씩 버퍼 단위로 입력을 읽을 수 있도록 구성했습니다. contentLength 값이 0이 될때까지 
```java
private HttpBody readBody(BufferedInputStream bis, int contentLength) throws IOException {
        StringBuilder stringBuilder = new StringBuilder();
        byte[] buffer = new byte[1024];
        int bytesRead;
        while (contentLength > 0L) {
            if((bytesRead = bis.read(buffer, 0, Math.min(buffer.length, contentLength))) == -1) break;
            for (int i = 0; i < bytesRead; i++) {
                stringBuilder.append((char) buffer[i]);
            }
            contentLength -= bytesRead;
        }

        return new HttpBody(stringBuilder.toString());
    }
```
이때 읽은 버퍼에 대해, 한 바이트를 char 타입으로 변경해 StringBuilder를 append하고 있습니다.

만약 버퍼가 20이었다고 합시다. 19번째 바이트부터 21번째 바이트까지가 한글의 바이트라고 하겠습니다. 
처음에는 20씩 읽은 바이트 배열을 String으로 인코딩하고, StringBuilder를 append하는 방식을 채택했습니다.

하지만 이 경우 한글 인코딩이 깨지는 문제가 발생합니다.

바이너리 데이터인 경우에는 그대로 getBytes()해 사용해도 상관 없지만, 문자 데이터인 경우에는 인코딩이 깨지면 안 됩니다.
따라서 위와 같은 방식을 채택하고, 추후 해당 String을 해석할 때는 아래와 같이 바디 길이만큼의 바이트 배열을 만들고, 각 자리의 char 값을 읽어 byte로 캐스팅한 뒤 바이트 배열에 넣습니다. 
그리고 해당 바이트 배열을 다시 String으로 변환합니다.

```java
byte[] bytes = new byte[body.length()];
            for (int i = 0; i < body.length(); i++) {
                bytes[i] = (byte) body.charAt(i);
            }
            body = new String(bytes, CHARSET);
```

굳이 이런 방식을 채택하는 것이 효율적인 지는 아직 모르겠지만, 추후 코딩하며 해결하고자 합니다.
### int 범위를 넘어가는 요청 처리하지 않기

앞서 설명한 방식에는 int 정수 범위를 넘어가는 값에 대해서는 처리할 수 없다는 단점이 있습니다. 이런 경우 에러가 발생할 수 있습니다.

```java
            // body
            int contentLength;
            try {
                contentLength = httpHeader.getContentLength();
            } catch (NumberFormatException e) {
                responseHandler.sendResponse(new CustomExceptionHandler().handleException(new TooLargeInputException()));
                return;
            }
            HttpBody httpBody = readBody(bis, contentLength);
```

따라서 int 범위를 넘어가는 요청은 처리하지 않기 위해 getContentLength에서 int값이 넘어가는 값을 int로 parseInt하려고 할 때 발생하는 NumberFormatException을 캐치해서 TooLargeInputException을 발생시켰습니다. 

이렇게 되면 CustomExceptionHandler가 해당 예외를 처리해 에러 응답을 클라이언트에게 전송합니다.

### 테스트 코드

유저 정보를 저장하는 테스트를 RequestHandler 단, UserRequestManager 단에서 각각 다르게 확인해보고 있습니다. 

그러나 이 경우 gradle로 빌드할 때 테스트가 실패해 빌드할 수 없는 문제가 발생할 수 있습니다. 같은 User 정보를 두 번 저장하려고 시도하기 때문입니다. 

```java
    @BeforeEach
    @AfterEach
    @SuppressWarnings("unchecked")
    void clear() throws NoSuchFieldException, IllegalAccessException {
        Field userMap = Database.class.getDeclaredField("users");
        userMap.setAccessible(true);
        Map<String, User> users = (Map<String, User>) userMap.get(Database.class);
        users.clear();
    }
```

따라서 위와 같은 코드를 추가해 실행 전, 후에 reflection으로 해당 DB를 clear하는 로직을 추가해 해결했습니다.

## 마무리
여기까지 4단계 구현 내용입니다. 다음 단계에서는 세션을 활용한 로그인을 구현해보고자 합니다.