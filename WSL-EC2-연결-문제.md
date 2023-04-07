### 문제 상황
> wsl로 ec2를 연결하려고 하였을 때 문제 상황 발생
> 
> 
> ![Untitled (3)](https://user-images.githubusercontent.com/70558461/230582924-d1617a5c-b183-4717-9457-6640d8744440.png)
> 
> - PUTTY가 아닌 .pem 키페어를 받아 wsl로 ec2를 연결하려 하였으나 bad permissions: public key가 발생함

### 문제 해결

> 문제 해결 방법
> 
> ![Untitled (1)](https://user-images.githubusercontent.com/70558461/230582803-924a7041-60fa-4ad9-aa36-395c621db817.png)
> - root 계정으로 .pem 파일의 권한을 변경함
> 
>![Untitled (2)](https://user-images.githubusercontent.com/70558461/230582843-35c33b13-2483-457c-9cd9-2817b0e02022.png)