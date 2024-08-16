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

