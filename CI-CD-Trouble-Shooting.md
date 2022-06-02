# CI/CD Troble Shooting

***

![image](https://user-images.githubusercontent.com/101084941/170808999-541b5378-8c41-4fe2-bf9d-45e14c13fa0c.png)


## 1. Health_check failed
* 문제상황 : CodeDeploy 실행중 health_check에서 TimedOut이 뜨며 완료되지 못하는 상황.
* 해결방안 : 로그인을 위해 JWT 토큰을 사용중이였으나, health_check 중에 실행되는 코드의 Url에 대해서 Spring Security에서 skipPath를 통해 접근권한을 허용하여 문제해결.

## 2. ID, PW 노출
* 문제상황 : 자동배포를 위해서는 환경설정 파일이 함께 Git에 업로드 되어야 하는데, 환경설정 파일에는 S3및 DB의 ID,PW 값이 노출되는 상황.
* 해결방안 : JASYPT 암호화를 통해 노출되면 안되는 값들에 대해 암호화를 진행하고, EC2의 환경변수에서 CodeDeploy에서 읽을수 있도록 환경변수를 설정해주며 문제해결.