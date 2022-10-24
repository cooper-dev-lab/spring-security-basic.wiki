# Spring-security-Architecture

> References : Spring security docs
https://docs.spring.io/spring-security/reference/6.0.0-RC1/servlet/architecture.html

## 0. Spring Security Architecture

<img width="500" alt="image" src="https://user-images.githubusercontent.com/48561660/195978180-30fd6734-131d-495f-b6d9-6270bb121e19.png">

1. 스프링 시큐리티는 서블릿 필터 기반하여 동작한다. 


- **DelegatingFilterProxy** : Filter 인터페이스를 구현하는 Spring 관리 빈에 위임하는 표준 서블릿 필터용 프록시.
- **FilterChainProxy** : SecurityFilterChain 을 통해 많은 `Filter` 인스턴스들이 역할을 위임하는 필터.
- **SecurityFilterChain** : 요청에 따라 `Security Filter` 를 호출을 결정하는데 사용된다.   
- **SecurityFilter** : `SecurityFilterChain` 에 소속된 필터이다. `SecuityFilter` 는 빈으로 등록된다. (DelegatingFilterProxy 아님) 
  - SecurityFilterChain 으로 등록하면 빈으로 관리되기 때문에 디버깅하기 쉽다.

<br>

## 1. Filter

```java
package javax.servlet;

import java.io.IOException;

public interface Filter {
    
    public default void init(FilterConfig filterConfig) throws ServletException {}
    
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException;

    public default void destroy() {}

}
```

1. Spring Security 의 인증, 인가에 관한 로직을 Servlet Filter 를 기반으로 동작하고 있다.
2. `javax.servlet.Filter` 는 **(1) HttpServletRequest, HttpResponse 수정**, **(2) 하위 필터 호출 여부 또는 서블릿 호출 여부를 결정**과 같은 작업을 할 수 있다.
3. `javax.servlet.Filter` 는 필터 순서가 중요하므로 순서에 대해 신경을 써야 한다.
4. `javax.servlet.Filter` 는 빈 관리 대상이 아니다.

<br>

## 2. DelegatingFilterProxy

<img width="1217" alt="image" src="https://user-images.githubusercontent.com/48561660/197494386-0772b816-40b8-43f3-bb45-dd9e3b9b1dc2.png">

1. ApplicationContext 와 ServletContext 가교 역할을 하는 `javax.servlet.Filter` 구현체이다. javax.servlet.Filter 는 Spring Bean 을 인식할 수 없기 떄문에 DelegatingFilterProxy 를 선언하고 실제 비즈니스 로직은 빈 필터(BeanFilter) 에 역할을 위임한다.
2. `DelegatingFilterProxy` 을 사용하면 FilterBean의 호출 시점할 때까지 지연할 수 있는 장점이 있다. 이는 컨테이너가 시작되기 전에 필터 인스턴스를 등록해야 하기 때문에 중요합니다 Spring은 일반적으로 `ContextLoaderListener` 를 사용하여 Filter 인스턴스를 등록해야 할 때까지 수행되지 않는 Spring Bean을 로드한다.(아직은 잘 모르겠음.)

<br>

## 3. FilterChainProxy
```java
package org.springframework.security.web;

...

public class FilterChainProxy extends GenericFilterBean {
    
    private List<SecurityFilterChain> filterChains;

	@Override
	public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
			throws IOException, ServletException {
		boolean clearContext = request.getAttribute(FILTER_APPLIED) == null;
		if (!clearContext) {
			doFilterInternal(request, response, chain);
			return;
		}
		try {
			request.setAttribute(FILTER_APPLIED, Boolean.TRUE);
			doFilterInternal(request, response, chain);
		}
		catch (Exception ex) {
			Throwable[] causeChain = this.throwableAnalyzer.determineCauseChain(ex);
			Throwable requestRejectedException = this.throwableAnalyzer
					.getFirstThrowableOfType(RequestRejectedException.class, causeChain);
			if (!(requestRejectedException instanceof RequestRejectedException)) {
				throw ex;
			}
			this.requestRejectedHandler.handle((HttpServletRequest) request, (HttpServletResponse) response,
					(RequestRejectedException) requestRejectedException);
		}
		finally {
			SecurityContextHolder.clearContext();
			request.removeAttribute(FILTER_APPLIED);
		}
	}

    ...
    
	private void doFilterInternal(ServletRequest request, ServletResponse response, FilterChain chain)
		throws IOException, ServletException {
	FirewalledRequest firewallRequest = this.firewall.getFirewalledRequest((HttpServletRequest) request);
	HttpServletResponse firewallResponse = this.firewall.getFirewalledResponse((HttpServletResponse) response);
	List<Filter> filters = getFilters(firewallRequest);
	if (filters == null || filters.size() == 0) {
		if (logger.isTraceEnabled()) {
			logger.trace(LogMessage.of(() -> "No security for " + requestLine(firewallRequest)));
		}
		firewallRequest.reset();
		chain.doFilter(firewallRequest, firewallResponse);
		return;
	}
	if (logger.isDebugEnabled()) {
		logger.debug(LogMessage.of(() -> "Securing " + requestLine(firewallRequest)));
	}
	VirtualFilterChain virtualFilterChain = new VirtualFilterChain(firewallRequest, chain, filters);
	virtualFilterChain.doFilter(firewallRequest, firewallResponse);
}

}
```

