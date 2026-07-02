---
name: spring-boot-security
description: >-
  Spring Security 6 로 인증·인가를 설정할 때 사용한다. SecurityFilterChain 빈 구성(최신 방식), 비밀번호 인코딩(BCrypt),
  폼 로그인(세션) vs JWT(무상태) 선택, UserDetailsService, 메서드 보안(@PreAuthorize), 역할·권한, CORS·CSRF,
  인증 예외 처리를 포함한다. "로그인/인증/인가/시큐리티/JWT/권한/보안 설정" 요청 시 사용.
---

# Spring Security 6 인증·인가

대상: Spring Boot 3.5.x · Spring Security 6.x · Java 17 · Jakarta(`jakarta.*`).
더 깊은 완성 예제(JWT/폼로그인/메서드보안/CORS 골격 전체)는 `references/security-guide.md` 참고.

## 1. 핵심 원칙

- **`SecurityFilterChain` 빈 기반 구성**이 표준이다. `WebSecurityConfigurerAdapter` 상속은 **제거됨**(Spring Security 6). 절대 사용 금지.
- **람다 DSL** 사용: `http.authorizeHttpRequests(auth -> ...)`. 체이닝 방식(`.and()`)은 폐기(deprecated) 경로다.
- 매처는 **`requestMatchers(...)`** 사용. `antMatchers`/`mvcMatchers`는 **제거됨**.
- 기본 보안 동작: `spring-boot-starter-security` 의존만 추가해도 모든 요청이 인증을 요구하고, 기본 폼 로그인 + CSRF + 세션 고정 보호가 켜진다. 명시적 설정으로 이를 대체한다.
- **인증(Authentication)** = 누구인가, **인가(Authorization)** = 무엇을 할 수 있는가. 두 관심사를 분리해서 설계한다.
- 비밀번호는 **절대 평문 저장 금지**. `PasswordEncoder`(BCrypt 기본)로 항상 인코딩한다.
- 시크릿(JWT 서명키, DB 비번 등)은 **환경변수/외부 설정**으로 주입한다. 코드/저장소에 하드코딩 금지.

