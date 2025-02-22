
# Redux-Saga를 활용한 복잡한 채팅 상태 관리를 안정적이고 직관적인 사용자 경험 제공하기, [Posting](https://medium.com/@hmy751/f-ton-%ED%95%B4%EC%BB%A4%ED%86%A4-%ED%9B%84%EA%B8%B0-interpersona-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EB%B0%9C%EA%B8%B0-ec58cb3cc7f8#:~:text=Redux%2DSaga%EB%A5%BC%20%ED%99%9C%EC%9A%A9%ED%95%9C%20%ED%94%84%EB%A1%AC%ED%94%84%ED%8A%B8%20%EB%8C%80%ED%99%94%20%EC%83%81%ED%83%9C%20%EA%B4%80%EB%A6%AC)

인터뷰 프로세스 중 채팅 기능은 비동기 로직이 복잡하게 얽혀 있고 또 흐름을 일관적으로 제어하는게 중요하다고 판단했습니다.

그래서 채팅 상태관리와 관련 비동기 요청을 일정한 흐름으로 같이 구현할 수 있도록 Redux-Saga를 활용하여 구현했습니다.

Redux-Saga로 구현한 결과 인터뷰 시나리오를 부드럽게 이어지도록 구현할 수 있고 또 로직을 체계화 하며 추후 관련 기능 확장이나 유지보수에도 용이하게 구조화하여 설계했습니다.

```tsx
// RecordButton.tsx

dispatch({ type: SEND_RECORD, payload: { formData } });

...

// chat/saga/index.ts

export function* watchRecord() {
  yield takeLatest(SEND_RECORD, speechToTextSaga);
}

...

// chat/saga/speechToTextSaga.ts

export function* speechToTextSaga(action: SendRecordAction): Generator<any, void, any> {
  try {
    yield call(delay, 200);

    yield put(triggerContent({ speaker: ChatContentSpeakerType.user }));
    yield call(delay, 500);

    const data: SpeechToTextData = yield call(fetchSpeechToText, {
      formData: action.payload.formData,
    });
    const chatId: number = yield select(selectChatState);
    const trySpeechCount: number = yield select(selectTrySpeechCount);

    if (data?.text) {
      yield put(updateContent({ content: data.text }));
      yield* requestInterviewSaga({
        type: REQUEST_INTERVIEW,
        payload: { content: data.text as unknown as string, chatId },
      });
      yield put(resetTrySpeechCount());
      return;
    }

    if (data.text === '' && trySpeechCount < 3) {
      useToastStore
        .getState()
        .addToast(STT_ERROR_TOAST);
      yield put(removeContent());
      yield put(increaseTrySpeechCount());
      return;
    }

    throw new Error('녹음 변환 에러');
  } catch (err) {
    useToastStore
      .getState()
      .addToast(STT_NETWORK_ERROR_TOAST);
    yield put(removeContent());
  }
}

...

// chat/saga/requestInterviewSaga.ts

export function* requestInterviewSaga(action: RequestInterviewAction): Generator<any, void, any> {
  try {
    if (action.type === START_CHAT) {
      yield put(startChat({ id: action.payload.chatId }));
    }
    const chatId: number = yield select(selectChatState);

    yield call(delay, 200);

    yield put(triggerContent({ speaker: ChatContentSpeakerType.bot }));
    yield call(delay, 500);

    const data: AIChatData = yield call(fetchAIChat, {
      chatId,
      content: action.payload.content,
    });

    if (data.content) {
      yield put(updateContent({ content: data.content as unknown as string }));
    } else {
      yield put(removeContent());
      yield put(errorContent());
    }
  } catch (err) {
    useToastStore
      .getState()
      .addToast(AI_NETWORK_ERROR_TOAST);
    yield put(removeContent());
  }
}

```

# 인터뷰 과정의 자연스러운 흐름을 위한 예외 처리 전략 구현,[Posting](https://medium.com/@hmy751/%EC%9E%90%EC%97%B0%EC%8A%A4%EB%9F%AC%EC%9A%B4-%EC%82%AC%EC%9A%A9%EC%9E%90-%EA%B2%BD%ED%97%98%EC%9D%84-%EC%A0%9C%EA%B3%B5%ED%95%98%EA%B8%B0-%EC%9C%84%ED%95%9C-%EC%9D%B8%ED%84%B0%EB%B7%B0-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4%EC%9D%98-%EC%98%88%EC%99%B8%EC%B2%98%EB%A6%AC-%EC%A0%84%EB%9E%B5-34fba16bdf9c)

인터뷰 프로세스 중 채팅 기능은 특성상 많은 과정이 필요합니다.

사용자 녹음 ⇒ 녹음 파일 생성 ⇒ STT 텍스트 변환 ⇒ 답변 생성 ⇒ 답변 요청 ⇒ 답변 응답 생성 등 여러 과정이 있으며, 이때 에러가 발생할 경우 단순히 메시지를 사용자에게 전달하여 처리할 수도 있지만 그렇게 되면 자연스럽게 이어가지 못할 수도 있습니다.

그래서 해당 구간마다 상황에 맞는 에러처리 또는 선택지를 제시하여 인터뷰 과정을 자연스럽게 이어갈 수 있도록 노력했습니다.

예를 들어

- STT API 요청 실패시 자동 재시도 및 재시도 횟수에 따른 예외처리

```ts
export function* speechToTextSaga(action: SendRecordAction): Generator<any, void, any> {
  try {
    ...

    if (data.text === '' && trySpeechCount < 3) {
      useToastStore
        .getState()
        .addToast(STT_ERROR_TOAST);
      yield put(removeContent());
      yield put(increaseTrySpeechCount());
      return;
    }
```

- AI 응답 에러시 답변 재녹음 또는 기존 메시지의 재요청등의 선택지 제시

```tsx
// ChatSection.stories.tsx
export const WithInterviewerChatError: Story = {
  args: {
    interviewerImg: mockInterviewer.imgUrl,
    userImg: mockUser.imageSrc,
  },
  decorators: [
    (Story) => (
      <div style={{ height: "200px" }}>
        <Story />
      </div>
    ),
    (Story) =>
      withMockStore(Story, [
        mockInterviewerChatContent,
        mockUserChatContentWithInterviewerError,
      ]),
  ],
};
```

등 다양한 전략을 수립하여 계속해서 인터뷰 과정을 이어갈 수 있도록 했습니다.

# 확장 가능한 컴포넌트 아키텍처 설계 및 모노레포 구조화, [Posting](https://medium.com/@hmy751/%ED%99%95%EC%9E%A5%EA%B0%80%EB%8A%A5%ED%95%9C-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%84%A4%EA%B3%84-a91326f09481)

프로젝트의 컴포넌트를 구성하는데 있어 확장성과 유연성을 고려하여 구성하고자 했습니다.

먼저 공통 컴포넌트는 모노레포 환경을 바탕으로 @repo/ui라는 패키지로 구성하여 확장이 가능하도록 컴포넌트를 설계했고, 스토리북을 통해 컴포넌트 단위로 UI를 관리하고 또한 컴포넌트의 특정 상태나 예시를 스토리북으로 작성하여 검증하고 공유할 수 있도록 했습니다.

공통 컴포넌트의 경우 유연하게 변경될 수 있도록 합성형 패턴을 활용했습니다. (ChatArticle.tsx, Dialog.tsx 컴포넌트 참조)
