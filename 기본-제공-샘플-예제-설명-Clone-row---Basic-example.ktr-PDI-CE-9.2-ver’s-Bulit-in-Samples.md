## 키보드의 Ctrl키를 누른 상태에서 마우스 가운데의 휠을 조작하여 브라우저 크기를 확대한 다음 보는 것을 추천드립니다. (대략 130% ~ 200% 추천)

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_clone_row_basic/슬라이드0.PNG?raw=true)

* Pentaho CE 9.2 버전(PDI)을 설치하면 기본 제공되는 샘플 예제에 대한 설명입니다. 
  * Clone row - Basic example.ktr 파일 관련 설명입니다.
  * Clone row Step의 기능 설명이 주입니다.

* 각 과정을 캡쳐하고 편집한 슬라이드 이미지들과 부연 설명을 위한 텍스트가 주 내용입니다.
* 처음에 이미지를 하나 표출하고 그 아래에 설명이 있는 식으로 작성하였으니 참고 바랍니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_clone_row_basic/슬라이드1.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_clone_row_basic/슬라이드2.PNG?raw=true)
* Pentaho CE 버전을 PDI만 설치하면 data-integration이라는 폴더가 생기며 그 안에 samples 폴더를 살펴보시면 됩니다.
* Pentaho EE 버전은 Pentaho/design-tools/ 디렉토리 안에 data-integration이라는 폴더가 생기며 이 안에 동일하게 samples 폴더가 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_clone_row_basic/슬라이드3.PNG?raw=true)

* Generate rows Step + Add sequence Step을 통해 테스트 데이터셋을 만든 다음 Clone row Step으로 각 Row를 복제하여 데이터의 양을 늘리는 로직입니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_clone_row_basic/슬라이드4.PNG?raw=true)

* 이 Sample 안에서 수행되는 데이터 처리 과정을 위와 같이 도식화 해보았습니다.
* 전체적인 흐름은 위와 같고 아래 슬라이드부터 각 단계별 상세 설명을 해보겠습니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_clone_row_basic/슬라이드5.PNG?raw=true)
* Generate rows Step을 통해 테스트 데이터셋을 만드는 과정에 대한 설명입니다.
* 필드 2개를 생성하게 되어있으며 '제한' 설정값이 5이기 때문에 2 X 5 사이즈의 데이터 셋이 생성됩니다.
* 이렇게 생성된 데이터셋은 각 Row의 값이 전부 동일하다는 특징이 있습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_clone_row_basic/슬라이드6.PNG?raw=true)
* Clone row를 통해 데이터 Row가 어떻게 복제되는지 알기 위해선 각 Row가 구분

<br/>

<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_clone_row_basic/슬라이드7.PNG">

* 실제 Sample 구동 결과는 위 슬라이드에 나온 것과 같습니다.
* Append streams는 데이터를 병합하는 Pentaho의 여러 기능 중에서 가장 단순한 축에 속합니다.
* 사용하기 쉽지만, 반면에 여러 한계점 또한 존재하는데 그 부분은 위 장표에 노란색으로 강조되어있습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_clone_row_basic/슬라이드8.PNG?raw=true)

<br/>
앞으로도 계속해서 Pentaho의 기본 샘플에 대한 소개 컨텐츠를 만들어나가도록 하겠습니다.

실제 샘플 실행결과를 살펴보고 싶으시다면 해당 예제를 설명한 영상을 참고하여 주십시요
<https://youtu.be/KCUZ_0My2Yw>