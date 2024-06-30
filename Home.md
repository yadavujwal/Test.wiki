import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.AfterThrowing;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class MethodExceptionInterceptor {

    @AfterThrowing(pointcut = "execution(* ABC.X(..))", throwing = "exception")
    public void handleMethodException(Exception exception) {
        // Your custom exception handling logic here
        // ...
    }
}