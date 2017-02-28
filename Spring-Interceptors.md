###preHandle
* This method is used to intercept the request before it reaches the handler method.

###postHandle
* This method is used to intercept the request after it's done the handler method.

###afterCompletion
* This is invokes when handler method is done executing & view is rendered.

###In DispatcherServlet Config File

    <interceptors>
	<interceptor>
		<mapping path="/home" />
		<beans:bean class="com.skillspeed.spring.RequestProcessingTimeInterceptor"></beans:bean>
	</interceptor>
    </interceptors>
