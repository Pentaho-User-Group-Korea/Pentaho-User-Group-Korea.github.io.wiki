## 키보드의 Ctrl키를 누른 상태에서 마우스 가운데의 휠을 조작하여 브라우저 크기를 확대한 다음 보는 것을 추천드립니다. (대략 130% ~ 200% 추천)

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_append_basic/슬라이드0.PNG?raw=true)

* Pentaho CE 9.2 버전(PDI)을 설치하면 기본 제공되는 샘플 예제에 대한 설명입니다. 
  * Append streams - Basic example.ktr 파일 관련 설명입니다.
  * Append streams Step의 기능 설명이 주입니다.

* 각 과정을 캡쳐하고 편집한 슬라이드 이미지들과 부연 설명을 위한 텍스트가 주 내용입니다.
* 처음에 이미지를 하나 표출하고 그 아래에 설명이 있는 식으로 작성하였으니 참고 바랍니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_append_basic/슬라이드1.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_append_basic/슬라이드2.PNG?raw=true)
* Pentaho CE 버전을 PDI만 설치하면 data-integration이라는 폴더가 생기며 그 안에 samples 폴더를 살펴보시면 됩니다.
* Pentaho EE 버전은 Pentaho/design-tools/ 디렉토리 안에 data-integration이라는 폴더가 생기며 이 안에 동일하게 samples 폴더가 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_append_basic/슬라이드3.PNG?raw=true)

* Generate rows Step 2개를 통해 테스트 데이터셋 2개를 만든 다음 Append streams Step으로 병합하는 로직입니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_append_basic/슬라이드4.PNG?raw=true)

* 이 Sample 안에서 수행되는 데이터 병합 과정을 위와 같이 도식화 해보았습니다.
* 전체적인 흐름은 위와 같고 아래 슬라이드부터 각 단계별 상세 설명을 해보겠습니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_append_basic/슬라이드5.PNG?raw=true)
* 테스트 데이터셋을 만드는 Step 2개는 '값' 설정 부분을 제외하고 모든 부분이 똑같습니다.
* 데이터 필드의 '이름', '데이터형'이 동일해야만 Append streams Step으로 병합이 가능하기 때문입니다.
* 다만 '제한' 설정 같은 경우에는 이 값이 달라도 상관없습니다.
* Row의 개수가 다르다고 하여도, 필드 설정만 동일하면 Append streams Step으로 병합이 가능하기 때문입니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_append_basic/슬라이드6.PNG?raw=true)
* Append streams Step의 편집창은 굉장히 단순합니다.
* Head hop와 Tail hop 설정만 해주면 되는 구조입니다.
  * 먼저 병합할 데이터가 들어있는 Step = Head hop
  * 나중에 병합할 데이터가 들어있는 Step = Tail Hop
* 다만 이 Step을 배치한 다음, 미리 Hop를 통해 연결된 Step을 세팅해놓아야만 위와 같이 hop를 세팅할 수 있습니다.
* Hop를 통해 연결된 Step이 없다면 Append streams Step 편집창에서 Head / Tail hop 세팅이 되지 않습니다.

<br/>

<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_append_basic/슬라이드7.PNG">

* 실제 Sample 구동 결과는 위 슬라이드에 나온 것과 같습니다.
* Append streams는 데이터를 병합하는 Pentaho의 여러 기능 중에서 가장 단순한 축에 속합니다.
* 사용하기 쉽지만, 반면에 여러 한계점 또한 존재하는데 그 부분은 위 장표에 노란색으로 강조되어있습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_append_basic/슬라이드8.PNG?raw=true)

<br/>
앞으로도 계속해서 Pentaho의 기본 샘플에 대한 소개 컨텐츠를 만들어나가도록 하겠습니다.

더 자세한 설명이 필요하시면 해당 예제를 설명한 영상을 참고하여 주십시요
<https://youtu.be/4Z4d_rhBKsk>