## 개요
기본 repo에서 새롭게 작성하는 도중 axios에서 fetch로 옮기고 있을때 use client에서 cors 오류가 발생을 했습니다.


## 해결방안
기본 react에서는 http-proxy-middleware을 사용했었지만 next.js에는 다른방식을 사용하는 것 같았습니다.
next.config.mjs에 rewrites을 추가해서 해당 주소로 요청을 보내면 cors 우회가 가능했습니다.
```tsx
/** @type {import('next').NextConfig} */
const nextConfig = {
    async rewrites(){
        return [
            {
                source: '/back/:path*',
                destination: `${process.env.API_URL}/:path*`,
            },
        ]
    }
};

export default nextConfig;
```



참고 자료
https://velog.io/@oluzr/Next.js14-CORS-Proxy-%EC%84%A4%EC%A0%95