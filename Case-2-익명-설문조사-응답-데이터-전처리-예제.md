* Pentaho CE 9.1 버전을 활용하여 익명 설문조사 응답 데이터(Excel 형태)를 전처리하여 일부분(건의사항 : 장문형 데이터)은 txt파일로, 전처리&집계 등을 마친 통계데이터는 XML로 다운로드 받아 별도로 보관하는 예제입니다.
* 각 과정을 캡쳐하고 편집한 슬라이드 이미지들과 부연 설명을 위한 텍스트가 주 내용입니다.
* 처음에 이미지를 하나 표출하고 그 아래에 설명이 있는 식으로 작성하였으니 참고바랍니다.
* 사용한 데이터는 자체적으로 제작한 샘플 데이터 입니다.
* 본 예제 관련 데이터 및 실행 파일들, SQL파일 등은 [깃헙 샘플 저장소](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/sample/survey.zip)에서 다운로드 받으실 수 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/1.PNG?raw=true)
* 본 컨텐츠는 '권용환' 개발자가 기획 및 작성한 게시물입니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/2.PNG?raw=true)
* 구글 드라이브를 통해 설문지를 작성하고 배포하면, 그 결과를 CSV나 Excel 파일로 다운로드 받을 수 있습니다.
* CSV보다는 Excel이 일반인 기준으로 더 접하기 쉬우므로 Excel 파일로 받아서 진행하였습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/3.PNG?raw=true)
* 본 예제에 사용된 Step 들을 카테고리 별로 정리하였습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/4.PNG?raw=true)
* 데이터 처리 프로세스는 상단과 같습니다.
* 한 번의 프로세스로 결과물 파일이 3개 나오게 됩니다. (txt파일 1개, XML파일 2개)
* 단순히 데이터를 집계하고 그 결과를 표출하는 것은 Excel로도 할 수 있지만, Pentaho를 사용하면 한 번의 프로세스를 통해 다양한 형태의 결과물을 얻을 수 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/5.PNG?raw=true)
* 엑셀 안에 있던 데이터를 microsoft excel input Step을 통해 가져와 미리보기 한 모습입니다.
* 매우 그렇다 ~ 매우 그렇지 않다의 데이터는 5 ~ 1 까지의 점수 데이터로 치환될 예정이며, etc에 있는 건의사항은 있는 그대로를 따로 저장하여 활용할 예정입니다.
* 원본 데이터의 특이점은 이미지 하단의 멘트에도 나와있듯이, '보통'을 사용하는 곳이 있고 '보통이다'를 사용하는 곳이 있어서 이 부분을 추가로 처리해야 한다는 것입니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/6.PNG?raw=true)
* input 카테고리에 있는 Microsoft excel input Step을 통해 Excel파일 형태로 저장되어 있던 데이터를 Pentaho안에서 작업할 수 있도록 가져옵니다.
* 특이사항으로 '응답일시'를 제외한 모든 필드의 데이터타입이 String입니다.
* Excel input step을 통해 데이터를 가져오는 방법은 'pentaho user group korea' 공식 유투브의 lv1 영상 목록을 참고해주시기 바랍니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/7.PNG?raw=true)
* 응답일시의 데이터가 너무 길어서 (Ex : 2020-01-21 09:00:36 ...) 응답일시 대신 응답자들을 구분할 순번을 대신 생성하기로 했습니다.
* Transform 카테고리의 Add sequence Step을 통해 순번을 매기는 작업을 진행했습니다.
* 이미지에 나와있는 설정값은 대부분 기본 설정 값을 그대로 사용했습니다. (Step 이름 및 값의 이름 제외)
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/8.PNG?raw=true)
* 문자 형태의 응답 데이터를 숫자로 바꾸기 전에, 공백을 먼저 제거하는 작업을 진행했습니다.
* '그렇다'라는 데이터를 처리한다고 가정해보겠습니다.
  * 이 경우 '매우 그렇다'에도 '그렇다'가 들어가고 그냥 '그렇다'에도 동일한 문자열이 들어갑니다.
  * 만약 '그렇다'라는 문자열을 '3'으로 바꾸는 작업을 진행할 경우, '매우 그렇다'라는 문자열이 '매우 3'이 될 수도 있습니다.
  * 문자열 처리 과정 중 생길 수 있는 문제를 미리 예방하기 위해 공백을 제거하는 작업을 거치며, 전체 문자열이 정확히 일치하여야만 처리하도록 설정을 해줘야 합니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/9.PNG?raw=true)
