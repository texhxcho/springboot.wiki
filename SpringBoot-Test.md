# SpringBoot Test

## Spring Boot 1.3
~~~
@RunWith(SpringJUnit4ClassRunner.class)
@SpringApplicationConfiguration(classes = Application.class)
@WebAppConfiguration
public class SimpleTestCase {
}
~~~

## Spring Boot 1.4 이후
~~~
@RunWith(SpringRunner.class)
@SpringBootTest
public class SimpleTestCase{
}
~~~

## @MockBean : 1.4 부터 추가됨
- RestTemplate 을 이용한 방법
~~~
@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public class SpringBootTestApplicationTests {

    @Autowired
    private TestRestTemplate restTemplate;

    @MockBean
    public UserService userService;

    @Test
    public void userRestTemplateTest() throws Exception {
        User user = new User(1L, "wonwoo", "wonwoo@test.com", "123123");
        given(userService.findOne(1L)).willReturn(user);
        ResponseEntity<User> userEntity = this.restTemplate.getForEntity("/findOne/{id}", User.class, 1);
        User body = userEntity.getBody();
        assertThat(body.getName()).isEqualTo("wonwoo");
        assertThat(body.getEmail()).isEqualTo("wonwoo@test.com");
        assertThat(body.getPassword()).isEqualTo("123123");
        assertThat(body.getId()).isEqualTo(1);
    }
}
~~~

- MockMvc 를 이용한 방법
~~~
@RunWith(SpringRunner.class)
@WebMvcTest(UserController.class)
public class UserControllerTest {

  @Autowired
  private MockMvc mvc;

  @MockBean
  public UserService userService;

  @Test
  public void userTest() throws Exception {
    given(userService.findOne(1L)).willReturn(new User(1L, "wonwoo", "wonwoo@test.com", "123123"));
    mvc.perform(get("/findOne/{id}", 1L).accept(MediaType.APPLICATION_JSON))
      .andDo(print())
      .andExpect(status().isOk())
      .andExpect(jsonPath("$.id", is(1)))
      .andExpect(jsonPath("$.name", is("wonwoo")))
      .andExpect(jsonPath("$.email", is("wonwoo@test.com")))
      .andExpect(jsonPath("$.password", is("123123")))
      .andExpect(content().json("{'id':1,'name':'wonwoo','email':'wonwoo@test.com','password':'123123'}"));
  }
}
~~~

- @DataJpaTest 를 이용한 방법
~~~
@RunWith(SpringRunner.class)
@DataJpaTest
public class UserRepositoryTest {

  @Autowired
  private TestEntityManager entityManager;

  @Autowired
  private UserRepository repository;

  @Test
  public void findByNameTest() {
    this.entityManager.persist(new User("wonwoo", "wonwoo@test.com","123123"));
    User user = this.repository.findByname("wonwoo");
    assertThat(user.getName()).isEqualTo("wonwoo");
    assertThat(user.getEmail()).isEqualTo("wonwoo@test.com");
    assertThat(user.getPassword()).isEqualTo("123123");
    assertThat(user.getId()).isEqualTo(1);
  }
}
~~~



* http://aoruqjfu.fun25.co.kr/index.php/post/1020