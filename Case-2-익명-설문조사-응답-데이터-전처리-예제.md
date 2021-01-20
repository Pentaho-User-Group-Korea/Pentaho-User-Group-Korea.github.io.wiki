* Pentaho CE 9.1 버전을 활용하여 익명 설문조사 응답 데이터(Excel 형태)를 전처리하여 일부분(건의사항 : 장문형 데이터)은 Txt파일로, 전처리&집계 등을 마친 통계데이터는 XML로 다운로드 받아 별도로 보관하는 예제입니다.
* 각 과정을 캡쳐하고 편집한 슬라이드 이미지들과 부연 설명을 위한 텍스트가 주 내용입니다.
* 처음에 이미지를 하나 표출하고 그 아래에 설명이 있는 식으로 작성하였으니 참고바랍니다.
* 사용한 데이터는 자체적으로 제작한 샘플 데이터 입니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/1.PNG?raw=true)
* 본 컨텐츠는 '권용환' 개발자가 기획 및 작성한 게시물입니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/2.PNG?raw=true)
* 구글 드라이브를 통해 설문지를 작성하고 배포하면, 그 결과를 CSV나 Excel 파일로 다운로드 받을 수 있습니다.
* CSV보다는 Excel이 일반인 기준으로 더 접하기 쉬우므로 Excel 파일로 받아서 진행하였습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/3.PNG?raw=true)
* 본 예제에 사용된 Step 들을 카테고리 별로 정리하였습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/4.PNG?raw=true)
* 데이터 처리 프로세스는 상단과 같습니다.
* 한 번의 프로세스로 결과물 파일이 3개 나오게 됩니다. (txt파일 1개, XML파일 2개)
* 단순히 데이터를 집계하고 그 결과를 표출하는 것은 Excel로도 할 수 있지만, Pentaho를 사용하면 한 번의 프로세스를 통해 다양한 형태의 결과물을 얻을 수 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/5.PNG?raw=true)
* 엑셀 안에 있던 데이터를 microsoft excel input Step을 통해 가져와 미리보기 한 모습입니다.
* 매우 그렇다 ~ 매우 그렇지 않다의 데이터는 5 ~ 1 까지의 점수 데이터로 치환될 예정이며, etc에 있는 건의사항은 있는 그대로를 따로 저장하여 활용할 예정입니다.
* 원본 데이터의 특이점은 이미지 하단의 멘트에도 나와있듯이, '보통'을 사용하는 곳이 있고 '보통이다'를 사용하는 곳이 있어서 이 부분을 추가로 처리해야 한다는 것입니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/6.PNG?raw=true)
* input 카테고리에 있는 Microsoft excel input Step을 통해 Excel파일 형태로 저장되어 있던 데이터를 Pentaho안에서 작업할 수 있도록 가져옵니다.
* 특이사항으로 '응답일시'를 제외한 모든 필드의 데이터타입이 String입니다.
* Excel input step을 통해 데이터를 가져오는 방법은 'pentaho user group korea' 공식 유투브의 lv1 영상 목록을 참고해주시기 바랍니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/7.PNG?raw=true)
* 응답일시의 데이터가 너무 길어서 (Ex : 2020-01-21 09:00:36 ...) 응답일시 대신 응답자들을 구분할 순번을 대신 생성하기로 했습니다.
* Transform 카테고리의 Add sequence Step을 통해 순번을 매기는 작업을 진행했습니다.
* 이미지에 나와있는 설정값은 대부분 기본 설정 값을 그대로 사용했습니다. (Step 이름 및 값의 이름 제외)
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/8.PNG?raw=true)
* 문자 형태의 응답 데이터를 숫자로 바꾸기 전에, 공백을 먼저 제거하는 작업을 진행했습니다.
* '그렇다'라는 데이터를 처리한다고 가정해보겠습니다.
  * 이 경우 '매우 그렇다'에도 '그렇다'가 들어가고 그냥 '그렇다'에도 동일한 문자열이 들어갑니다.
  * 만약 '그렇다'라는 문자열을 '3'으로 바꾸는 작업을 진행할 경우, '매우 그렇다'라는 문자열이 '매우 3'이 될 수도 있습니다.
  * 문자열 처리 과정 중 생길 수 있는 문제를 미리 예방하기 위해 공백을 제거하는 작업을 거치며, 전체 문자열이 정확히 일치하여야만 처리하도록 설정을 해줘야 합니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/9.PNG?raw=true)
