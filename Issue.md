
# 브라우저 보안 정책에 따른 STT API CORS 이슈 해결[(Posting)](https://medium.com/@hmy751/f-ton-%ED%95%B4%EC%BB%A4%ED%86%A4-%ED%9B%84%EA%B8%B0-interpersona-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EB%B0%9C%EA%B8%B0-ec58cb3cc7f8#:~:text=STT%20API%20%EC%9A%94%EC%B2%AD%2C%20CORS%20%EC%97%90%EB%9F%AC%20%EB%B0%9C%EC%83%9D)

프로젝트에서 녹음으로 답변을 응답하는 기능이 있어 음성파일을 텍스트로 변환하는 과정이 필요했습니다.

그래서 네이버 STT API를 통해서 오디오 파일을 텍스트로 변환하여 해당 기능을 구현하려고 했는데, 백엔드 개발 리소스가 부족한 상황으로 프론트에서 기능을 구현하려고 했습니다.

하지만 클라이언트 사이드에서 요청을 시도했으나 CORS 에러가 발생했고 클라이언트 사이드 요청을 지원하지 않는다고 판단해, Next js의 route handler를 통해 서버로 우회하여 요청을 했고 문제를 해결했습니다.

```tsx
// app/api/interview/route.ts

const CLIENT_SECRET = process.env.NEXT_PUBLIC_CLIENT_SECRET as string;
const INVOKE_URL = process.env.NEXT_PUBLIC_INVOKE_URL as string;
export async function POST(req: Request) {
  try {
    const formData = await req.formData();
    const response = await fetch(`${INVOKE_URL}/recognizer/upload`, {
      method: "POST",
      headers: {
        "X-CLOVASPEECH-API-KEY": CLIENT_SECRET,
      },
      body: formData,
    });
    if (!response.ok) {
      throw new Error("STT API request failed");
    }
    const data = await response.json();
    return new Response(JSON.stringify(data), { status: 200 });
  } catch (error: unknown) {
    if (error instanceof Error) {
      return new Response(error.message, { status: 500 });
    }
  }
}
```

# 녹음된 음성파일의 형태 변환 이슈 해결[(Posting)](https://medium.com/@hmy751/f-ton-%ED%95%B4%EC%BB%A4%ED%86%A4-%ED%9B%84%EA%B8%B0-interpersona-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EB%B0%9C%EA%B8%B0-ec58cb3cc7f8#:~:text=%7D%0A%20%20%7D%0A%7D-,%EC%9D%8C%EC%84%B1%20%EB%85%B9%EC%9D%8C%2C%20%ED%8C%8C%EC%9D%BC%20%ED%8F%AC%EB%A7%B7%20%EC%97%90%EB%9F%AC,-MediaRecorder%20API%EB%A5%BC)

녹음 기능을 구현할 때 MediaRecorder, Web API를 활용하여 음성파일을 `audio/wav`타입으로 지정하여 저장했습니다.

하지만 STT API 요청중 오디오 파일 형식 에러가 발생했습니다. 공식 문서에 보니 WAV 파일형식을 권장했고 저장 시 타입을 지정하고 콘솔에 출력해도 `audio/wav`가 출력되어 문제가 없다고 생각했습니다.

파일 형식에 대해 찾아보니 실제 파일 데이터의 비트 단위로 접근하여 헤더 정보를 확인해야 정확한 타입 정보를 알 수 있다고 했고 확인 결과 WAV파일로 저장되지 않고 `audio/webm`으로 저장되었습니다.

WAV파일로 저장하기 위해서는 AudioContext API를 활용하여 파일 데이터의 헤더 정보를 직접 지정해야 했으며 이는 직접 구현하기는 어렵다고 판단해 Recorderjs를 활용하여 구현했고 문제를 해결했습니다.

