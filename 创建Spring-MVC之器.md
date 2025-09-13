## 1.整体结构介绍

### 添加参数 contextConfigLocation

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

### 继承EnvironmentAware 接口

> 在setEnvironment方法中获取环境变量，从变量中获取xml中的配置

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

<img width="829" height="626" alt="image" src="https://github.com/user-attachments/assets/c8aec511-3a9a-412e-b714-5836be24250a" />

<img width="722" height="405" alt="image" src="https://github.com/user-attachments/assets/d776c4a8-cedc-419a-b755-ba0909b79706" />

## 2.HttpServletBean

### HttpServleBean的init方法如下：

Servlet创建时可以直接调用无参数的init方法

```java
public abstract class HttpServletBean extends HttpServlet
		implements EnvironmentCapable, EnvironmentAware {

	@Override
	public final void init() throws ServletException {
		if (logger.isDebugEnabled()) {
			logger.debug("Initializing servlet '" + getServletName() + "'");
		}

		// Set bean properties from init parameters.
		try {
                        // 将Servlet中配置的参数封装到pvs变量中，requiredProperties为必须参数，如果没有配置将抛异常
			PropertyValues pvs = new ServletConfigPropertyValues(getServletConfig(), this.requiredProperties);
			BeanWrapper bw = PropertyAccessorFactory.forBeanPropertyAccess(this);
			ResourceLoader resourceLoader = new ServletContextResourceLoader(getServletContext());
			bw.registerCustomEditor(Resource.class, new ResourceEditor(resourceLoader, getEnvironment()));
                        // 模板方法，可以在子类调用，做一些初始化工作。bw代表 DispatcherServlet
			initBeanWrapper(bw);
                        // 将配置的初始化值(如contextConfigLocation)设置到DispatcherServlet
			bw.setPropertyValues(pvs, true);
		}
		catch (BeansException ex) {
			logger.error("Failed to set bean properties on servlet '" + getServletName() + "'", ex);
			throw ex;
		}

		// Let subclasses do whatever initialization they like.
                // 模板方法，子类初始化的入口方法
		initServletBean();

		if (logger.isDebugEnabled()) {
			logger.debug("Servlet '" + getServletName() + "' configured successfully");
		}
	}

}
```

### BeanWapper是什么，怎么用

```java
@Data
public class User {
    private String userName;
}
```

```java
public class BeanWrapperTest {

    public static void main(String[] args) {
        User user = new User();
        BeanWrapper bw = PropertyAccessorFactory.forBeanPropertyAccess(user);
        bw.setPropertyValue("userName", "张三");
        System.out.println(user.getUserName());
        PropertyValue value = new PropertyValue("userName", "李四");
        bw.setPropertyValue(value);
        System.out.println(user.getUserName());
    }
}
```