* Transform 카테고리에 있는 Replace in string Step을 통해 '매우그렇다' ~ '매우그렇지않다'형태의 문자데이터를 '5'~'1'의 숫자로 바꿔줍니다.
* 이 과정은 '보통' -> '3'으로 치환하며, '보통이다'라는 문자열은 '3이다'로 다시 바뀌기 때문에 추가 작업이 필요합니다. ( 설문조사 설계 단계에서의 실수로 인한 문제점)
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/10.PNG?raw=true)
* Transform 카테고리의 String operations Step을 다시 사용합니다. Digits 옵션 필드의 설정값을 'only'로 설정하면 숫자 형태인 문자열만 남게됩니다.
* 이 과정을 통해 '3이다'라는 값이 있을 경우 '3'으로 완벽히 바뀌게됩니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/11.PNG?raw=true)
* 사람이 보기엔 숫자 형태로 바뀌었지만, 데이터 형태는 아직 String (문자열)이므로 이를 숫자형태의 데이터 형태로 바꿔줘야합니다.
* 그래야 이 데이터값들을 대상으로 계산 및 집계를 하여 원하는 데이터를 얻어낼 수 있습니다.
* Transform 카테고리의 Calculator Step은 단순한 계산기가 아니라 숫자 형태의 데이터를 다루는 다양한 기능을 제공하며, 이 Step을 통해 숫자형 데이터 (number)로 데이터 형태를 치환합니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/12.PNG?raw=true)
* 이제 데이터들이 숫자로 바뀌었기 때문에 Formula Step의 계산 함수 sum()을 사용할 수 있게되었습니다.
* sum은 소괄호 안에 있는 숫자 값들을 더해 총합을 구하는 함수이며, 각 요소를 세미콜론 ( ; )으로 구분합니다.
  * sum(5;3) = 8
* 특정 데이터 필드의 값을 넣고 싶을 경우 데이터 필드 이름을 대괄호 안에 넣으면 해당 필드의 값을 사용하게 됩니다.
  * 데이터 필드 score1에 3이라는 값이 있고 score2에 2라는 값이 Number데이터 형태로 들어있다고 가정
  * sum([score1];[score2])를 실행하면 sum(3;2)와 같은 결과인 5가 나옵니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/13.PNG?raw=true)
* 펜타호 숙련도 점수(plevel), 통계이론 숙련도 점수(slevel) 그리고 이 둘을 종합한 종합 점수(tlevel)를 구하고 이를 100점 만점 기준으로 표출하려고 합니다.
* 현재 펜타호 관련 p문항은 10문항으로 만점이 50점이고, 통계이론 관련 s문항은 4문항으로 만점이 20점이기에 각기 다른 계산식을 적용해야 합니다.
* 종합 점수 관련해서도 통계의 문항 수가 절대적으로 적기 때문에, 점수를 그냥 다 더해서 총 문항수 (10+4 14개)로 나눠버리면 통계 쪽에 전문화된 사람들의 수준이 지나치게 과소 평가될 수 있습니다.
* 그래서 plevel, slevel, tlevel을 구하는데 각기 다른 함수가 사용되었고 tlevel은 먼저 plevel과 slevel을 구해서 계산한 뒤에 종합점수를 구했습니다.
  * psum(펜타호 종합점수)가 19점, ssum(통계 종합점수)가 14점인 사람을 예시로 선정
  * plevel = 19 / 50 * 100 = 38점
  * slevel = 14 / 20 * 100 = 70점
  * 위의 사항을 감안하지 않고 무작정 다 더한 다음 총 문항 수로 나눠서 구한 점수 = (19 + 14) / 70 * 100 = 47.15점
  * 각 문항의 수가 다른 점을 고려해 계산한 점수 tlevel = sum(38;70)/2 = 108 /2 = 54점
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/14.PNG?raw=true)
* 설문지 설계, 분석 과정, 필요한 데이터의 형태가 달라질 수 있기에 개별 응답 데이터를 XML로 보관합니다.
* 모든 데이터를 보관하는 것이 아니라 필드 탭에서 저장할 필드만 선택하여 저장 (필드 가져오기 버튼을 클릭한 뒤에 필요 없는 필드를 삭제하는 식으로 진행)
* 본 예제는 XML요소의 이름으로 '익명응답자순번'이라는 한글이 들어갔으며 이로 인해 이상이 생길 수 있기에 XML 태그 이름은 되도록 영어로 설정하는 것을 권유
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/15.PNG?raw=true)
* output 카테고리의 text file output으로 건의사항 텍스트만 따로 뽑아내 간편한 형태로 저장하였습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/16.PNG?raw=true)
* statistics 카테고리의 Memory Group by Step을 사용합니다.
* 기존 Step은 Row별로(가로 기준, 데이터 개별 건수 별) 데이터를 처리했지만 이 Step은 데이터 필드 단위로 데이터를 집계할 때 사용됩니다.
* Average의 약자인 av를 평균을 의미하기 위해 사용하였으며 앞에 p,s,t가 붙어서 각각 어느 항목의 평균인지 구분할 수 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/17.PNG?raw=true)
* 이렇게 구한 전체 평균 데이터를 XML로 저장합니다.
* XML로 만든 데이터를 시각화 라이브러리나 자바 기반 솔루션에 Parameter로 넣어서 데이터를 표출하거나 활용할 수 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/2/18.PNG?raw=true)
* 본 예제는 초기 단계의 예제이기에 미흡한 점이 많아 효율적으로 개선한 Upgrade 예제를 추가로 제공할 예정입니다.
<br/>

더 자세한 설명이 필요하시면 해당 예제를 설명한 영상을 참고하여 주십시요
<https://youtu.be/nIPmgynoZLo>