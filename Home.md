ublic class SomeClassTest {

    @Test
    public void testPublicMethodCallsPrivateMethodThreeTimes() throws Exception {
        SomeClass obj = Mockito.spy(new SomeClass());

        // Mock the private method using reflection
        Method privateMethod = SomeClass.class.getDeclaredMethod("privateMethod");
        privateMethod.setAccessible(true); // Allow access to private method

        // Set up behavior of private method
        when(privateMethod.invoke(obj)).thenReturn("Mocked Private Method");

        // Call the public method multiple times
        obj.publicMethod();
        obj.publicMethod();
        obj.publicMethod();

        // Verify that privateMethod was called exactly 3 times
        verify(privateMethod, times(3)).invoke(obj);
    }
}