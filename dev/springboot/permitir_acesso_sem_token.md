# Para deixar uma aplicação com configuração para aceitar alguma url acessar sem necessidade do token

1. Criar classe de configuração

exemplo:
package br.com.cpqd.bm4e.applications.lgpd.config;
import br.com.cpqd.bm4e.utils.security.configuration.RequestMatcherImpl;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.web.util.matcher.RequestMatcher;

import java.util.List;

@Configuration
public class Config {

    @Value("${bm4e.lgpd.matcher}")
    private String matcher;

    @Bean
    public RequestMatcher requestMatcher() {
        return new RequestMatcherImpl(
                List.of(matcher, matcher + "/**")
        );
    }
}

2. criar a variável no yaml

bm4e:
  lgpd:
    downloadBaseUrl: ${API_CONTAINER_BM4E_LGPD_DOWNLOAD_BASE_URL}
    matcher: ${API_CONTAINER_BM4E_LGPD_MATCHER}