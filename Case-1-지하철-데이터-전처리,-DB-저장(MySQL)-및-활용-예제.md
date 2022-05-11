* Pentaho CE 9.1 버전을 활용하여 지하철 데이터(CSV 형태)를 전처리하여 MySQL에 저장하고 필요한 정보만 XML로 다시 다운로드 받는 Case입니다.
* 각 과정을 캡쳐하고 편집한 슬라이드 이미지들과 부연 설명을 위한 텍스트가 주 내용입니다.
* 처음에 이미지를 하나 표출하고 그 아래에 설명이 있는 식으로 작성하였으니 참고바랍니다.
* 사용한 데이터 출처는 https://data.seoul.go.kr/dataList/OA-12914/S/1/datasetView.do 입니다.
* 본 예제 관련 데이터 및 실행 파일들, SQL파일 등은 [깃헙 샘플 저장소](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/sample/subway.zip)에서 다운로드 받으실 수 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/1.PNG?raw=true)
* 본 컨텐츠는 익명의 시니어 개발자가 기본 설계를 하였고 그 것을 본 게시물 작성자가 수정한 뒤 재정리한 것입니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/2.PNG?raw=true)
* 이 Case는 Job 하나 안에 Transformation 3개를 배치했습니다. 각 Transform의 역할은 Step 이름으로 확인할 수 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/3.PNG?raw=true)
* Pentaho에서 Job을 실행하기 위해선 'Start' Job Entry가 필요합니다.
* 초기 설정은 화면 말풍선 안에 나와있는 것과 같습니다. 한 번 작업을 수행하고 종료됩니다.
* 옵션 값을 조정하면, 동일한 작업을 여러번 반복하는 것이 가능하며 그 사이의 간격도 조정이 가능합니다.
* 해당 Job Entry에 대해 더 정보가 필요한 경우 말풍선 좌측 하단 Help버튼을 누르면 공식문서가 나옵니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/4.PNG?raw=true)
* 첫 번째 Transformation은 CSV파일로부터 지하철 역 정보를 추출해내는 것이 목적입니다.
* 호선 정보, 역 이름, 역 번호를 중복이 없는 형태로 저장합니다.
* 중복되는 데이터와 공백 등이 없는 깨끗한 데이터만 남겨서 효율성을 제고하고자 합니다.
* 이렇게 처리된 데이터는 line_info라는 테이블에 저장됩니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/5.PNG?raw=true)
* 두 번째 Transformation은 CSV파일로부터 승하차 정보를 추출해내는 것이 목적입니다.
* 역 번호, 승차/하차 여부, 승하차 시간 등을 저장합니다.
* 데이터를 처리하는 와중에 발생하는 작업량을 줄이기 위해 문자열을 숫자로 치환하거나, 불필요한 문자열 및 공백 제거 등의 작업을 수행합니다.
* 이렇게 처리된 데이터는 onoff_info라는 테이블에 저장됩니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/6.PNG?raw=true)
* 세 번째 Transformation은 DB에 저장된 데이터 중, 원하는 조건의 데이터만 쿼리를 통해 선택한 다음 XML로 다운로드 받습니다.
* onoff_info(승하차 정보)에는 '역 번호'와 시간대 승하차 정보 등만 담겨 있으며 불필요한 정보를 조건문으로 다 걸러낸 다음에 line_info(지하철 역 정보)와 JOIN하여 역 이름 등의 정보를 덧붙입니다.
<br/>

