.env파일
```env
# 사내 SSL 인터셉트(자체 서명 CA) 환경 대응 — google-genai/httpx가 사용 
# 생성 방법: powershell scripts/extract-ca-bundle.ps1 -OutPath C:\Users\<user>\company-ca.pem 
SSL_CERT_FILE=
```

-> 사내망에서 HTTPS 통신할 때 사용하는 사내 인증서(CA) 를 라이브러리들이 신뢰하도록 지정

* 회사 보안장비(프록시/SSL 인터셉트)가 HTTPS를 중간에서 복호화함
* 그래서 외부 사이트 인증서 대신 “회사 자체 서명 인증서”로 다시 암호화됨
* 일반 Python HTTPS 라이브러리는 이 인증서를 못 믿어서 SSL 오류 발생
* 그래서 SSL_CERT_FILE 로 “회사 CA 인증서 묶음(pem)” 경로를 직접 지정하는 것