## 04. Deployment

### Step 1 / Create github repository & vercel account

### Step 2 / CSS Modules

- CSS 모듈화 전 global style을 만들어야함
  
  * `/styles/global.css` 폴더 생성

  ```css
  body {
    background-color: #252525;
  }
  ```

  * `/app/layout.tsx` 파일에 `/styles/global.css`를 import

  ```tsx
  import "../styles/global.css"; // css 추가
  import { Metadata } from "next";
  import Navigation from "../components/navigation";

  //...
  ```

- component.module.css 파일 생성하기

  * `/components` 또는 `/styles` 폴더 아래에 `navigation.module.css` 파일을 생성

  ```css
  .nav {
    background-color: red;
  }
  ```

  * `/components/navigation.tsx` 파일 내 다음과 같이 import

  ```tsx
  "use client";

  import Link from "next/link";
  import { usePathname } from "next/navigation";
  import { useState } from "react";
  import styles from "../styles/navigation.module.css"; // css 임포트

  export default function Navigation() {
    return (
      <nav className={styles.nav}></nav>
    );
  }
  ```

<hr />

### Dynamic Metadata

- `/app/(movies)/movies/[id]/page.tsx` 파일내 `generateMetadata()` 비동기 함수 생성 (data fetching하는 함수)

```tsx
interface IParams {
  params: {id: string}
}

export async function generateMetadata({params: {id}}: IParams){
  return {
    title: "",
  }
}

export default async function MovieDetailPage({params: {id}}: IParams){
  //...
}
```

- 하위 컴포넌트인 `MovieInfo` 컴포넌트 파일(`movie-info.tsx`) 내 `getMovie()`함수를 export로 바꿔줌

```tsx
export async function getMovie(id: string) {
  console.log(`Fetching movies: ${Date.now()}`);
  await new Promise((resolve) => setTimeout(resolve, 5000));
  const response = await fetch(`${API_URL}/${id}`);

  return response.json();
}
```

- `/app/(movies)/movies/[id]/page.tsx` 파일내 `getMoive()`함수를 import 하고 `generateMetadata()` 함수를 다음과 같이 작성해줌

```tsx
import { Suspense } from "react";
import MovieInfo, { getMovie } from "../../../../components/movie-info"; // getMovie() 함수 임포트
import MovieVideos from "../../../../components/movie-videos";

export async function generateMetadata({params: {id}} : IParams) {
  const movie = await getMovie(id);

  return {
    title: movie.title,
  };
}
```


