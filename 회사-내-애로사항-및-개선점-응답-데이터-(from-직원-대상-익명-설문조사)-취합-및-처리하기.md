## 키보드의 Ctrl키를 누른 상태에서 마우스 가운데의 휠을 조작하여 브라우저 크기를 확대한 다음 보는 것을 추천드립니다. (대략 130% ~ 200% 추천)

* 회사 직원 대상 설문조사에서 나온 애로사항 및 개선사항을 Pentaho CE 9.1 버전을 활용하여 처리하는 Case입니다.

* 각 과정을 캡쳐하고 편집한 슬라이드 이미지들과 부연 설명을 위한 텍스트가 주 내용입니다.
* 처음에 이미지를 하나 표출하고 그 아래에 설명이 있는 식으로 작성하였으니 참고 바랍니다.
* 사용한 데이터는 자체적으로 생성한 샘플 데이터입니다.

* 본 예제 관련 데이터 및 실행 파일들은 [깃헙 샘플 저장소](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/sample)에서 다운로드 받으신 다음 압축을 풀면 됩니다.
<br/>

<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/1.PNG">

* 이번 Case의 대략적인 시나리오입니다.
* 한 줄로 요약하자면 엑셀 파일 2개의 데이터를 취합해서 다시 엑셀 파일 2개로 내보내겠다는 것입니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/2.PNG?raw=true)

* 위의 시나리오를 도식화한 화면입니다.
* 영업 팀이 적은 애로사항은 청록색 계열로, 디자인 팀이 적은 내용은 붉은 색 계열로 표시했습니다.
* 맨 처음의 애로사항은 각 부서 별로 취합이 되어있습니다. - 슬라이드 왼쪽처럼
* 대상 부서에 따라 다시 취합하고 선별하고 분배하는 과정을 거치면 오른 쪽처럼 나오게 됩니다.
  * 영업 부서가 고칠 점은 영업 부서에게, 디자인 부서가 고칠 점은 디자인 부서에게 가게 됩니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/3.PNG?raw=true)
* 샘플 엑셀 파일의 실제 모습입니다.
* 일부러 헤더 및 시트명 등을 다르게 입력했습니다.
* 각 Excel input Step별로 조금씩 다른 설정 값을 입력하여 이 차이를 동일한 포맷으로 만들 것입니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/4.PNG?raw=true)

* PDI GUI화면에 나오는 Workflow는 위 슬라이드와 같습니다.
* input 2 -> output 2 구조입니다.
* 그 중간엔 2개의 Step이 배치되어 취합 및 분배의 역할을 맡습니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/5.PNG?raw=true)
* Excel input Step을 통하여 각 엑셀 파일 안에 담긴 데이터를 불러옵니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/compSurvey1/6.PNG?raw=true)
* 파일 탭에서는 가져올 파일의 파일/디렉토리 정보를 입력해 파일을 가져옵니다.
* 파일 탭에서의 설정이 끝나면 시트 탭으로 넘어가 워크시트 가져오기 버튼을 통하여 읽어올 시트 리스트에 시트 정보를 세팅합니다.
  * 시작 로우와 시작 컬럼은 초기값이 0입니다. 디자인팀 애로사항 엑셀 파일은 첫 번째 줄과 첫 번째 칸부터 헤더가 시작되므로 그대로 놔두어도 됩니다.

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