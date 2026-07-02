# Spring Security 6 심화 가이드

대상: Spring Boot 3.5.x · Spring Security 6.x · Java 17 · Jakarta.
모든 예제는 **최신 API만** 사용한다(`SecurityFilterChain` 빈, 람다 DSL, `requestMatchers`). `WebSecurityConfigurerAdapter`·`antMatchers`는 쓰지 않는다.

목차
1. 완전한 JWT 인증 예제 (설정 + 필터 + 토큰 provider + 로그인 컨트롤러)
2. 폼 로그인 완전 예제
3. 메서드 보안 예제
4. CORS 설정
5. 보안 주의사항

---

## 1. 완전한 JWT 인증 예제

의존성(Gradle):
```groovy
implementation 'org.springframework.boot:spring-boot-starter-security'
implementation 'io.jsonwebtoken:jjwt-api:0.12.6'
runtimeOnly    'io.jsonwebtoken:jjwt-impl:0.12.6'
runtimeOnly    'io.jsonwebtoken:jjwt-jackson:0.12.6'
```

`application.yml` (시크릿은 환경변수로 주입):
```yaml
jwt:
  secret: ${JWT_SECRET}         # 최소 32바이트(256bit) 이상의 Base64 또는 원문
  access-token-validity-ms: 1800000   # 30분
```

### 1-1. SecurityConfig

```java
package com.example.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtAuthenticationFilter;
    private final JwtAccessDeniedHandler accessDeniedHandler;
    private final JwtAuthenticationEntryPoint authenticationEntryPoint;

    public SecurityConfig(JwtAuthenticationFilter jwtAuthenticationFilter,
                          JwtAccessDeniedHandler accessDeniedHandler,
                          JwtAuthenticationEntryPoint authenticationEntryPoint) {
        this.jwtAuthenticationFilter = jwtAuthenticationFilter;
        this.accessDeniedHandler = accessDeniedHandler;
        this.authenticationEntryPoint = authenticationEntryPoint;
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .cors(cors -> {})   // corsConfigurationSource 빈 자동 사용
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/login", "/api/auth/signup").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/public/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint(authenticationEntryPoint)
                .accessDeniedHandler(accessDeniedHandler))
            .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);   // 운영 strength 12
    }

    // 로그인 시 자격증명 검증에 사용
    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration cfg) throws Exception {
        return cfg.getAuthenticationManager();
    }
}
```

### 1-2. JwtTokenProvider (발급·검증·인증객체 생성)

```java
package com.example.security;

import io.jsonwebtoken.*;
import io.jsonwebtoken.security.Keys;
import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.stereotype.Component;

import javax.crypto.SecretKey;
import java.nio.charset.StandardCharsets;
import java.util.*;
import java.util.stream.Collectors;

@Component
public class JwtTokenProvider {

    private final String secret;
    private final long validityMs;
    private SecretKey key;

    public JwtTokenProvider(
            @Value("${jwt.secret}") String secret,
            @Value("${jwt.access-token-validity-ms}") long validityMs) {
        this.secret = secret;
        this.validityMs = validityMs;
    }

    @PostConstruct
    void init() {
        // 키는 최소 256bit. 짧으면 예외 발생하므로 충분한 길이의 시크릿을 주입한다.
        this.key = Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
    }

    /** 로그인 성공 후 토큰 발급 */
    public String createToken(String username, Collection<? extends GrantedAuthority> authorities) {
        Date now = new Date();
        Date expiry = new Date(now.getTime() + validityMs);
        String roles = authorities.stream()
                .map(GrantedAuthority::getAuthority)
                .collect(Collectors.joining(","));
        return Jwts.builder()
                .subject(username)
                .claim("roles", roles)
                .issuedAt(now)
                .expiration(expiry)
                .signWith(key)
                .compact();
    }

    /** 서명·만료 검증 */
    public boolean validate(String token) {
        try {
            Jwts.parser().verifyWith(key).build().parseSignedClaims(token);
            return true;
        } catch (JwtException | IllegalArgumentException e) {
            return false;   // 만료/위변조/형식오류
        }
    }

    /** 토큰에서 인증객체 복원 */
    public Authentication getAuthentication(String token) {
        Claims claims = Jwts.parser().verifyWith(key).build()
                .parseSignedClaims(token).getPayload();
        String roles = claims.get("roles", String.class);
        List<GrantedAuthority> authorities = (roles == null || roles.isBlank())
                ? List.of()
                : Arrays.stream(roles.split(","))
                    .map(SimpleGrantedAuthority::new)
                    .collect(Collectors.toList());
        UserDetails principal = User.withUsername(claims.getSubject())
                .password("")            // 토큰 기반이라 비번 불필요
                .authorities(authorities)
                .build();
        return new UsernamePasswordAuthenticationToken(principal, token, authorities);
    }
}
```

### 1-3. JwtAuthenticationFilter (OncePerRequestFilter)

