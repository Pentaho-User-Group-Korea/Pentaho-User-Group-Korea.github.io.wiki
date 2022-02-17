## 키보드의 Ctrl키를 누른 상태에서 마우스 가운데의 휠을 조작하여 브라우저 크기를 확대한 다음 보는 것을 추천드립니다. (대략 130% ~ 200% 추천)

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드0.PNG?raw=true)

* Pentaho CE 9.2 버전(PDI)을 설치하면 기본 제공되는 샘플 예제에 대한 설명입니다. 
  * Generate Row - basic.ktr 파일 관련 설명입니다.
  * Input 카테고리의 Generate rows Step의 기능과, 다른 Step에서도 보편적으로 사용되는 필드 설정란에 대한 설명이 주입니다.

* 각 과정을 캡쳐하고 편집한 슬라이드 이미지들과 부연 설명을 위한 텍스트가 주 내용입니다.
* 처음에 이미지를 하나 표출하고 그 아래에 설명이 있는 식으로 작성하였으니 참고 바랍니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드1.PNG?raw=true)

* 1단계 처리데이터 폴더안의 낙성대동 1월 평균 생활인구 XML 파일의 데이터를 가져와 저녁 or 점심 시간대의 평균 생활인구 분포 데이터를 파일로 저장할 것입니다.
* 생활인구 비교 결과 점심의 인구가 더 많으면 점심시간 대의 데이터가, 그 반대일 경우 저녁시간 대의 데이터가 파일로 저장되게 됩니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드2.PNG?raw=true)
* 이전 단계 (#5)에서 저장한 생활인구 수를 변수에서 불러온 다음 결과를 구하는 함수(formula Step 활용)에 Parameter로 넣으면 참 or 거짓 형태의 논리 데이터가 나옵니다.
* 이 값을 timeResult라는 변수에 넣어 Job 실행 프로세스에서도 불러올 수 있게합니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드3.PNG?raw=true)
* simple evaluation Job Entry를 활용해 이전 Transformation에서 생성된 timeResult 변수의 값을 불러와 체크합니다.
  * timeResult 변수의 값이 참이면 초록색 체크 화살표 방향으로 진행이 되어 저녁 시간 타겟으로 2차 처리가 실행됩니다.
  * timeResult 변수의 값이 거짓이면 빨간색 X 화살표 방향으로 진행이 되어 점심 시간 타겟으로 2차 처리가 실행됩니다.
  * 두 Transformation 모두 거의 모든 과정이 동일하기 때문에 저녁 시간대 기준으로 나머지 설명을 진행하겠습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드4.PNG?raw=true)

* 모든 시간대의 데이터가 들어있는 1차 생활인구 데이터를 가져온 다음 각종 필터링 및 취합과정을 거쳐 2차 데이터로 저장합니다.
* 파일로 저장한 다음 타겟 대상층에 대한 정보를 변수에 따로 담아 다음 단계로 전달합니다. (메타 데이터 생성을 위함)

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드5.PNG?raw=true)
* Get variables로 저번 단계에서 저장해둔 각 시간대의 생활인구수를 가져옵니다.
* 그 다음 Formula Step을 통해 저녁시간 대 생활인구수가 점심시간 대 생활인구수보다 많은 지 비교하게되고 이 결과는 Boolean, 논리형 데이터로 참{True} or 거짓{False}로 나오게 됩니다.
* 이 결과는 Job파일 안에서 Transformation이 순차적으로 실행되는 도중, 이 Transformation 다음에 어떤 Transformation을 실행할 지 결정하게 됩니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드6.PNG?raw=true)
* XML input Step을 통해 데이터를 가져옵니다.
  * 미리보기로 대략적인 데이터의 형태를 파악합니다.
  * male20to24, male25to29 등... 연령대 및 성별이 지나치게 세분화되어 있습니다.

<br/>

<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드7.PNG">

* 영업 시간대가 아닌 시간대의 데이터를 필터링합니다.
* 저녁시간대를 기준으로 설명하면 hour 데이터필드의 값이 17보다 크거나 같은, 즉 5시 이후의 데이터만 가져오도록 조건을 겁니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드8.PNG?raw=true)

* Formula Step을 통해 4개의 필드를 생성합니다.
* 각각 청년 남성,장년 남성,청년 여성,장년 여성의 데이터를 담을 데이터필드입니다.
* 그 다음 각 필드에 해당하는 필드들의 값을 더하여 (SUM함수를 활용하여) 넣습니다. 

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드9.PNG?raw=true)

* Select values Step을 통해 이미 집계가 끝나 의미가 없는 세부 연령대 별 데이터 필드를 삭제합니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드10.PNG?raw=true)

* 타겟 시간대의 한 시간 당 평균 생활인구 수를 구하기 위해 Memory group by Step을 활용합니다.
* 각 데이터 필드의 값을 각각 집계하여 각 타겟층 별 평균 인구 수를 구합니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드11.PNG?raw=true)

* 이렇게 처리된 결과를 XML파일로 저장합니다.
* 2차 데이터 폴더 안에 저장되며, 이 안의 내용은 추가 데이터 처리 과정의 원본이 되거나 시각화의 대상이 됩니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드12.PNG?raw=true)

* Formula Step을 활용한 다음 max 함수를 사용해 각 데이터 필드의 값을 비교하여 최대 값을 지닌 데이터 필드의 값을 TopCust라는 데이터 필드의 값으로 넣습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드13.PNG?raw=true)

* targetGender, targetHour, targetAge 데이터 필드를 새로 생성하고 그 안에 타겟 성별, 시간대, 연령 정보를 넣습니다.
* Modified JavaScript value Step을 활용하여 간단한 Switch Case 문을 자바스크립트로 구현하였습니다.
* 맨 위의 3줄은 데이터를 담을 자바스크립트 변수를 선언해둔 것입니다.
* 그 다음 Switch Case문이 돌아가고, TopCust 데이터 필드의 값을 가져와 그 것이 어떤 데이터필드의 값과 같은 지 비교문을 돌립니다.
* 만약 TopCust필드의 값이 특정 타겟층의 필드값과 동일하다면 위에 선언한 변수 3개에 해당 타겟층의 정보가 입력되게 됩니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드14.PNG?raw=true)

* 이렇게 얻어낸 타겟 정보를 변수에 담아 다음 단계로 전달합니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드15.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/sample_gen_row/슬라이드16.PNG?raw=true)

<br/>
다음 게시물 #7에선 '최종 결과 도출 및 시각화'에 대한 내용이 이어질 예정입니다.

더 자세한 설명이 필요하시면 해당 예제를 설명한 영상을 참고하여 주십시요 (수정중)