* Transform 카테고리에 있는 Replace in string Step을 통해 '매우그렇다' ~ '매우그렇지않다'형태의 문자데이터를 '5'~'1'의 숫자로 바꿔줍니다.
* 이 과정은 '보통' -> '3'으로 치환하며, '보통이다'라는 문자열은 '3이다'로 다시 바뀌기 때문에 추가 작업이 필요합니다. ( 설문조사 설계 단계에서의 실수로 인한 문제점)
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/10.PNG?raw=true)
* Transform 카테고리의 String operations Step을 다시 사용합니다. Digits 옵션 필드의 설정값을 'only'로 설정하면 숫자 형태인 문자열만 남게됩니다.
* 이 과정을 통해 '3이다'라는 값이 있을 경우 '3'으로 완벽히 바뀌게됩니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/11.PNG?raw=true)
* 사람이 보기엔 숫자 형태로 바뀌었지만, 데이터 형태는 아직 String (문자열)이므로 이를 숫자형태의 데이터 형태로 바꿔줘야합니다.
* 그래야 이 데이터값들을 대상으로 계산 및 집계를 하여 원하는 데이터를 얻어낼 수 있습니다.
* Transform 카테고리의 Calculator Step은 단순한 계산기가 아니라 숫자 형태의 데이터를 다루는 다양한 기능을 제공하며, 이 Step을 통해 숫자형 데이터 (number)로 데이터 형태를 치환합니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/12.PNG?raw=true)
* 이제 데이터들이 숫자로 바뀌었기 때문에 Formula Step의 계산 함수 sum()을 사용할 수 있게되었습니다.
* sum은 소괄호 안에 있는 숫자 값들을 더해 총합을 구하는 함수이며, 각 요소를 세미콜론 ( ; )으로 구분합니다. Ex : sum(5;3) = 8
* 특정 데이터 필드의 값을 넣고 싶을 경우 데이터 필드 이름을 대괄호 안에 넣으면 해당 필드의 값을 사용하게 됩니다. Ex : 데이터 필드 score1에 3이라는 값이 있고 score2에 2라는 값이 Number데이터 형태로 들어있다고 가정했을 때, sum([score1];[score2])를 실행하면 sum(3;2)와 같은 결과인 5가 나옵니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/13.PNG?raw=true)
* input 카테고리의 CSV input Step을 한 번 더 사용합니다.
* 동일한 CSV파일로부터 첫 번째 Transformation때와 동일한 형태의 데이터를 가져옵니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/14.PNG?raw=true)
* Transform 카테고리의 Replace in String Step을 활용합니다.
* 직역하자면 '문자열 바꿔치기'인데 데이터 필드의 값 중 특정 문자열을 내가 바꾸려는 값으로 바꿉니다.
* 이 단계에서는 구분 필드의 데이터 중 승차를 1, 하차를 0이라는 숫자로 바꿔서 메모리 및 저장공간을 아끼고자 하였습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/15.PNG?raw=true)
* Transform 카테고리에 있는 String operations Step을 통해 호선 필드의 '호선'이라는 문자열을 제거합니다.
* 몇 호선인지 구분하는 데에는 숫자 (1~9)만으로 충분하고, '호선'이라는 문자열이 불필요하게 저장 공간 및 메모리 공간을 차지하기 때문입니다.
* String operations Step에서 Digits옵션의 값을 'only'로 지정하면 해당 문자열에서 '숫자'만 남기고 나머지는 모두 삭제합니다.
* String operations Step에서 trim옵션의 값을 'right'로 지정한 이유는 (의역: 오른쪽을 잘라내라) '1호선', '2호선' 등 제거할 문자열이 데이터의 오른쪽에 있기 때문입니다.
* 이 Step의 수행 결과로 1호선, 1호선, 2호선 ... 9호선으로 저장되어있던 데이터들이 1,1,2 ... 9라는 숫자형태로 바뀌어 메모리 등을 훨씬 적게 차지하게 됩니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/16.PNG?raw=true)
* Transform 카테고리에 있는 Add constants Step을 통해 C06부터 C24까지 '상수'를 추가합니다.
* Pentaho Transformation안에서 이뤄지는 작업에 국한하여 정의를 내리자면, 상수는 '한 번 지정해놓고 계속 사용이 가능한 변경되지 않는 값'이라고 할 수 있습니다.
* C24라는 상수에 24라는 숫자를 입력하면 다른 Step에서(add constants 이후의 작업) C24를 계속 호출하여 24라는 값을 사용할 수 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/17.PNG?raw=true)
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

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/2/18.PNG?raw=true)
* 본 예제는 초기 단계의 예제이기에 미흡한 점이 많아 효율적으로 개선한 Upgrade 예제를 추가로 제공할 예정입니다.
<br/>

더 자세한 설명이 필요하시면 해당 예제를 설명한 영상을 참고하여 주십시요
<https://youtu.be/nIPmgynoZLo>