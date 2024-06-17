## 개요
북마크나 검색버튼등 여러 아이콘을 svg 형태로 가져올려고 합니다. 이미지 깨짐을 방지하기 위해서 백터형식인 SVG을 사용할려고 하는것인데
Next.js에서 그대로 import해오면 에러가 발생하는 오류가 있었습니다.


## 해결방안
지금은 따로 webpack으로 처리해주는것이 없어서 오류가 발생하는것인데 @svgr/webpack devDependencies로 패키지를 설치해주시고
next.config.msj의 nextConfig을 이렇게 수정해주면 됩니다.
```jsx
const nextConfig = {
    webpack(config){
        config.module.rules.push({
            test : /\.svg$/,
            use : ["@svgr/webpack"]
        })
        return config;
    }
};
```