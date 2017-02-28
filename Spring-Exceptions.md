Code Link : https://spring.io/blog/2013/11/01/exception-handling-in-spring-mvc

###Controller Based
* Annotate methods with @ExceptionHandler(Exception Class)
* Whenever there is an exception in the method, the exception class function gets invoked.

###Global Exception Handler
* Exception Handling is a cross cutting
* @ControllerAdvice to invoke any function in global scope

###HandlerExceptionResolver
* Default exception handling

