## 키보드의 Ctrl키를 누른 상태에서 마우스 가운데의 휠을 조작하여 브라우저 크기를 확대한 다음 보는 것을 추천드립니다. (대략 130% ~ 200% 추천)

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_clone_row_basic/슬라이드0.PNG?raw=true)

* Pentaho CE 9.2 버전(PDI)을 설치하면 기본 제공되는 샘플 예제에 대한 설명입니다. 
  * Clone row - Basic example.ktr 파일 관련 설명입니다.
  * Clone row Step의 기능 설명이 주입니다.

* 각 과정을 캡쳐하고 편집한 슬라이드 이미지들과 부연 설명을 위한 텍스트가 주 내용입니다.
* 처음에 이미지를 하나 표출하고 그 아래에 설명이 있는 식으로 작성하였으니 참고 바랍니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_clone_row_basic/슬라이드1.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_clone_row_basic/슬라이드2.PNG?raw=true)
* Pentaho CE 버전을 PDI만 설치하면 data-integration이라는 폴더가 생기며 그 안에 samples 폴더를 살펴보시면 됩니다.
* Pentaho EE 버전은 Pentaho/design-tools/ 디렉토리 안에 data-integration이라는 폴더가 생기며 이 안에 동일하게 samples 폴더가 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_clone_row_basic/슬라이드3.PNG?raw=true)

* Generate rows Step + Add sequence Step을 통해 테스트 데이터셋을 만든 다음 Clone row Step으로 각 Row를 복제하여 데이터의 양을 늘리는 로직입니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_clone_row_basic/슬라이드4.PNG?raw=true)

* 이 Sample 안에서 수행되는 데이터 처리 과정을 위와 같이 도식화 해보았습니다.
* 전체적인 흐름은 위와 같고 아래 슬라이드부터 각 단계별 상세 설명을 해보겠습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_clone_row_basic/슬라이드5.PNG?raw=true)
* Generate rows Step을 통해 테스트 데이터셋을 만드는 과정에 대한 설명입니다.
* 필드 2개를 생성하게 되어있으며 '제한' 설정값이 5이기 때문에 2 X 5 사이즈의 데이터 셋이 생성됩니다.
* 이렇게 생성된 데이터셋은 각 Row의 값이 전부 동일하다는 특징이 있습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_clone_row_basic/슬라이드6.PNG?raw=true)
* Clone row를 통해 데이터 Row가 어떻게 복제되는지 알기 위해선 각 Row를 구분할 수 있는 고유값이 필요합니다.
* 그래서 Add sequence Step을 통해 중복되지 않는 ID값을 생성해냅니다.
* 값의 이름에 'id'가 입력되어서 id라는 이름의 필드가 생성되었으며 이 안에 1부터 시작하며 1씩 증가하는 시퀀스값이 입력됩니다.

<br/>

<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_clone_row_basic/슬라이드7.PNG">

* Clone row를 통해 각 Row를 복제합니다.
  * Sample 실행 결과에서 노란색으로 음영처리된 Row들이 복제된 Row입니다.
* Clone row 설정 중 '복제 개수' 설정이 2였기 때문에 원본 Row 아래에 복제 Row 2개가 생성됩니다.
* 그리고 '복제 표시 추가' 설정 체크 & 복제 표시 필드 = 'flag'라고 설정해놓아서, flag라는 이름의 필드에 이 Row가 복제된 Row인지 아닌지가 표출됩니다.
  * Y = 복제된 Row
  * N = 복제된 Row가 아닌 원본 Row
* 복제된 패턴을 살펴보면 1,2,3,4,5 Row 아래에 1,2,3,4,5 Row가 Append되는 것이 아니라 각 Row 아래에 복제되는 것을 알 수 있습니다.
* 기존 데이터셋의 Sort (정렬) 형태는 변하지 않은 것을 볼 수 있습니다.
* 이처럼 기존 데이터셋의 정렬 및 성질은 그대로 두면서 데이터 Row의 개수만 늘려야할 경우 활용가능한 Step입니다.
* 불균형 데이터셋을 가지고 있는 상태에서 모자란 쪽의 데이터 셋의 양을 늘려 균형 데이터셋을 만들어 모델 학습에 사용할 때 유용합니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_clone_row_basic/슬라이드8.PNG?raw=true)

<br/>
앞으로도 계속해서 Pentaho의 기본 샘플에 대한 소개 컨텐츠를 만들어나가도록 하겠습니다.

실제 샘플 실행결과를 살펴보고 싶으시다면 해당 예제를 설명한 영상을 참고하여 주십시요
<https://youtu.be/KCUZ_0My2Yw>