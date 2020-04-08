<pre>
@Slf4j
@RunWith(SpringRunner.class)
@SpringBootTest(classes = {Application.class}) //specify start up class
@AutoConfigureMockMvc //test api
public class ApplicationTests {

    @BeforeAll
    public static void init() {
        System.out.println("all init finish");
    }

    @AfterAll
    public static void release() {
        System.out.println("all release");
    }

    @Before
    public void initBeforeOne() {
        System.out.println("test one init methods");
    }

    @After
    public void releaseTestOne() {
        System.out.println("test one release");
    }

    @Test
    public void testOne() {
        System.out.println("hello world");
        TestCase.assertEquals(1, 1);
    }

    @Autowired
    private MockMvc mockMvc;

    @Test
    public void apiTest() throws Exception {
        MultiValueMap<String, String> map = new LinkedMultiValueMap<>(3);
        map.add("a", "a");
        map.add("b", "b");
        map.add("c", "c");
        MvcResult mvcResult = mockMvc.perform(MockMvcRequestBuilders.post("/test/test1", map)
                .contentType("application/x-www-form-urlencoded;utf-8")
                .params(map))
                .andExpect(MockMvcResultMatchers.status().isOk()).andReturn();
        int status = mvcResult.getResponse().getStatus();
        System.out.println(status);
        System.out.println(mvcResult.getResponse().getContentAsString(Charset.defaultCharset()));
    }
}
</pre>