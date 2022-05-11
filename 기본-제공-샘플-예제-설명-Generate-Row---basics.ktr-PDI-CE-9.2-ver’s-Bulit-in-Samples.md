## 키보드의 Ctrl키를 누른 상태에서 마우스 가운데의 휠을 조작하여 브라우저 크기를 확대한 다음 보는 것을 추천드립니다. (대략 130% ~ 200% 추천)

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드0.PNG?raw=true)

* Pentaho CE 9.2 버전(PDI)을 설치하면 기본 제공되는 샘플 예제에 대한 설명입니다. 
  * Generate Row - basic.ktr 파일 관련 설명입니다.
  * Input 카테고리의 Generate rows Step의 기능과, 다른 Step에서도 보편적으로 사용되는 필드 설정란에 대한 설명이 주입니다.

* 각 과정을 캡쳐하고 편집한 슬라이드 이미지들과 부연 설명을 위한 텍스트가 주 내용입니다.
* 처음에 이미지를 하나 표출하고 그 아래에 설명이 있는 식으로 작성하였으니 참고 바랍니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드1.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드2.PNG?raw=true)
* Pentaho CE 버전을 PDI만 설치하면 data-integration이라는 폴더가 생기며 그 안에 samples 폴더를 살펴보시면 됩니다.
* Pentaho EE 버전은 Pentaho/design-tools/ 디렉토리 안에 data-integration이라는 폴더가 생기며 이 안에 동일하게 samples 폴더가 있습니다.
<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드3.PNG?raw=true)

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드4.PNG?raw=true)

* Generate rows Step을 통해 데이터 Row를 생성하고 그 값을 Dummy Step에 있는 그대로 적재하는 샘플입니다.
* 다른 샘플 예제에서도 이 두 Step을 각각 테스트 데이터 생성용 & 실행 결과 적재용으로 많이 활용합니다.

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드5.PNG?raw=true)
* 기본 내장 Sample 예제는 이미 완성된 Sample들을 제공하므로 바로 실행하여 결과를 살펴볼 수 있습니다.
* 이 Sample은 Generate rows에 어떤 설정을 입력하였을때 어떤 값이 나오는지 살펴볼 수 있게끔 구성되어있습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드6.PNG?raw=true)
* 세부 설정을 위에서부터 살펴보겠습니다.
* Step 편집창의 '제한' 설정은 이 Step을 통해 생성해낼 데이터 Row의 개수를 의미합니다.
* 현재 이 설정값이 10으로 되어있기 때문에 결과 데이터셋에 Row가 10개 생성된 것입니다.
<br/>

<img src="https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드7.PNG">

* 필드 관련 설정 같은 경우엔 현재 예제에서 적용된 설정들만 정리해놓았습니다.
* 이 필드 관련 설정은 다른 Step에서도 동일하거나 유사한 형태로 사용됩니다.
* 이 설정값을 어떻게 입력하느냐에 따라 다른 데이터가 생성되게 됩니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드8.PNG?raw=true)

* 이름은 말 그대로 필드의 이름을 의미하며 이 이름은 중복되면 안 됩니다.
* 실행 결과에서도 보이듯이 입력한 이름이 그대로 결과 데이터셋의 필드명이 된 것을 알 수 있습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드9.PNG?raw=true)

* 필드 별로 살펴보겠습니다.
* 실수 (소수점이 포함된 숫자)형 데이터를 받는 FieldAsNumber는 데이터형, 소수, 값, Set empty string? 설정이 되어있습니다.
* 소수는 어떤 문자를 소수점으로 사용할 지 입력하는 설정란입니다.
* Set empty string?의 경우, 이 설정을 예로 바꾸면, 설령 '값' 설정란에 어떤 값이 입력되어 있어도 그 값이 나오지 않고 '공백' 문자열이 입력되어, 해당 필드의 모든 값이 텅빈 상태로 입력되게 됩니다.
* 이 필드 같은 경우엔 값에 입력한 값이 별 수정 없이 있는 그대로 출력되는 것을 볼 수 있습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드10.PNG?raw=true)

* String ( 문자열 ) 데이터형을 입력받으며 길이 설정을 20으로 해둔 필드입니다.
* Test라는 글자는 4자리 밖에 되지 않지만, 나머지 16자리를 다른 문자 등으로 채우지는 않으며 결과에 있는 그대로 나옵니다.
* String 타입에 '길이'라는 설정이 적용되는 방식은 숫자형 데이터에 '길이' 설정이 적용되는 방식과 약간 다릅니다.
* 자세한 내용은 FieldAsBigNumber 필드 관련 설명 참조바랍니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드11.PNG?raw=true)

* 이번 샘플에서 유일하게 '형식' 설정이 된 필드입니다.
* 데이터형에 Date라는 날짜형 데이터를 입력받도록 세팅했기 때문에 형식 설정을 클릭하면 날짜 관련 포맷 양식이 나오게 됩니다.
* 데이터형에 다른 데이터형이 입력되었다면 해당 데이터형에 맞는 형식이 자동으로 나옵니다.
* 현재는 입력된 값 '2006-07-27'이라는 값이 형식에 입력된 날짜 표기법과 동일하여 있는 그대로 결과창에 나왔습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드12.PNG?raw=true)

* 결과 창에 표출되는 것은 'Y'라고 나오는데, 추후 DB 적재 관련 컨텐츠를 만들면서 이 값이 'Y'라고 입력이 되는지, Boolean 형 데이터가 입력되는지는 추후 컨텐츠를 통해 알려드리겠습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드13.PNG?raw=true)

* 5번째 필드는 형태가 상대적으로 단순합니다.
* Integer ( 소수점이 없는 정수 ) 데이터를 입력받으며 12345라는 값 외엔 별도 설정이 없어서 해당 값이 고스란히 나옵니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드14.PNG?raw=true)

* 마지막 필드는 '길이'와 '정밀도' 설정이 숫자형 데이터에 적용된 예시입니다.
* 특이사항으로 '정밀도' 설정에 입력된 값 만큼 소수점이 생성된 다음에 '길이'에 입력한 숫자만큼의 자리수를 채웁니다.
* 길이가 먼저 적용되었다면 000001.2345이런 식으로 되었을 수도 있는데, 정밀도 설정도 같이 적용되어 소수점이 5째 자리까지 표기된 다음에 길이가 적용되어 나머지 모자란 부분이 앞쪽에 0000이 채워져 최종적으로 00001.23450이라는 결과가 나왔습니다.

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드15.PNG?raw=true)

<br/>

![이미지없음](https://github.com/Pentaho-User-Group-Korea/Pentaho-User-Group-Korea.github.io/blob/main/case/wiki_post/sample_gen_row/슬라이드16.PNG?raw=true)

<br/>
계속해서 Pentaho의 기본 샘플에 대한 소개 컨텐츠를 만들어나가도록 하겠습니다.

더 자세한 설명이 필요하시면 해당 예제를 설명한 영상을 참고하여 주십시요 <https://youtu.be/P1guUMbVrXM>