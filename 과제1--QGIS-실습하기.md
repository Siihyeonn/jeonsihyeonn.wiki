1.shp파일 불러오기

국가공간정보포털에서 대구의 경계지역을 다운받기 위해 .shp 파일을 다운로드 하여 붙였다.

<img width="744" alt="스크린샷 2023-10-11 191618" src="https://github.com/Siihyeonn/jeonsihyeonn/assets/144416479/36d6a261-c3d0-474e-942a-bc3937d88437">






openstreetmap을 열어주면 다음과 같이 나온다

<img width="734" alt="스크린샷 2023-10-11 191830" src="https://github.com/Siihyeonn/jeonsihyeonn/assets/144416479/dddb52c8-b0fe-4ddf-86d7-f396ac7a842a">





2. spread sheet 파일 가져오기


테이블 자료를 다운받기 위해 대구 공공데이터 포털에서 대구 북구 교통사고 다발 지역에 관한 cvs파일을 다운받고 qgis에 주면 다음과 같이 나온다.

<img width="1251" alt="스크린샷 2023-10-11 175120" src="https://github.com/Siihyeonn/jeonsihyeonn/assets/144416479/5e60a89a-1f32-4684-a8d9-a2086f57d39e">





좌표계 맞춰주고 .shp파일에 있는 emd_nm을 조인시켜주었다 조인의 결과는 다음과 같다.



<img width="647" alt="스크린샷 2023-10-11 192351" src="https://github.com/Siihyeonn/jeonsihyeonn/assets/144416479/e2fe450b-d24b-43ab-9361-a47c9644f95d">


<img width="615" alt="스크린샷 2023-10-11 192743" src="https://github.com/Siihyeonn/jeonsihyeonn/assets/144416479/d1fe7d5d-7755-49c0-a4c5-ba5e67a9be27">





<img width="1279" alt="스크린샷 2023-10-11 193233" src="https://github.com/Siihyeonn/jeonsihyeonn/assets/144416479/81524ce5-4a11-4c6f-ace6-8dd3cffba34e">







3. 지오레퍼런싱 수행


대구 북구의 지도 자료를 가져왔다.



<img width="945" alt="스크린샷 2023-10-11 182645" src="https://github.com/Siihyeonn/jeonsihyeonn/assets/144416479/303c277b-b7e9-4194-9ce3-780ac8861731">





<img width="879" alt="스크린샷 2023-10-11 182147" src="https://github.com/Siihyeonn/jeonsihyeonn/assets/144416479/0af3f814-6d2d-4cdf-8b89-ed28e82d5f11">





지오레퍼런싱을 통하여 대구 북구의 교통사고 다발지역을 gcp10개를 찍어보았다.



<img width="691" alt="스크린샷 2023-10-11 185322" src="https://github.com/Siihyeonn/jeonsihyeonn/assets/144416479/3668b5ad-8cd9-4fbd-b688-be3cc3d8b824">



지오레퍼런스를 실행한 결과는 다음과 같다.


<img width="1270" alt="스크린샷 2023-10-11 185357" src="https://github.com/Siihyeonn/jeonsihyeonn/assets/144416479/976a47a0-31e3-4c67-a84c-d4969af463b0">



<img width="766" alt="스크린샷 2023-10-11 185428" src="https://github.com/Siihyeonn/jeonsihyeonn/assets/144416479/8e832ddd-9de7-485e-a24f-63d10cc4bbfb">



