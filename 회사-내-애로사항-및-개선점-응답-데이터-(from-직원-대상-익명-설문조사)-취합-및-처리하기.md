## 키보드의 Ctrl키를 누른 상태에서 마우스 가운데의 휠을 조작하여 브라우저 크기를 확대한 다음 보는 것을 추천드립니다. (대략 130% ~ 200% 추천)

* 회사 직원 대상 설문조사에서 나온 애로사항 및 개선사항을 Pentaho CE 9.1 버전을 활용하여 처리하는 Case입니다.

* 각 과정을 캡쳐하고 편집한 슬라이드 이미지들과 부연 설명을 위한 텍스트가 주 내용입니다.
* 처음에 이미지를 하나 표출하고 그 아래에 설명이 있는 식으로 작성하였으니 참고 바랍니다.
* 사용한 데이터는 자체적으로 생성한 샘플 데이터입니다.

* 본 예제 관련 데이터 및 실행 파일들은 [깃헙 샘플 저장소](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/sample)에서 다운로드 받으신 다음 압축을 풀면 됩니다.
<br/>

<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/1.PNG">

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/2.PNG?raw=true)

* 이번 단계에서 할 일은 창업을 하려는 행정동의 행정동 코드를 얻어낸 다음 그 데이터를 변수에 담아 다음 Transformation으로 전달하는 것입니다.
  * 본 예제에서는 관악구 낙성대동을 타겟으로 하였습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/3.PNG?raw=true)
* 이번 Transformation에서는 0단계 원본데이터 안에 있는 행정동코드_매핑정보 엑셀파일을 Parameter로 이용합니다.
* 낙성대동의 행정동코드는 메모리 상의 변수(homecode라고 이름 붙일 예정)에 입력 및 저장하여 바로 다음 Transformation에서 불러올 수 있게 합니다.
* 결과물이 별도의 파일로 남지는 않습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/4.PNG?raw=true)
![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/5.PNG?raw=true)
* Excel input Step을 통하여 행정동코드_매핑정보 데이터를 가져옵니다.
* 시트 탭에서 데이터를 가져올 워크시트를 알맞게 설정하였고, 그 다음 필드 탭에서 [헤더에서 필드 가져오기]버튼을 눌러 데이터를 가져왔습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/6.PNG?raw=true)
* Filter rows Step을 통해 행정동명 필드의 값이 낙성대동인지 체크하는 조건을 걸어둡니다.
  * 조건에 부합하여 True인 Row ( 즉 행정동명이 낙성대동인 Row )만 다음 단계로 전달됩니다.
  * 조건에 부합하지 않는 False인 Row들은 별도의 Step을 지정하지 않았기 때문에 버려지게 됩니다.
* 이 Step을 통해 처리되는 데이터의 Before & After는 슬라이드 우측을 참고해주십시요.
<br/>

<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/7.PNG">

* 낙성대동의 행정동 코드가 11620585라는 값으로 행정동코드 필드에 저장되어 있음을 파악했습니다.
* Set variables Step을 통해 homecode라는 이름의 변수에 이 값을 저장합니다.
  * 다음 Transformation에서 이 값을 불러오기 위해 Get variables Step을 사용할 예정입니다.
* 변수 범위 란에 Valid in the Java Virtual Machine 옵션을 선택했는데 사실 추천 드리지 않는 옵션입니다.
  * localhost 환경에서 혼자 사용할 땐 문제가 생길 여지가 적으나, 여러 명이 서버 등으로 이어져 있는 상태에서 저 옵션을 사용하면 문제가 발생할 수도 있습니다.
  * Ex : A사용자가 homecode 변수에 3이라는 값을 세팅하고 B사용자가 나중에 homecode 변수에 23을 세팅했다면 나중에 A 사용자가 homecode 변수를 호출할 때 23이라는 값이 나올 수 있음
  * Set variables 좌측 하단 help버튼을 누르면 변수 범위의 옵션 들의 정확한 범위를 아실 수 있습니다. 

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/8.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/9.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/10.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/11.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/12.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/13.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/14.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/15.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/16.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/17.PNG?raw=true)

<br/>

더 자세한 설명이 필요하시면 해당 예제를 설명한 영상을 참고하여 주십시요 (수정중)
<https://www.youtube.com/watch?v=oElREo-oWgc>