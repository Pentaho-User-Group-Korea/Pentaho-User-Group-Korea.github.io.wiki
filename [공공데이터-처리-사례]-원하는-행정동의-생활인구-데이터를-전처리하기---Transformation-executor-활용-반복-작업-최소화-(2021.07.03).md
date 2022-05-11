## 키보드의 Ctrl키를 누른 상태에서 마우스 가운데의 휠을 조작하여 브라우저 크기를 확대한 다음 보는 것을 추천드립니다. (대략 130% ~ 200% 추천)

* Pentaho CE 9.1 버전을 활용하여 생활인구 데이터의 전처리 작업을 하는 Case입니다.
  * 서울시에서 공공데이터로 제공하는 생활인구 데이터 중에서 필요한 행정동의 데이터만 추려냅니다.
  * 지나치게 세분화된 데이터를 집계, 취합 등의 기능을 활용하여 간소화합니다.
  * 반복 작업을 최소화하기 위해 Flow Category의 Transformation executor Step을 활용합니다.

* 각 과정을 캡쳐하고 편집한 슬라이드 이미지들과 부연 설명을 위한 텍스트가 주 내용입니다.
* 처음에 이미지를 하나 표출하고 그 아래에 설명이 있는 식으로 작성하였으니 참고바랍니다.
* 사용한 원본 데이터 출처는 https://data.seoul.go.kr/dataVisual/seoul/seoulLivingPopulation.do 입니다.
* 위 출처에서 다운로드받은 데이터를 간소화하여 샘플 데이터로 가공한 상태입니다.

* 본 예제 관련 데이터 및 실행 파일들, SQL파일 등은 [깃헙 샘플 저장소](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/GetDataFromSeoul/Sample)에서 다운로드 받으신 다음 "바탕화면"에 압축을 풀으시면 됩니다.
<br/>

<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/GetDataFromSeoul/Image/1.PNG">
<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/GetDataFromSeoul/Image/2.PNG">
<br/>

* 이번 Case의 데이터 처리 모듈 및 테스트 데이터의 구조는 위 화면에 나와있는 것과 같습니다.
* 행정동매핑정보_축소판 엑셀파일에는 현재 가져오고자 하는 행정동의 매핑정보만 남겨둔 상태입니다.
* 실제 생활인구 데이터에는 여러 행정동의 데이터가 섞여있어 필터링이 필요한 상태입니다.
* 행정동 매핑정보 안의 행자부행정동코드 데이터는 생활인구 데이터 필터링에, 행정동명 데이터는 결과 데이터 파일명 생성에 각각 활용할 예정입니다.
* Transformation executor를 통해 행정동 매핑정보를 한 Row씩 전달하고, 그 때마다 템플릿 모듈이 한 번씩 실행됩니다.

<br/><br/><br/><br/>

<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/GetDataFromSeoul/Image/3.PNG">
<br/>

* 가장 먼저 행정동코드 매핑정보를 엑셀 파일로부터 불러옵니다.
* input카테고리의 Microsoft Excel input Step을 활용합니다.
* 해당 Step 편집창에 입력한 정보는 화면과 동일합니다.

<br/><br/><br/><br/>
<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/GetDataFromSeoul/Image/4.PNG">
<br/>

* Excel input Step을 통해 가져온 데이터의 형태는 좌측 화면과 같습니다.
* 템플릿 모듈에 파라미터로 전달할 데이터는 행자부행정동코드와 행정동명입니다.
* Transformation executor Step의 Parameter 옵션에서 이 두 필드의 값을 정해진 이름의 파라미터로 넣도록 설정해줍니다.

<br/><br/><br/><br/>
<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/GetDataFromSeoul/Image/5.PNG">
<br/>

* 템플릿 모듈의 속성을 살펴보면 Target_Area_Code와 Target_Area_Name이라는 파라미터를 받도록 설정되어있습니다.
* 이 파라미터에 담긴 값을 템플릿 모듈 안에 있는 Step에 입력하여 데이터 처리에 활용합니다.

<br/><br/><br/><br/>
<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/GetDataFromSeoul/Image/6.PNG">
<br/>

* CSV input을 통하여 생활인구 데이터를 불러옵니다.

<br/><br/><br/><br/>
<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/GetDataFromSeoul/Image/7.PNG">
<br/>

* Get variables Step을 통해 파라미터에 입력된 행정동코드를 TargetCode라는 필드에 저장합니다.
* Filter rows Step에선 행정동코드 필드에 입력된 값이 TargetCode와 동일한 지 각 Row별로 체크한 뒤 조건에 맞는 Row만 추려냅니다.

<br/><br/><br/><br/>
<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/GetDataFromSeoul/Image/8.PNG">
<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/GetDataFromSeoul/Image/9.PNG">
<br/>


* Memory group by Step을 통해 지나치게 세분화된 데이터를 시간대별로 집계합니다.
  * EX : 2021.01.01일의 각 시간대별 데이터 ~ 2021.06.01일의 각 시간대별 데이터 = 50,000 Row존재
  * 이 데이터를 집계하여 2021년도 각 시간대별 평균 인구수 = 24 Row로 축약 (0시부터 23시까지)
* 이렇게 집계된 데이터를 XML output Step을 통해 개별 XML 파일 형태로 저장합니다.
  * 앞 단계에서 행정동코드 매핑정보를 한 Row씩 총 7번 전달하므로 템플릿 모듈도 7번 실행이 됩니다.
  * 그래서 해당 작업 수행 후 생성되는 XML파일은 7개가 됩니다.

<br/><br/><br/><br/>
<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/GetDataFromSeoul/Image/10.PNG">
<br/>

* Transformation executor없이 템플릿 모듈만 가지고 데이터 처리를 했다면 행정동 한 곳의 데이터를 얻기 위해 파라미터를 직접 입력한 뒤 모듈을 한 번 실행, 끝나면 그 다음 행정동의 데이터를 파라미터로 또 입력하고 실행, 이런 식으로 일일이 파라미터 입력 및 실행을 7번 반복했어야 할 것입니다.
* 하지만 중간에 Transformation executor를 배치하여 파라미터를 한 Row씩 자동으로 입력하여 템플릿 모듈을 실행시켜서 한 번 모듈을 실행시킨 것만으로 원하는 행정동들의 모든 데이터를 각각의 개별 XML파일로 확보할 수 있게 되었습니다.

<br/><br/><br/><br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/copyrights/copyright_bosco.png?raw=true)
* 본 게시물은 요식업 상권분석 Case의 개괄적인 내용을 다루었습니다.
* 각 Transformation별 세부 설명은 별개의 Wiki 게시글 및 Youtube 영상으로 제공할 예정입니다.

더 자세한 설명이 필요하시면 해당 예제를 설명한 영상을 참고하여 주십시요.
<https://youtu.be/e2QMGlgN5us>