```java
package com.example.security;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;
import org.springframework.util.StringUtils;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private static final String HEADER = "Authorization";
    private static final String PREFIX = "Bearer ";

    private final JwtTokenProvider tokenProvider;

    public JwtAuthenticationFilter(JwtTokenProvider tokenProvider) {
        this.tokenProvider = tokenProvider;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {
        String token = resolveToken(request);
        if (token != null && tokenProvider.validate(token)) {
            Authentication auth = tokenProvider.getAuthentication(token);
            SecurityContextHolder.getContext().setAuthentication(auth);
        }
        filterChain.doFilter(request, response);   // 인증 실패해도 체인 진행 → EntryPoint가 401 처리
    }

    private String resolveToken(HttpServletRequest request) {
        String bearer = request.getHeader(HEADER);
        if (StringUtils.hasText(bearer) && bearer.startsWith(PREFIX)) {
            return bearer.substring(PREFIX.length());
        }
        return null;
    }
}
```

### 1-4. 예외 처리 핸들러 (401/403 JSON)

```java
package com.example.security;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.security.web.access.AccessDeniedHandler;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
class JwtAuthenticationEntryPoint implements AuthenticationEntryPoint {
    @Override
    public void commence(HttpServletRequest req, HttpServletResponse res,
                         AuthenticationException ex) throws IOException {
        res.setStatus(HttpServletResponse.SC_UNAUTHORIZED);   // 401
        res.setContentType("application/json;charset=UTF-8");
        res.getWriter().write("{\"error\":\"UNAUTHORIZED\",\"message\":\"인증이 필요합니다.\"}");
    }
}

@Component
class JwtAccessDeniedHandler implements AccessDeniedHandler {
    @Override
    public void handle(HttpServletRequest req, HttpServletResponse res,
                       AccessDeniedException ex) throws IOException {
        res.setStatus(HttpServletResponse.SC_FORBIDDEN);      // 403
        res.setContentType("application/json;charset=UTF-8");
        res.getWriter().write("{\"error\":\"FORBIDDEN\",\"message\":\"접근 권한이 없습니다.\"}");
    }
}
```

### 1-5. 로그인 컨트롤러 (토큰 발급)

```java
package com.example.auth;

import com.example.security.JwtTokenProvider;
import org.springframework.security.authentication.*;
import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/auth")
public class AuthController {

    private final AuthenticationManager authenticationManager;
    private final JwtTokenProvider tokenProvider;

    public AuthController(AuthenticationManager authenticationManager,
                          JwtTokenProvider tokenProvider) {
        this.authenticationManager = authenticationManager;
        this.tokenProvider = tokenProvider;
    }

    public record LoginRequest(String username, String password) {}
    public record TokenResponse(String accessToken) {}

    @PostMapping("/login")
    public TokenResponse login(@RequestBody LoginRequest req) {
        // UserDetailsService + PasswordEncoder 로 자격증명 검증
        Authentication auth = authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(req.username(), req.password()));
        String token = tokenProvider.createToken(auth.getName(), auth.getAuthorities());
        return new TokenResponse(token);
    }
}
```

`UserDetailsService`(DB 조회) 구현체가 빈으로 있으면 `AuthenticationManager`가 자동으로 이를 사용해 검증한다(SKILL.md 3절 참고).

---

## 2. 폼 로그인 완전 예제 (세션 기반)

```java
package com.example.security;

import org.springframework.context.annotation.*;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class FormLoginSecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/login", "/signup", "/css/**", "/js/**", "/images/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .formLogin(form -> form
                .loginPage("/login")               // GET: 커스텀 로그인 뷰
                .loginProcessingUrl("/login")      // POST: 스프링이 처리(컨트롤러 불필요)
                .usernameParameter("username")
                .passwordParameter("password")
                .defaultSuccessUrl("/home", true)
                .failureUrl("/login?error").permitAll())
            .logout(logout -> logout
                .logoutUrl("/logout")
                .logoutSuccessUrl("/login?logout")
                .invalidateHttpSession(true)
                .deleteCookies("JSESSIONID").permitAll())
            .rememberMe(rm -> rm
                .key("change-me-in-prod")          // 운영은 환경변수로
                .tokenValiditySeconds(60 * 60 * 24 * 14))   // 2주
            .sessionManagement(session -> session
                .sessionFixation(sf -> sf.changeSessionId())
                .maximumSessions(1)
                .maxSessionsPreventsLogin(false));   // 새 로그인 시 기존 세션 만료
            // CSRF는 기본 활성 유지 — 세션 앱이므로 폼에 _csrf 토큰 포함 필요
        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);
    }
}
```

로그인 뷰(Thymeleaf)에서 CSRF 토큰 포함(스프링 시큐리티 자동 주입):
```html
<form th:action="@{/login}" method="post">
    <input type="text" name="username"/>
    <input type="password" name="password"/>
    <!-- Thymeleaf + Spring Security 통합 시 _csrf 자동 삽입. 순수 HTML이면 아래 hidden 추가 -->
    <input type="hidden" th:name="${_csrf.parameterName}" th:value="${_csrf.token}"/>
    <button type="submit">로그인</button>
</form>
```