[Recorderjs/src/recorder.js at master · mattdiamond/Recorderjs](https://github.com/mattdiamond/Recorderjs/blob/master/src/recorder.js?source=post_page-----ec58cb3cc7f8--------------------------------#L155)

```ts
const handleRecord = async () => {
  ...

  const stream = await navigator.mediaDevices.getUserMedia({ audio: true });

  const audioContext = new window.AudioContext();
  const analyserNode = audioContext.createAnalyser();
  analyserNode.fftSize = 2048;
  const dataArray = new Uint8Array(analyserNode.fftSize);

  const recorder = new Recorder(audioContext);
  recorderRef.current = recorder;

  await recorderRef.current.init(stream);

  recorderRef.current.start().then(() => setIsRecording("recording"));

  const source = audioContext.createMediaStreamSource(stream);
  source.connect(analyserNode);

  ...
};

const finishRecord = async () => {
  ...

  const { blob } = await recorderRef.current.stop();
  const audioFile = new File([blob], "recording.wav", { type: "audio/wav" });

  ...
}
```

# 테스트 환경 개선 및 Jest/MSW 목킹 이슈와 해결법[(Posting)](https://medium.com/@hmy751/%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%99%98%EA%B2%BD-%EA%B0%9C%EC%84%A0%EA%B8%B0-jest-msw-%EB%AA%A9%ED%82%B9-%EC%9D%B4%EC%8A%88%EC%99%80-%ED%95%B4%EA%B2%B0%EB%B2%95-3f51a0fd9dca)

# Next.js 14 환경에서의 MSW 서비스 워커 등록 및 오류[(Posting)](https://medium.com/@hmy751/%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%99%98%EA%B2%BD-%EA%B0%9C%EC%84%A0%EA%B8%B0-jest-msw-%EB%AA%A9%ED%82%B9-%EC%9D%B4%EC%8A%88%EC%99%80-%ED%95%B4%EA%B2%B0%EB%B2%95-3f51a0fd9dca#:~:text=%EC%9D%B4%EC%8A%88%205%3A%20MSW%EC%99%80%20Next.js%2014%20%ED%98%B8%ED%99%98%20%EB%AC%B8%EC%A0%9C)

MSW를 활용하여 모의 서버를 통해 개발환경에 적용하여 실행하려고 했습니다.

MSW의 장점은 서버 개발 이전에 목킹을 구성해 실제 환경과 비슷한 상황에서 실행할 수 있다는 장점이 있어서 이를 활용하려고 했습니다.

하지만 실제 실행결과 msw 워커 등록되지 않아 구성한 목킹이 제대로 구현되지 않았습니다.

확인해보니 컴포넌트가 빌드 되기전에 등록처리가 되지않아 문제가 발생했습니다.

현재 프로젝트는 Next.js14 버전으로 앱 라우터 구조 방식인데 메인 레이 아웃이 서버 컴포넌트로 되어 있어 컴포넌트가 빌드되고 워커가 등록되어 데이터가 제대로 등록되지 않았습니다.

이를 해결하려면 어쩔수 없이 클라이언트 컴포넌트 처리로 워커를 등록하고 렌더링을 하는 구조로 구성했습니다.

그래서 실행시 특정 플래그를 통하여 특정 조건에서만 프로바이더를 통해 실행환경을 바꾸어 해결했습니다.

```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "ui": "tui",
  "tasks": {
    ...
    "dev:msw": {
      "cache": false,
      "persistent": true
    },
}
```

```json
// apps/frontend/package.json
{
  "name": "@apps/frontend",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev:msw": "NEXT_PUBLIC_USE_MSW=true next dev",
```

```tsx
export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  const isUseMsw = process.env.NEXT_PUBLIC_USE_MSW;

  return (
    <html lang="en">
      <body className={noto_sans_kr.className}>
        {!isUseMsw ? (
          <LayoutWithProviders>{children}</LayoutWithProviders>
        ) : (
          <MSWProvider>
            <LayoutWithProviders>{children}</LayoutWithProviders>
          </MSWProvider>
        )}
      </body>
    </html>
  );
}
```


# Turborepo 기반 모노레포 환경의 패키지 의존성 문제

Turborepo를 활용한 모노레포 환경에서 공통 패키지를 분리하여 개발한던 중 패키지 의존성 및 빌드 관련 이슈를 경험했습니다.

1. Storybook 빌드 이슈

repo/ui와 apps/frontend의 storybook 설정을 repo/storybook-config로 분리했습니다.

기존의 각 패키지에서 실행되던 Storybook이 분리후에는 제대로 실행이 되지 않았습니다. Jest에서는 설정을 패키지로 분리하여 실행한 결과 잘 되었지만 Storybook에서는 에러가 발생했습니다.

확인해보니 Jest에서는 타입스크립트 파일을 직접 빌드하지만, Storybook은 직접 빌드할 수 없어 생긴 문제였습니다.

그래서 직접 빌드가 필요하다 생각해 tsup을 활용하여 Storybook을 실행하기전에 turbo.json에서 명령어로 패키지를 미리 빌드하고 스토리북을 실행하도록 하여 문제를 해결했습니다.

```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "ui": "tui",
  "tasks": {
    ...
    "ui-storybook": {
      "dependsOn": ["^build:storybook-config"]
    },
    "apps-storybook": {
      "dependsOn": ["^build:storybook-config"]
    },

// storybook-config/package.json
{
  "name": "@repo/storybook-config",
  "version": "0.1.0",
  "private": true,
  "main": "./dist/main.js",
  "types": "./dist/main.d.ts",
  "files": [
    "dist"
  ],
  "scripts": {
    "build:storybook-config": "tsup"
  }
}
```

물론 다시 생각해보니 tsc 자체 기능으로 타입스크립트 파일을 빌드하여 쉽게 해결할 수 있어 추후에는 tsc 명령어를 추가형 수정할 계획입니다.

2. 공용 스토어 의존성 문제

apps/frontend, repo/ui에 공통적으로 사용되는 useToastStore 스토어를 패키지로 분리하여 관리하고자 했습니다.

repo/store에 분리하여 구현한 뒤 apps/frontend에서는 정상적으로 동작했지만, repo/ui에서는 해당 스토어를 스토리북에 적용할 때 파일을 불러오지 못하는 타입에러가 발생했습니다.

스토리북처럼 dist에 파일을 빌드를 해도 해결이 되지 않아 두 패키지의 차이점을 확인하는 과정에서 각 tsconfig.json이 상속받는 typescript-config의 nextjs.json, react-library.json이 다르다는 것을 확인했습니다.

속성 비교중 allowJs 속성이 다르다는 점을 확인하고 에러가 해결했습니다. 확실히 문제점을 찾고자 다시 속성을 원래대로 복구했더니 에러가 해결된 상태였습니다.
이전에도 편집기의 tsc 캐시 삭제 및 재실행을 반복했었던 상황이기에 정확한 문제는 알 수 없다 판단했고 에러는 해결했습니다.

위 문제들을 해결하면서 **tsc와 에디터의 자동 실행이 완전하지 않을수 있다고 판단했고, 사전에 패키지를 dist로 확실히 빌드하는 과정을 거치고 설정 충돌이 생기지 않도록 주의하는 것이 중요하다고 생각했습니다.** 추후에 일관적으로 프로젝트에 적용할 예정입니다.
