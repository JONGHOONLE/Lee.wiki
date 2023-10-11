1. 저는 부산광역시 금정구에 거주하고 자취를 하면서 몸이 아픈 경우 혼자 병원에 가야하는 경우가 많았습니다. 어디가 아픈지에 따라 가야하는 병원이 다르기때문에 금정구에 있는 병원이 어디에 위치해있는지 표시해보기로 결정했습니다. 
우선 국가공간정보포털에 로그인해 오픈마켓에서 국토교통부가 제공하는 연속지적 중 부산 금정구의 연속지적을 다운받았습니다. 
![1번](https://github.com/JONGHOONLE/Lee/assets/144403488/ea475c97-881d-46e6-b5ff-036bfd4e4a1f)

압축을 풀고 shp파일을 qgis에 레이어추가했습니다.
![2번](https://github.com/JONGHOONLE/Lee/assets/144403488/2d8a4be2-ba5c-4576-a718-2777c2689368)

좌표계를 Korea 2000 / Central Belt 2010 , 권한 ID를 EPSG:5186 으로 설정합니다.
![5번](https://github.com/JONGHOONLE/Lee/assets/144403488/1b74ead5-1114-4071-bb73-1b146c40d6c7)

연속지적과 openstreetmap의 좌표계가 일치함을 확인할 수 있었습니다.
![6번](https://github.com/JONGHOONLE/Lee/assets/144403488/2fc3f77d-4410-4716-8086-89fbbcb31b3e)

부산공공데이터포털사이트에서 부산시 종합병원 데이터를 csv파일로 다운받았습니다.
![4번](https://github.com/JONGHOONLE/Lee/assets/144403488/335988fe-8d3e-4e2c-99bf-0b5a5231b101)

구분자로 레이어 추가를 하였습니다. x좌표계를 경도, y좌표계를 위도로 설정하였습니다.
![7번](https://github.com/JONGHOONLE/Lee/assets/144403488/a109f890-4e98-4e10-8d54-b86e96a3bd0e)

큰 길과 번화가에 종합병원이 많이 분포되어있음을 확인하였습니다.
![8번](https://github.com/JONGHOONLE/Lee/assets/144403488/f755c9b1-8b2d-4e5e-bddc-c1470e723862)

인터넷에서 금정구 행정지도를 다운받아서 지리참조자에 지도 그림파일을 넣고 gcp 점 10개를 찍고 지오레퍼런싱을 실행하였습니다.
![11번](https://github.com/JONGHOONLE/Lee/assets/144403488/80a699c5-b16c-4c2f-8b86-3b661a8d9754)

지도 그림이 다소 깨지게 나왔고, 손으로 직접 점을 찍다보니 경계면에 조금의 오차가 발생하였습니다. 하지만 투영도를 낮추어 다운받은 지도 그림파일과 openstreetmap의 금정구 부분이 어느정도 맞게 됨을 확인할 수 있었습니다. 
![12번](https://github.com/JONGHOONLE/Lee/assets/144403488/75825855-89d6-4b8c-953e-2fa9941433c2)







