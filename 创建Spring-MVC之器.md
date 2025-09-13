## 1.整体结构介绍

添加参数 contextConfigLocation

```xml
<web-app>
  <servlet>
    <servlet-name>let'sGo</servlet-name>
    <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
    <init-param>
      <param-name>contextConfigLocation</param-name>
      <param-value>WEB-INF/let'sGo-servlet.xml</param-value>
    </init-param>
    <load-on-startup>1</load-on-startup>
  </servlet>
</web-app>
```

继承EnvironmentAware 接口，在setEnvironment方法中获取环境变量，从变量中获取xml中的配置

```java
@Controller
public class GoController implements EnvironmentAware {
    private Environment environment = null;

    @Override
    public void setEnvironment(Environment environment) {
        this.environment = environment;
    }

}
```

<img width="1629" height="1226" alt="image" src="https://github.com/user-attachments/assets/c8aec511-3a9a-412e-b714-5836be24250a" />

<img width="1622" height="805" alt="image" src="https://github.com/user-attachments/assets/d776c4a8-cedc-419a-b755-ba0909b79706" />