# 첫 번째 Transformation 각 Step별 세부 설명입니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/7.PNG?raw=true)
* input 카테고리에 있는 CSV input Step을 통해 CSV파일 형태로 저장되어 있던 데이터를 Pentaho안에서 작업할 수 있도록 가져옵니다.
* CSV파일을 엑셀로 열었을 때 모습(데이터 원본의 형태)은 말풍선 우측의 이미지와 같습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/8.PNG?raw=true)
* Transform 카테고리에 있는 Unique rows (HashSet)을 통해 역번호 필드의 중복데이터를 제거합니다.
* 승차한 사람의 수와 하차한 사람의 수가 각각 다른 Row에 저장되어있기 때문에 역번호가 항상 2개씩 존재하기 때문입니다.
* Unique rows(HashSet) Step에서 비교할 필드를 '역번호'로 지정하면 역번호 필드 데이터들의 중복이 제거됩니다.
* 주의사항 : 필드를 지정하지 않거나, 모든 필드를 가져온 상태에서 다음 단계로 진행하면 모든 필드의 중복이 제거되어 필요한 데이터가 삭제될 수도 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/9.PNG?raw=true)
* Transform 카테고리에 있는 String operations Step을 통해 호선 필드의 '호선'이라는 문자열을 제거합니다.
* 몇 호선인지 구분하는 데에는 숫자 (1~9)만으로 충분하고, '호선'이라는 문자열이 불필요하게 저장 공간 및 메모리 공간을 차지하기 때문입니다.
* String operations Step에서 Digits옵션의 값을 'only'로 지정하면 해당 문자열에서 '숫자'만 남기고 나머지는 모두 삭제합니다.
* String operations Step에서 trim옵션의 값을 'right'로 지정한 이유는 (의역: 오른쪽을 잘라내라) '1호선', '2호선' 등 제거할 문자열이 데이터의 오른쪽에 있기 때문입니다.
* 이 Step의 수행 결과로 1호선, 1호선, 2호선 ... 9호선으로 저장되어있던 데이터들이 1,1,2 ... 9라는 숫자형태로 바뀌어 메모리 등을 훨씬 적게 차지하게 됩니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/10.PNG?raw=true)
* 이렇게 다듬어진 데이터의 Before & After입니다.
* 호선, 역번호, 역명 필드가 DB 테이블에 저장될 것이며 원래 (1호선, 150 서울역) 형태로 저장되어있던 데이터가 (1,150,서울역)형태로 바뀌며 각 Row의 중복도 없어졌습니다.
* 이 Step의 수행 결과로 1호선, 1호선, 2호선 ... 9호선으로 저장되어있던 데이터들이 1,1,2 ... 9라는 숫자형태로 바뀌어 메모리 등을 훨씬 적게 차지하게 됩니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/11.PNG?raw=true)
* output 카테고리의 Table Output Step을 활용하여 처리결과를 DB에 입력합니다.
* 데이터베이스 연결 등의 기초적인 기능은 펜타호 한국 사용자 그룹 공식 유투브에 있는 영상들을 참고해주시기 바랍니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/12.PNG?raw=true)
* 데이터 DB입력 Before & After입니다.
* 작업이 이뤄지기 이전 원래 CSV데이터의 형태가 왼쪽이고 MySQL 워크벤치를 통해 DB입력 상태를 확인한 것이 오른쪽 이미지입니다.
<br/>