1. SecurityFilterChain 리스트에게 역할을 위임하는 프록시이며, Spring Bean 이다.
2. DelegatingFilterProxy 에 래핑되어 있다.

<br>

## 4. SecurityFilterChain

<img width="707" alt="image" src="https://user-images.githubusercontent.com/48561660/197505108-020c3574-5e99-4642-be5d-f63039791923.png">

- 해당 요청에 적용되는지 여부를 결정하기 위해 HttpServletRequest 와 일치시킬 수 있는 필터 체인을 정의한다.
- 가장 기본적인 `SecurityFilterChain` 에는 `DefaultSecurityFileterChain` 이 존재한다.

  - SecurityFilterChain 으로 등록하면 빈으로 관리되기 때문에 디버깅하기 쉽다.
  <details>
  <summary>Security Filter 순서</summary>

  - ForceEagerSessionCreationFilter
  - ChannelProcessingFilter
  - WebAsyncManagerIntegrationFilter
  - SecurityContextPersistenceFilter
  - HeaderWriterFilter
  - CorsFilter
  - CsrfFilter
  - LogoutFilter
  - OAuth2AuthorizationRequestRedirectFilter
  - Saml2WebSsoAuthenticationRequestFilter
  - X509AuthenticationFilter
  - AbstractPreAuthenticatedProcessingFilter
  - CasAuthenticationFilter
  - OAuth2LoginAuthenticationFilter
  - Saml2WebSsoAuthenticationFilter
  - `UsernamePasswordAuthenticationFilter`
  - OpenIDAuthenticationFilter
  - DefaultLoginPageGeneratingFilter
  - DefaultLogoutPageGeneratingFilter
  - ConcurrentSessionFilter
  - DigestAuthenticationFilter
  - BearerTokenAuthenticationFilter
  - `BasicAuthenticationFilter`
  - RequestCacheAwareFilter
  - SecurityContextHolderAwareRequestFilter
  - JaasApiIntegrationFilter
  - RememberMeAuthenticationFilter
  - AnonymousAuthenticationFilter
  - OAuth2AuthorizationCodeGrantFilter
  - SessionManagementFilter
  - `ExceptionTranslationFilter`
  - `FilterSecurityInterceptor`
  - SwitchUserFilter
</details>


### (1) DefaultSecurityFilterChain

```java
package org.springframework.security.web;

...

public final class DefaultSecurityFilterChain implements SecurityFilterChain {

	private final RequestMatcher requestMatcher;

	private final List<Filter> filters;

	@Override
	public List<Filter> getFilters() {
		return this.filters;
	}

	@Override
	public boolean matches(HttpServletRequest request) {
		return this.requestMatcher.matches(request);
	}

}
```

1. SecurityFilterChain 기본 구현체
2. 필드를 확인해보면 해당 SecurityFilterChain 을 수행 여부를 확인하기 위해  `RequestMatcher` 가 필드로 할당되어 있다.
3. 위에서 언급한 URL 우선 일치하는 SecurityFilterChain 이 호출된다. 관련된 코드는 **WebSecurity.performBuild()** 메서드 에서 처리된다.
4. DefaultFilterChain 의 SecurityFilter 들

<img width="401" alt="image" src="https://user-images.githubusercontent.com/48561660/197401386-3f87db07-b54d-4d4e-9a60-10e91135a8ee.png">

<br>

## 5. Handling Security Exceptions

![image](https://user-images.githubusercontent.com/48561660/195985175-3b75daba-9d3e-41a9-acb5-f7ff456c60bb.png)

1. SecurityFilterChain 에 ExceptionTranslationFilter 은 다른 application logic 을 호출하기 위해 
   FilterChain.doFilter(request, response) 을 실행한다.
2. 사용자가 인증되지 않았거나 AuthenticationException 을 반환하는 경우,
   1. SecurityContextHolder 가 지워진다.
   2. HttpServletRequest 는 RequestCache 에 저장된다. 사용자가 성공적으로 인증되면 RequestCache 를 사용하여 원래 요청을 재생한다.
   3. `AuthenticationEntryPoint` 를 사용하여 클라이언트에서 자격 증명을 요청한다. 예를 들어 로그인 페이지로 리디렉션하거나 WWW-Authenticate 헤더를 보낼 수 있다.
3. 그렇지 않으면 `AccessDeniedException` 이면 액세스가 거부됩니다. `AccessDeniedHandler` 는 액세스 거부를 처리하기 위해 호출한다.

- (application 이 AccessDeniedException 또는 AuthenticationException 을 던지지 않으면 ExceptionTranslationFilter 는 아무 작업도 수행하지 않는다!!)