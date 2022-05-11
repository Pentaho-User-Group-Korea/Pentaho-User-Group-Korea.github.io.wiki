## 키보드의 Ctrl키를 누른 상태에서 마우스 가운데의 휠을 조작하여 브라우저 크기를 확대한 다음 보는 것을 추천드립니다. (대략 130% ~ 200% 추천)

* 회사 직원 대상 설문조사에서 나온 애로사항 및 개선사항을 Pentaho CE 9.1 버전을 활용하여 처리하는 Case입니다.

* 각 과정을 캡쳐하고 편집한 슬라이드 이미지들과 부연 설명을 위한 텍스트가 주 내용입니다.
* 처음에 이미지를 하나 표출하고 그 아래에 설명이 있는 식으로 작성하였으니 참고 바랍니다.
* 사용한 데이터는 자체적으로 생성한 샘플 데이터입니다.

* 본 예제 관련 데이터 및 실행 파일들은 [깃헙 샘플 저장소](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/sample)에서 다운로드 받으신 다음 압축을 풀면 됩니다.
<br/>

<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/1.PNG">

* 이번 Case의 대략적인 시나리오입니다.
* 한 줄로 요약하자면 엑셀 파일 2개의 데이터를 취합해서 다시 엑셀 파일 2개로 내보내겠다는 것입니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/2.PNG?raw=true)

* 위의 시나리오를 도식화한 화면입니다.
* 영업 팀이 적은 애로사항은 청록색 계열로, 디자인 팀이 적은 내용은 붉은 색 계열로 표시했습니다.
* 맨 처음의 애로사항은 각 부서 별로 취합이 되어있습니다. - 슬라이드 왼쪽처럼
* 대상 부서에 따라 다시 취합하고 선별하고 분배하는 과정을 거치면 오른 쪽처럼 나오게 됩니다.
  * 영업 부서가 고칠 점은 영업 부서에게, 디자인 부서가 고칠 점은 디자인 부서에게 가게 됩니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/3.PNG?raw=true)
* 샘플 엑셀 파일의 실제 모습입니다.
* 일부러 헤더 및 시트명 등을 다르게 입력했습니다.
* 각 Excel input Step별로 조금씩 다른 설정 값을 입력하여 이 차이를 동일한 포맷으로 만들 것입니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/4.PNG?raw=true)

* PDI GUI화면에 나오는 Workflow는 위 슬라이드와 같습니다.
* input 2 -> output 2 구조입니다.
* 그 중간엔 2개의 Step이 배치되어 취합 및 분배의 역할을 맡습니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/5.PNG?raw=true)
* Excel input Step을 통하여 각 엑셀 파일 안에 담긴 데이터를 불러옵니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/6.PNG?raw=true)
* 파일 탭에서는 가져올 파일의 파일/디렉토리 정보를 입력해 파일을 가져옵니다.
* 파일 탭에서의 설정이 끝나면 시트 탭으로 넘어가 "워크시트 가져오기" 버튼을 통하여 읽어올 시트 리스트에 시트 정보를 세팅합니다.
  * 시작 로우와 시작 컬럼은 초기값이 0입니다. 디자인팀 애로사항 엑셀 파일은 첫 번째 줄과 첫 번째 칸부터 헤더가 시작되므로 그대로 놔두어도 됩니다.
* 시트 탭에서의 설정이 끝나면 필드 탭으로 넘어가 "헤더에서 필드 가져오기" 버튼을 눌러 헤더에 입력된 데이터 필드 명을 가져옵니다.

<br/>

<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/7.PNG">

* 파일 탭에서는 가져올 파일의 파일/디렉토리 정보를 입력해 파일을 가져옵니다.
* 파일 탭에서의 설정이 끝나면 시트 탭으로 넘어가 "워크시트 가져오기" 버튼을 통하여 읽어올 시트 리스트에 시트 정보를 세팅합니다.
  * 여기선 실제로 이 데이터들이 무엇인지 설명하는 데이터 필드 명이 담긴 헤더가 세 번째 칸(row)의 첫 번째 줄(field)부터 시작합니다.
  * 그래서 0,0(첫 번째 칸 & 첫 번째 줄)으로 되어있는 초기값을 2,0(세 번째 칸 & 첫 번째 줄)로 바꿔주어야 합니다.