---

## 3. 메서드 보안 예제

```java
@Configuration
@EnableMethodSecurity   // @PreAuthorize/@PostAuthorize 활성 (prePostEnabled 기본 true)
public class MethodSecurityConfig { }
```

```java
@Service
public class DocumentService {

    @PreAuthorize("hasRole('ADMIN')")
    public void deleteAll() { ... }

    // 본인 또는 관리자만 조회
    @PreAuthorize("hasRole('ADMIN') or #username == authentication.name")
    public UserDto getProfile(String username) { ... }

    // 반환 객체의 소유자와 현재 사용자가 일치해야 반환
    @PostAuthorize("returnObject.owner == authentication.name")
    public Document getDocument(Long id) { ... }

    // 파라미터 컬렉션 필터링
    @PreAuthorize("hasRole('USER')")
    @PostFilter("filterObject.visible or filterObject.owner == authentication.name")
    public List<Document> listDocuments() { ... }
}
```

- 커스텀 권한 로직이 복잡하면 빈 참조로 뺀다: `@PreAuthorize("@authz.canEdit(#id, authentication)")` — `authz`는 스프링 빈.
- 메서드 보안은 프록시 기반이라 **같은 클래스 내부 호출(self-invocation)에는 적용되지 않는다**. 주의.

---

## 4. CORS 설정

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

import java.util.List;

@Configuration
public class CorsConfig {

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of(
                "https://app.example.com",
                "http://localhost:3000"));        // 개발용
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("Authorization", "Content-Type", "Accept"));
        config.setExposedHeaders(List.of("Authorization"));   // 클라가 읽어야 할 응답 헤더
        config.setAllowCredentials(true);         // 쿠키/자격증명 허용
        config.setMaxAge(3600L);                  // preflight 캐시(초)

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);
        return source;
    }
}
```

`SecurityFilterChain`에서 `.cors(cors -> {})`(또는 `.cors(Customizer.withDefaults())`)로 위 빈이 연결된다.

주의:
- `setAllowCredentials(true)`일 때 `setAllowedOrigins(List.of("*"))`는 **금지**(런타임 예외). 와일드카드가 필요하면 `setAllowedOriginPatterns(List.of("https://*.example.com"))`을 쓴다.
- CORS는 **브라우저 정책**이다. 서버 간 호출/`curl`에는 적용되지 않으므로, `curl` 200으로 CORS 정상 여부를 판단하지 말고 실제 브라우저에서 확인한다.

---

## 5. 보안 주의사항

### 시크릿 관리
- JWT 서명키, DB 비밀번호, rememberMe 키, OAuth secret 등은 **환경변수·시크릿 매니저**로 주입한다. 소스/저장소에 하드코딩·커밋 금지.
- `application-*.properties`에 실제 시크릿을 넣지 말고 `${JWT_SECRET}` 형태 placeholder만 둔다. 시크릿 파일은 `.gitignore` 처리.
- HS256 대칭키는 최소 256bit(32바이트). 노출 시 즉시 rotate(교체)한다. 비대칭(RS256)이면 개인키를 안전히 보관.

### 비밀번호 (BCrypt)
- 항상 `PasswordEncoder`로 인코딩. **평문/MD5/SHA-1 금지**.
- BCrypt **strength(cost)**: 기본 10, 운영 12 권장. 값이 클수록 안전하지만 로그인 지연이 커진다(12는 대략 수백 ms). 하드웨어에 맞춰 조정.
- 저장은 인코딩된 값만. 검증은 `passwordEncoder.matches(raw, encoded)`(직접 비교 금지).
- 인코더 마이그레이션이 필요하면 `DelegatingPasswordEncoder`(`{bcrypt}` 접두 방식)로 다중 알고리즘을 지원한다.

### JWT 운영
- **만료(exp) 필수**. 액세스 토큰은 짧게(15~30분), 필요하면 리프레시 토큰을 별도 저장소(서버·Redis)로 관리.
- 로그아웃/탈취 대응이 중요하면 **블랙리스트/짧은 만료 + 리프레시** 전략을 쓴다(순수 JWT는 서버 측 무효화가 어렵다).
- `alg:none` 수용 금지 — `verifyWith(key)`로 서명을 반드시 검증(위 예제는 안전).
- 토큰은 로그·URL 쿼리스트링에 남기지 않는다. 헤더(`Authorization: Bearer`)로 전달.

### 전송·기타
- 운영은 **HTTPS 강제**(HSTS). 쿠키는 `Secure`·`HttpOnly`·`SameSite` 설정.
- 무상태 REST가 아니면 **CSRF를 끄지 않는다**. 끄는 것은 토큰 인증일 때만 정당.
- 예외 응답에 스택트레이스·SQL·내부 경로 등 **민감정보를 노출하지 않는다**.
- 인가 실패는 401(미인증)과 403(권한없음)을 구분해 응답한다.