## 2. 기본 설정

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/public/**", "/css/**", "/js/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login").permitAll()
                .defaultSuccessUrl("/", true)
            )
            .logout(logout -> logout.logoutSuccessUrl("/").permitAll());
            // 순수 REST API 라면 formLogin 대신 .httpBasic(Customizer.withDefaults()) 또는 JWT 사용
        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(); // strength 기본 10, 운영은 12 권장
    }
}
```

- `@EnableWebSecurity`는 Spring Boot 자동설정 하에서 생략 가능하지만 명시하면 의도가 분명하다.
- 여러 필터체인이 필요하면 `SecurityFilterChain` 빈을 여러 개 만들고 `@Order` + `securityMatcher(...)`로 경로를 분리한다(예: `/api/**`는 JWT 무상태, 그 외는 폼 로그인).

## 3. 사용자 인증 (UserDetailsService / UserDetails)

인증 주체는 `UserDetailsService.loadUserByUsername`가 반환하는 `UserDetails`로 표현한다.

**InMemory (테스트/데모용):**
```java
@Bean
public UserDetailsService users(PasswordEncoder encoder) {
    UserDetails user = User.withUsername("user")
        .password(encoder.encode("password"))   // 반드시 인코딩된 값
        .roles("USER")                          // 내부적으로 ROLE_USER 로 저장됨
        .build();
    return new InMemoryUserDetailsManager(user);
}
```

**DB 기반 (실무 표준):**
```java
@Service
@RequiredArgsConstructor
public class CustomUserDetailsService implements UserDetailsService {
    private final MemberRepository memberRepository;

    @Override
    public UserDetails loadUserByUsername(String username) {
        Member m = memberRepository.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException("사용자 없음: " + username));
        return org.springframework.security.core.userdetails.User
            .withUsername(m.getUsername())
            .password(m.getPassword())          // DB에 이미 BCrypt로 인코딩된 값
            .authorities(m.getRoles().stream()  // "ROLE_ADMIN" 등
                .map(SimpleGrantedAuthority::new).toList())
            .build();
}
```

- **역할 vs 권한**: `hasRole("ADMIN")`는 내부적으로 `ROLE_ADMIN` 권한을 검사한다. `authorities(...)`에 직접 넣을 땐 `ROLE_` 접두를 붙이고, `roles(...)` 빌더/`hasRole`을 쓸 땐 접두를 붙이지 않는다(자동으로 붙음). 이 규칙을 섞으면 인가가 조용히 실패하니 일관되게 한다.
- `UserDetailsService` 빈을 등록하면 Spring Security가 자동으로 `DaoAuthenticationProvider`에 연결한다.

## 4. 폼 로그인·세션

```java
http
    .authorizeHttpRequests(auth -> auth
        .requestMatchers("/login", "/signup").permitAll()
        .anyRequest().authenticated())
    .formLogin(form -> form
        .loginPage("/login")                 // 커스텀 로그인 페이지(GET)
        .loginProcessingUrl("/login")        // 인증 처리 URL(POST) — 컨트롤러 불필요
        .usernameParameter("username")
        .passwordParameter("password")
        .defaultSuccessUrl("/", true)
        .failureUrl("/login?error").permitAll())
    .logout(logout -> logout
        .logoutUrl("/logout")
        .logoutSuccessUrl("/login?logout")
        .invalidateHttpSession(true)
        .deleteCookies("JSESSIONID"))
    .sessionManagement(session -> session
        .sessionFixation(sf -> sf.changeSessionId())  // 세션 고정 공격 방어(기본값)
        .maximumSessions(1));                          // 동시 세션 제한(선택)
```

- 세션 기반은 **CSRF를 유지**한다(기본 활성). 폼에 CSRF 토큰(`_csrf`)을 포함해야 POST가 통과한다.
- `sessionFixation().changeSessionId()`는 기본 동작으로, 로그인 성공 시 세션 ID를 교체해 세션 고정 공격을 막는다.

## 5. JWT·무상태(Stateless)

REST API는 세션 대신 매 요청에 토큰을 실어 인증한다. 세션을 쓰지 않도록 `STATELESS`로 설정.

```java
http
    .csrf(csrf -> csrf.disable())                       // 토큰 기반이면 CSRF 불필요
    .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
    .authorizeHttpRequests(auth -> auth
        .requestMatchers("/api/auth/**").permitAll()     // 로그인/회원가입
        .anyRequest().authenticated())
    .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);
```

**JWT 검증 필터(`OncePerRequestFilter`) 골격:**
```java
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    private final JwtTokenProvider tokenProvider;

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res,
                                    FilterChain chain) throws ServletException, IOException {
        String token = resolveToken(req);  // "Authorization: Bearer xxx" 파싱
        if (token != null && tokenProvider.validate(token)) {
            Authentication auth = tokenProvider.getAuthentication(token);
            SecurityContextHolder.getContext().setAuthentication(auth);
        }
        chain.doFilter(req, res);
    }
}
```

- 토큰 발급: 로그인 성공 시 서명된 JWT를 응답으로 반환. 검증: 필터에서 서명·만료를 확인하고 `SecurityContext`에 주입.
- 라이브러리: **`io.jsonwebtoken:jjwt`**(jjwt-api/impl/jackson) 또는 **Nimbus JOSE JWT**. Resource Server로 갈 경우 `spring-boot-starter-oauth2-resource-server` + `oauth2ResourceServer(oauth2 -> oauth2.jwt(...))`도 표준 옵션.
- 서명키는 **환경변수/시크릿 매니저**로 주입. HS256이면 최소 256bit(32바이트) 이상의 키를 사용한다.
- 완전한 provider/발급 예제는 `references/security-guide.md` 참고.

## 6. 인가

**URL 기반 (필터체인):**
```java
.authorizeHttpRequests(auth -> auth
    .requestMatchers(HttpMethod.GET, "/api/posts/**").permitAll()
    .requestMatchers(HttpMethod.POST, "/api/posts/**").hasRole("USER")
    .requestMatchers("/api/admin/**").hasRole("ADMIN")
    .requestMatchers("/api/**").hasAnyRole("USER", "ADMIN")
    .anyRequest().authenticated())
```

**메서드 보안:**
```java
@Configuration
@EnableMethodSecurity   // prePostEnabled 는 기본 true
public class MethodSecurityConfig { }
```
```java
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long id) { ... }

@PreAuthorize("hasRole('ADMIN') or #username == authentication.name")   // 본인 또는 관리자
public UserDto getProfile(String username) { ... }

@PostAuthorize("returnObject.owner == authentication.name")             // 반환 후 검사
public Document getDocument(Long id) { ... }
```

- 규칙은 **좁은 경로 → 넓은 경로** 순으로 배치한다. `anyRequest()`는 항상 마지막.
- `@EnableMethodSecurity`는 `@PreAuthorize`/`@PostAuthorize`(prePostEnabled)를 켠다. 구버전 `@EnableGlobalMethodSecurity`는 사용하지 않는다.

## 7. CORS·CSRF

| 유형 | CSRF | CORS |
|------|------|------|
| REST/무상태(JWT·토큰) | **비활성**(`csrf.disable()`) | 프런트 도메인 명시 허용 |
| 세션 기반 웹앱 | **유지**(기본 활성) | 보통 동일 출처라 불필요 |

```java
http
    .cors(cors -> cors.configurationSource(corsConfigurationSource()))
    .csrf(csrf -> csrf.disable());   // 토큰 기반 REST 에서만

@Bean
CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration c = new CorsConfiguration();
    c.setAllowedOrigins(List.of("https://app.example.com"));  // 와일드카드 * 지양
    c.setAllowedMethods(List.of("GET","POST","PUT","DELETE","OPTIONS"));
    c.setAllowedHeaders(List.of("Authorization","Content-Type"));
    c.setAllowCredentials(true);                              // 쿠키/인증정보 허용 시
    UrlBasedCorsConfigurationSource s = new UrlBasedCorsConfigurationSource();
    s.registerCorsConfiguration("/**", c);
    return s;
}
```

- `setAllowCredentials(true)`와 `allowedOrigins("*")`는 **동시 사용 불가**. 자격증명을 허용하면 출처를 명시해야 한다(`allowedOriginPatterns` 사용 가능).
- CSRF를 끄는 건 **무상태 토큰 인증일 때만** 정당하다. 세션+쿠키 앱에서 CSRF를 끄면 취약해진다.

## 8. 예외 처리

REST는 리다이렉트 대신 **401/403 JSON**을 반환한다.

```java
http.exceptionHandling(ex -> ex
    .authenticationEntryPoint((req, res, e) -> {          // 미인증 → 401
        res.setStatus(401);
        res.setContentType("application/json;charset=UTF-8");
        res.getWriter().write("{\"error\":\"UNAUTHORIZED\"}");
    })
    .accessDeniedHandler((req, res, e) -> {               // 권한부족 → 403
        res.setStatus(403);
        res.setContentType("application/json;charset=UTF-8");
        res.getWriter().write("{\"error\":\"FORBIDDEN\"}");
    }));
```

- **401 Unauthorized** = 인증 안 됨(로그인 필요), **403 Forbidden** = 인증됐으나 권한 없음. 구분해서 응답한다.
- 세션 웹앱은 기본 동작(로그인 페이지 리다이렉트)을 그대로 두는 편이 자연스럽다.

## 9. 체크리스트 (운영)

- [ ] `WebSecurityConfigurerAdapter`·`antMatchers`·`.and()` 체이닝을 쓰지 않았다(전부 제거/폐기 API).
- [ ] 비밀번호는 `PasswordEncoder`(BCrypt)로 인코딩해 저장한다. 평문/약한 해시(MD5·SHA1) 금지.
- [ ] JWT 서명키·DB 비번 등 시크릿은 **환경변수/외부 설정**으로 주입(하드코딩·저장소 커밋 금지).
- [ ] 무상태 REST면 `STATELESS` + CSRF 비활성 + CORS 명시, 세션 앱이면 CSRF 유지.
- [ ] 인가 규칙이 좁은→넓은 순으로 정렬되고 `anyRequest()`가 마지막이다.
- [ ] `hasRole`/`roles`(접두 자동)와 `authorities`(접두 수동)의 `ROLE_` 규칙을 일관되게 지켰다.
- [ ] 로그인 성공 시 세션 고정 보호(`changeSessionId`)가 켜져 있다(세션 앱).
- [ ] REST 예외를 401/403 JSON으로 반환하고, 스택트레이스/민감정보를 응답에 노출하지 않는다.
- [ ] 운영 BCrypt strength ≥ 12, JWT 만료(exp) 설정, HTTPS 강제.