* 시트 탭에서의 설정이 끝나면 필드 탭으로 넘어가 "헤더에서 필드 가져오기" 버튼을 눌러 헤더에 입력된 데이터 필드 명을 가져옵니다.
  * 엑셀 파일 안에서는 애로사항 및 개선점, 대상 부서라고 적혀있어서 맨 처음 필드를 가져왔을 땐 데이터 필드 명도 이렇게 되어있을 겁니다.
  * "애로사항 및 개선점"이라고 적혀있는 데이터 필드명을 "애로사항"으로, "대상 부서"라고 적혀있는 부분을 "대상"으로 바꾼 다음 확인을 눌러주십시요.
  * 그래야 디자인 팀의 데이터와 데이터 필드 구조가 동일해져서 취합을 할 수 있게 됩니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/8.PNG?raw=true)

* Append streams Step을 통해 취합을 합니다.
* Head hop에는 디자인팀으로부터 온 애로사항을 입력하여 해당 Step의 데이터를 먼저 불러와 위쪽 Row에 위치시킵니다.
* Tail hop에는 영업/기획 부서로부터 온 애로사항을 입력하여 해당 Step의 데이터를 나중에 불러와 아래쪽 Row에 위치시킵니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/9.PNG?raw=true)

* 취합된 데이터를 Filter rows Step을 통해 나눕니다.
* 조건에 부합하는 Row들(결과값이 True인 Row들)은 디자인 팀에 전달할 개선점 Step으로 향하게 됩니다.
* 조건에 부합하지 않는 Row들(결과값이 False인 Row들)은 영업/기획팀에 전달할 개선점 Step으로 향하게 됩니다. 
* 자세한 내용은 아래 슬라이드를 참고하여 주십시요.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/10.PNG?raw=true)

* 1번은 Filter rows Step으로 들어온 원본 데이터입니다. 애로사항 내용이 적혀있으며 대상 데이터 필드에 어느 팀을 대상으로 한 것인지도 나와있습니다. 
* 2번은 Filter rows Step 편집창으로 조건 입력란에 대상 데이터 필드의 값이 "디자인"과 같은가? 라는 조건이 걸려있습니다.
* 3-1 대상 데이터 필드의 값이 "디자인"과 동일한 Row들(결과값이 True인 Row들)은 디자인 팀에 전달할 개선점 Step으로 향하게 됩니다.
* 3-2 대상 데이터 필드의 값이 "디자인"과 동일하지 않은 Row들(결과값이 False인 Row들)은 영업/기획팀에 전달할 개선점 Step으로 향하게 됩니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/11.PNG?raw=true)

* 각 부서 별로 나뉘어진 데이터는 각각 엑셀 파일로 저장되게 됩니다.
* 자세한 세부 옵션은 아래 쪽 슬라이드에 나와있습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/12.PNG?raw=true)

* 먼저 디자인 팀의 개선점입니다.
* 파일 탭에서 결과를 저장할 디렉토리 및 파일명을 입력하였고, 내용 탭은 기본 옵션으로 놔두었습니다.
* Excel output 필드 탭에서 애로사항 탭만 남겨뒀기 때문에 디자인 팀이 고쳐야 할 애로사항만 엑셀 파일에 입력되었습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/13.PNG?raw=true)

* 영업/기획 팀에 전달할 개선점 Step 또한 거의 동일합니다.
* 파일 탭에서 결과를 저장할 디렉토리 및 파일명을 입력하였고, 내용 탭은 기본 옵션으로 놔두었습니다.
* Excel output 필드 탭에서 애로사항 탭만 남겨뒀기 때문에 영업/기획 팀이 고쳐야 할 애로사항만 엑셀 파일에 입력되었습니다.
* 각 부서 별 애로사항 내용은 다음 슬라이드에 자세히 나와있습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/14.PNG?raw=true)

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/15.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/16.PNG?raw=true)

* 펜타호의 장점은 이번 Case에서 수행한 것처럼, 각기 다른 형식의 데이터를 간단하게 취합하고 처리할 수 있다는 것입니다.
* 그리고 이렇게 처리 로직을 한 번 만들어두면 이 것을 재사용하기 쉽다는 장점 또한 있습니다. (처리 파일이 .ktr확장자 파일로 저장됨)
* 설령 담당자가 바뀐다고 하더라도, GUI 화면에 Workflow가 나와있기 때문에 이 처리 로직을 파악하고 재사용하기 쉽습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/compSurvey1/17.PNG?raw=true)

<br/>

더 자세한 설명이 필요하시면 해당 예제를 설명한 영상을 참고하여 주십시요
<https://youtu.be/1mzYl4MDe6E>