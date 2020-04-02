<pre>
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    @Value("${app.security.need-auth-path:{doNotExistPath}}")
    private String[] needAuthPath;

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
                .antMatchers(needAuthPath)
                .authenticated()
                .anyRequest()
                .permitAll()
                .and()
                //下面这一行（csrf）解决 POST 请求的{ "error": "Forbidden", "message": "Forbidden" }
                .csrf().disable()
                .formLogin()
                .and()
                .httpBasic();
    }
}
</pre>