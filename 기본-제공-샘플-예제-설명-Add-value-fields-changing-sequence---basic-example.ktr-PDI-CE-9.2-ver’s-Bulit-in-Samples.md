## 키보드의 Ctrl키를 누른 상태에서 마우스 가운데의 휠을 조작하여 브라우저 크기를 확대한 다음 보는 것을 추천드립니다. (대략 130% ~ 200% 추천)

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_add_value_change_seq/슬라이드0.PNG?raw=true)

* Pentaho CE 9.2 버전(PDI)을 설치하면 기본 제공되는 샘플 예제에 대한 설명입니다. 
  * Add value fields changing sequence - basic example.ktr 파일 관련 설명입니다.
  * Add value fields changing sequence Step의 기능 설명이 주입니다.

* 각 과정을 캡쳐하고 편집한 슬라이드 이미지들과 부연 설명을 위한 텍스트가 주 내용입니다.
* 처음에 이미지를 하나 표출하고 그 아래에 설명이 있는 식으로 작성하였으니 참고 바랍니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_add_value_change_seq/슬라이드1.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_add_value_change_seq/슬라이드2.PNG?raw=true)
* Pentaho CE 버전을 PDI만 설치하면 data-integration이라는 폴더가 생기며 그 안에 samples 폴더를 살펴보시면 됩니다.
* Pentaho EE 버전은 Pentaho/design-tools/ 디렉토리 안에 data-integration이라는 폴더가 생기며 이 안에 동일하게 samples 폴더가 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_add_value_change_seq/슬라이드3.PNG?raw=true)

* Data grid Step을 통해 데이터를 하드코딩한 다음 Add value fields changing sequence Step으로 처리하는 로직입니다.
* 인입된 데이터의 필드값을 체크하면서 시퀀스를 추가하는 로직입니다.
* 단순히 시퀀스값을 추가하는 것이 아니라, 특정 데이터 필드의 값을 체크하면서 시퀀스를 추가하는 기능입니다.
* 시퀀스 관련 설명은 아래 장표에 짧게 정리해놓았으니 참고바랍니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_add_value_change_seq/슬라이드4.PNG?raw=true)

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_add_value_change_seq/슬라이드5.PNG?raw=true)
* 기본 내장 Sample 예제는 이미 완성된 Sample들을 제공하므로 바로 실행하여 결과를 살펴볼 수 있습니다.
* 왼쪽 이미지는 기존에 입력된 하드코딩 데이터 ( 처리 전 ), 오른쪽은 시퀀스 추가 처리가 된 결과 데이터입니다. ( 처리 후 )

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_add_value_change_seq/슬라이드6.PNG?raw=true)
* Data grid를 통한 인입 부분 설정은 위 장표와 같습니다.
* 입력된 내용 있는 그대로 데이터셋을 만듭니다.
<br/>

<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_add_value_change_seq/슬라이드7.PNG">

* 글로 적기엔 내용이 늘어질 듯 하여 Table 형태로 위와 같이 정리해보았습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_add_value_change_seq/슬라이드8.PNG?raw=true)

<br/>
앞으로도 계속해서 Pentaho의 기본 샘플에 대한 소개 컨텐츠를 만들어나가도록 하겠습니다.

더 자세한 설명이 필요하시면 해당 예제를 설명한 영상을 참고하여 주십시요
<https://youtu.be/ud1_UfK0tQA>