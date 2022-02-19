## 키보드의 Ctrl키를 누른 상태에서 마우스 가운데의 휠을 조작하여 브라우저 크기를 확대한 다음 보는 것을 추천드립니다. (대략 130% ~ 200% 추천)

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_add_value_change_seq/슬라이드0.PNG?raw=true)

* Pentaho CE 9.2 버전(PDI)을 설치하면 기본 제공되는 샘플 예제에 대한 설명입니다. 
  * Generate Row - basic.ktr 파일 관련 설명입니다.
  * Input 카테고리의 Generate rows Step의 기능과, 다른 Step에서도 보편적으로 사용되는 필드 설정란에 대한 설명이 주입니다.

* 각 과정을 캡쳐하고 편집한 슬라이드 이미지들과 부연 설명을 위한 텍스트가 주 내용입니다.
* 처음에 이미지를 하나 표출하고 그 아래에 설명이 있는 식으로 작성하였으니 참고 바랍니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_add_value_change_seq/슬라이드1.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_add_value_change_seq/슬라이드2.PNG?raw=true)
* Pentaho CE 버전을 PDI만 설치하면 data-integration이라는 폴더가 생기며 그 안에 samples 폴더를 살펴보시면 됩니다.
* Pentaho EE 버전은 Pentaho/design-tools/ 디렉토리 안에 data-integration이라는 폴더가 생기며 이 안에 동일하게 samples 폴더가 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_add_value_change_seq/슬라이드3.PNG?raw=true)

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_add_value_change_seq/슬라이드4.PNG?raw=true)

* Generate rows Step을 통해 데이터 Row를 생성하고 그 값을 Dummy Step에 있는 그대로 적재하는 샘플입니다.
* 다른 샘플 예제에서도 이 두 Step을 각각 테스트 데이터 생성용 & 실행 결과 적재용으로 많이 활용합니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_add_value_change_seq/슬라이드5.PNG?raw=true)
* 기본 내장 Sample 예제는 이미 완성된 Sample들을 제공하므로 바로 실행하여 결과를 살펴볼 수 있습니다.
* 이 Sample은 Generate rows에 어떤 설정을 입력하였을때 어떤 값이 나오는지 살펴볼 수 있게끔 구성되어있습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_add_value_change_seq/슬라이드6.PNG?raw=true)
* 세부 설정을 위에서부터 살펴보겠습니다.
* Step 편집창의 '제한' 설정은 이 Step을 통해 생성해낼 데이터 Row의 개수를 의미합니다.
* 현재 이 설정값이 10으로 되어있기 때문에 결과 데이터셋에 Row가 10개 생성된 것입니다.
<br/>

<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_add_value_change_seq/슬라이드7.PNG">

* 필드 관련 설정 같은 경우엔 현재 예제에서 적용된 설정들만 정리해놓았습니다.
* 이 필드 관련 설정은 다른 Step에서도 동일하거나 유사한 형태로 사용됩니다.
* 이 설정값을 어떻게 입력하느냐에 따라 다른 데이터가 생성되게 됩니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_add_value_change_seq/슬라이드8.PNG?raw=true)

<br/>
계속해서 Pentaho의 기본 샘플에 대한 소개 컨텐츠를 만들어나가도록 하겠습니다.

더 자세한 설명이 필요하시면 해당 예제를 설명한 영상을 참고하여 주십시요 (수정중)