resilience4j:
  retry:
    instances:
      myRetry:
        maxRetryAttempts: 3
        waitDuration: 500ms
        retryExceptions:
          - java.lang.RuntimeException
