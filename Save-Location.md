## ✌️ Daum Postcode
- 대표적인 대한민국의 주소 라이브러리
```jsx
import { useDaumPostcodePopup } from 'react-daum-postcode';
const open = useDaumPostcodePopup(scriptUrl);

const handleClick = () => {
    open({ onComplete: handleComplete });
};

<AddressBtn type="button" onClick={handleClick}>
   주소검색하기
</AddressBtn>
```

## 🔥 Local
- Daum Postcode 검색된 주소를 기반으로 위도와 경도 가져 오기
```jsx
	const handleComplete = (data: Address) => {
		const config = {
			headers: {
				Authorization: `KakaoAK ${process.env.NEXT_PUBLIC_KAKAO_RESTAPI}`,
			},
		};
		const url = `https://dapi.kakao.com/v2/local/search/address.json?query=${data.address}`;
		axios.get(url, config).then(function (result) {
			if (result.data !== undefined || result.data !== null) {
				if (result.data.documents[0].x && result.data.documents[0].y) {
					console.log('x:', result.data.documents[0].x, 'y:', result.data.documents[0].y);
					props.setSellerLocationInput({
						address: result.data.documents[0].address.address_name,
						addressDetail: result.data.documents[0].address.region_2depth_name,
						lat: result.data.documents[0].y,
						lng: result.data.documents[0].x,
					});
				}
			}
		});
	};
```

## 🎉 Kakao Map
- 경도와 위도 값으로 지도를 표시
```jsx
export function useWriteKakaoMapPage({ sellerLocationInput }: IPropsWrite) {
	useEffect(() => {
		const script = document.createElement('script');
		script.src = `//dapi.kakao.com/v2/maps/sdk.js?autoload=false&appkey=${process.env.NEXT_PUBLIC_KAKAO_JAVASCRIPT}`;
		document.head.appendChild(script);
		script.onload = () => {
			window.kakao.maps.load(function () {
				const container = document.getElementById('map'); //지도를 담을 영역의 DOM 레퍼런스
				const options = {
					//지도를 생성할 때 필요한 기본 옵션
					center: new window.kakao.maps.LatLng(
						sellerLocationInput.lat === 0 ? 37.4485371374725 : sellerLocationInput.lat,
						sellerLocationInput.lng === 0 ? 127.055036215823 : sellerLocationInput.lng,
					), //지도의 중심좌표.
					level: 3, //지도의 레벨(확대, 축소 정도)
				};

				const map = new window.kakao.maps.Map(container, options); //지도 생성 및 객체 리턴
				// 마커가 표시될 위치입니다
				const markerPosition = new window.kakao.maps.LatLng(
					sellerLocationInput.lat === 0 ? 37.4485371374725 : sellerLocationInput.lat,
					sellerLocationInput.lng === 0 ? 127.055036215823 : sellerLocationInput.lng,
				);
				// 마커를 생성합니다
				const marker = new window.kakao.maps.Marker({
					position: markerPosition,
				});
				// 마커가 지도 위에 표시되도록 설정합니다
				marker.setMap(map);
			});
		};
	}, [sellerLocationInput.lat]);
}
```

## 🤔 Kakao Map / Daum Postcode / Local 같이 사용한 이유
- 세가지 꿀 조합
>`Daum Postcode`는 한국에서 제일 유명한 주소를 찾는 라이브러리로 거의 필수 사항이였습니다. 주소를 도로명과 지번주소로 검색을 할 수 있으며,  `Daum Postcode` 자체에서 팝업으로 open과 complete시 이벤트를 할 수 있는 점이 좋았습니다. 하지만, `map`에는 경도와 위도가 있어야 표시가 가능한데 그 부분을 보완하기 위하여, `Local`기능을 사용하여 `Daum Postcode`에서 전달 받은 주소값으로 위도와 경도를 얻었습니다.
- kakao developers
>공교롭게도 3가지 모두 kakao에서 제공하는 기능이었습니다. 제가 사용한 기능들 말고도 커스터마이징을 통해 지도를 사용할 수 있는 방식이 많았습니다.