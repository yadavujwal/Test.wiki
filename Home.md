import org.springframework.batch.core.step.skip.SkipPolicy;

public class CustomSkipPolicy implements SkipPolicy {
    private int skipLimit;

    public CustomSkipPolicy(int skipLimit) {
        this.skipLimit = skipLimit;
    }

    @Override
    public boolean shouldSkip(Throwable t, int skipCount) {
        if (t instanceof SpecificException && skipCount < skipLimit) {
            return true;
        }
        return false;
    }
}