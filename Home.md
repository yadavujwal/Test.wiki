@Service
public class KafkaConsumerService {

  private final Logger logger = LoggerFactory.getLogger(KafkaConsumerService.class);

  @KafkaListener(topics = "your_topic_name", groupId = "your_group_id")
  public void consume(String message) {
    logger.info(String.format("#### -> Consumed message -> %s", message));
  }
}