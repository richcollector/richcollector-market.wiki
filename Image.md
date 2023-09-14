## 🧨 가짜 URL 제공
- Blob Image
>이미지를 업로드 할 때, 어떤 이미지를 올렸는지 확인을 시켜주기 위하여 가짜 URL을 만들어 사용자에게 보여주었습니다. 업로드를 하고 올린 URL로 이미지를 보여주면, 이미지를 등록하지 않는 경우 해당 버킷에 이미지찌꺼기가 남을 수 있고, 업로드 후 이미지를 보여주어야 하기에 빠른 속도를 위해 선택하게 되었습니다.  
```jsx
const result = URL.createObjectURL(file);
```

## 🎉 여러개의 파일
- Promise.All
>한 번에 여러개의 파일을 올릴 때는 하나씩 올리면서 기다리는 것보다 한 번에 요청하여 모든 파일 작업이 끝나면 넘어가는 식으로 진행하는 것이 빠릅니다. for문으로 돌려서 파일을 올리는 경우가 있는데, 이는 권장하지 않는 방법으로 사용을 지양해야합니다.
- 잘못된 방식
>=== 이미지 업로드 ===: `2791.2138671875 ms`의 결과
```jsx
console.time('=== 이미지 업로드 ===');
for (let i = 0; i < productInfoInput.files.length; i++) {
	try {
		const result = await uploadFile({ variables: { file: productInfoInput.files[i] } });
		if (result.data?.uploadFile.url) newFileRealUrls[i] = result.data?.uploadFile.url;
	} catch (error) {
		if (error instanceof Error) Modal.error({ content: error.message });
	}
}
console.timeEnd('=== 이미지 업로드 ===');
```
- 변경된 방식
>=== 이미지 업로드 ===: `1465.462890625 ms`의 결과
>
```jsx
console.time('=== 이미지 업로드 ===');
await Promise.all(
	productInfoInput.files.map(async (file, index) => {
		try {
			const result = await uploadFile({ variables: { file } });
			newFileRealUrls[index] = result.data?.uploadFile.url ?? '';
		} catch (error) {
			if (error instanceof Error) Modal.error({ content: error.message });
		}
	}),
);
console.timeEnd('=== 이미지 업로드 ===');
```
- 결과 
>`2791.2138671875 ms`에서 `1465.462890625 m` 반이나 줄어든 것을 확인 할 수 있다.