# 두 번째 Transformation 각 Step별 세부 설명입니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/13.PNG?raw=true)
* input 카테고리의 CSV input Step을 한 번 더 사용합니다.
* 동일한 CSV파일로부터 첫 번째 Transformation때와 동일한 형태의 데이터를 가져옵니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/14.PNG?raw=true)
* Transform 카테고리의 Replace in String Step을 활용합니다.
* 직역하자면 '문자열 바꿔치기'인데 데이터 필드의 값 중 특정 문자열을 내가 바꾸려는 값으로 바꿉니다.
* 이 단계에서는 구분 필드의 데이터 중 승차를 1, 하차를 0이라는 숫자로 바꿔서 메모리 및 저장공간을 아끼고자 하였습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/15.PNG?raw=true)
* Transform 카테고리에 있는 String operations Step을 통해 호선 필드의 '호선'이라는 문자열을 제거합니다.
* 몇 호선인지 구분하는 데에는 숫자 (1~9)만으로 충분하고, '호선'이라는 문자열이 불필요하게 저장 공간 및 메모리 공간을 차지하기 때문입니다.
* String operations Step에서 Digits옵션의 값을 'only'로 지정하면 해당 문자열에서 '숫자'만 남기고 나머지는 모두 삭제합니다.
* String operations Step에서 trim옵션의 값을 'right'로 지정한 이유는 (의역: 오른쪽을 잘라내라) '1호선', '2호선' 등 제거할 문자열이 데이터의 오른쪽에 있기 때문입니다.
* 이 Step의 수행 결과로 1호선, 1호선, 2호선 ... 9호선으로 저장되어있던 데이터들이 1,1,2 ... 9라는 숫자형태로 바뀌어 메모리 등을 훨씬 적게 차지하게 됩니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/16.PNG?raw=true)
* Transform 카테고리에 있는 Add constants Step을 통해 C06부터 C24까지 '상수'를 추가합니다.
* Pentaho Transformation안에서 이뤄지는 작업에 국한하여 정의를 내리자면, 상수는 '한 번 지정해놓고 계속 사용이 가능한 변경되지 않는 값'이라고 할 수 있습니다.
* C24라는 상수에 24라는 숫자를 입력하면 다른 Step에서(add constants 이후의 작업) C24를 계속 호출하여 24라는 값을 사용할 수 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/17.PNG?raw=true)
* output 카테고리에 있는 insert/update Step을 통해 각 시간대 별 승하차 인원을 DB에 저장합니다.
* CSV파일에 각 시간대 별 탑승인원 수가 필드로 되어있었는데 이 것을 DB의 한 Column에 넣고 이 Column의 값으로 구분하려고 합니다.
* 원래 1호선 서울역 150 13명, 154명 12명 543명 32명 53명 ... 식으로 저장되어있던 데이터를 아래의 형태로 변환합니다.
  * 1호선 서울역 150 06시 13명
  * 1호선 서울역 150 07시 154명
  * 1호선 서울역 150 08시 12명
  * 1호선 서울역 150 09시 543명
  * 1호선 서울역 150 10시 32명 ...
* insert / update는 'upsert'를 수행하는 Step으로 특정 키 값을 체크하고 (어느 값을 대조할 지는 Step편집창 가운데 위치한 '값 lookup에 사용할 키'에서 설정가능) 만약 해당 키 값으로 이미 DB에 입력된 값이 있다면 나머지 사항을 UPDATE하고, 그렇지 않다면 새로 INSERT를 수행하게 됩니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/18.PNG?raw=true)
* 두 번째 Transformation 원본 데이터와 실제로 DB에 저장된 데이터를 비교한 화면입니다.
* 원본 데이터는 좌우로 너무 길어서 한 눈에 확인을 다 못했지만, 오른쪽 DB에 저장된 형태는 상대적으로 한 눈에 확인하기 편해졌습니다.
* 뿐 만 아니라 쿼리에 조건을 걸어 날짜에 상관없이 특정 시간대의 승하차 인원 추이를 파악하는 것도 한결 쉬워졌습니다.
<br/>

# 세 번째 Transformation 각 Step별 세부 설명입니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/19.PNG?raw=true)
* input 카테고리의 table input Step을 통해 원하는 범주의 데이터만 호출하는 MySQL 쿼리를 입력합니다.
* 데이터베이스 연결 설정은 펜타호 한국 사용자 그룹 공식 유투브의 기능 설명 영상들을 참고해주시기 바랍니다.
* where절 조건을 통해 자신이 원하는 범주를 설정할 수 있습니다.
  * p.onoff = 1 -> 승하차 정보가 담긴 on_off_info 테이블에서 onoff 컬럼의 값이 1(승차)인 것만 가져와라!
  * p.onoff_dt ='2019-08-15' -> 2019년 8월 15일의 데이터만 가져와라!
  * p.onoff_tm between 6 and 12 -> 6시부터 12시 사이의 데이터만 가져와라!
  * 나머지 한 줄은 inner join의 조인조건을 걸어둔 것 큰 의미 없음
* 이렇게 가져온 결과를 output 카테고리의 XML output Step을 통해 내보냅니다.
* XML은 데이터 전달에 널리쓰이는 형태로 다양한 방식으로 데이터를 활용할 수 있는 포맷이기에 XML로 저장하게 되었습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/1/20.PNG?raw=true)

더 자세한 설명이 필요하시면 해당 예제를 설명한 영상을 참고하여 주십시요
<https://www.youtube.com/watch?v=fcS8aBy4Vzg>

공식 홈페이지로 돌아가기 <https://pentaho-user-group-korea.github.io/>