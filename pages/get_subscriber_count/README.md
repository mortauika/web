# YouTube登録者数ネイティブホスト送信Chrome拡張機能

この Chrome拡張機能 は、YouTube Studioの特定のページにアクセスした際に、チャンネルの登録者数を自動的に取得し、ネイティブアプリケーションにリアルタイムで送信する拡張機能です。
この拡張機能は、ブラウザのコンテンツ監視機能とネイティブホスト通信機能を組み合わせることで、登録者数の変動を即座に検知し、PC内の外部アプリケーションで利用できるように設計されています。

---

## 説明

### できること

* YouTube Studioの特定の **アナリティクス（analytics）ページ** にアクセスした際に、拡張機能のアイコンが表示されます。
* 拡張機能のポップアップから接続をONにすることで、登録者数の更新を検知し、その数値をネイティブアプリケーションに送信します。
* 送信されたデータは、ネイティブアプリケーションを介して他のサービスやアプリケーションで利用できます。

### 必要な環境

本拡張機能を利用するには、以下の環境が必要です。

* **OS**: Windows10, Windows11
* **ブラウザ**: Google Chrome
* **ネイティブアプリケーション**: 拡張機能と連携するためのネイティブホストが必要です。

これらの拡張機能ファイルを実際に使用するための手順と、関連する注意点を説明します。

これらの拡張機能ファイルを実際に使用するための手順と、関連する注意点を説明します。

### 本拡張機能に関する注意点

```
Youtubeは、 コンテンツの複製・利用 を禁止しています。
本拡張機能の利用がこの "複製" に該当する可能性があるため注意が必要です。
```

* **DOM構造の変更** : ウェブサイトの **HTML（DOM）構造は頻繁に変更される** 可能性があります。YouTube StudioのUIが更新されると、この拡張機能が想定している要素のIDやクラス名が変わり、正常に動作しなくなることがあります。その場合は、 `content.js` のコードを更新する必要があります。

### ネイティブアプリケーションについて

この拡張機能は単体では動作しません。別途、ネイティブホストとして動作するアプリケーションが必要です。

ネイティブアプリケーションは、以下のGitHubリポジトリのURLから、 `subscriber-count-server.zip` ＞ `View raw` の順にクリックしてダウンロードしてください。

https://github.com/mortauika/web/tree/main/pages/subscriber_count_server

ダウンロードしたzipファイルには、ネイティブアプリケーションの **README.html** が含まれています。環境設定の詳細や手順については、このREADMEファイルを参照してください。また、ネイティブアプリケーションが起動すると、 **クライアントアプリのindex.html** を介して登録者数を確認できます。

### 拡張機能の準備

1. `get_subscriber_count` という名前のフォルダを作成します。
2. フォルダ内に、`manifest.json`、`popup.html`、`popup.js`、`content.js`、`background.js` のファイルを作成します。
  * 各ファイルは UTF-8 エンコードで保存してください。
  * このページの下部に、本拡張機能の各ファイルのソースコードを掲載しています。

### 拡張機能のインストール

1.  Google Chromeを開き、アドレスバーに `chrome://extensions` と入力して拡張機能ページにアクセスします。
2.  ページの右上にある「**デベロッパー モード**」のトグルをONにします。
3.  左上に表示される「**パッケージ化されていない拡張機能を読み込む**」ボタンをクリックします。
4.  先ほど作成した `get_subscriber_count` フォルダを選択します。

これで、拡張機能がChromeにインストールされ、ツールバーにアイコンが表示されます。

### YouTube Studioでの操作

1.  ChromeでGoogle検索を開き、「**YouTube Studioで登録者数を確認する**」と検索します。
2.  検索結果から、自身のチャンネルの登録者数が表示されるアナリティクス（analytics）ページに移動します。拡張機能の`manifest.json`に記載されている特定のURL（例：`https://studio.youtube.com/channel/*/analytics/tab-overview/*`）にアクセスする必要があります。
3.  対象のページにアクセスすると、拡張機能のアイコンが有効になります。アイコンをクリックしてポップアップを開き、トグルスイッチをONにすることで、登録者数の監視とネイティブホストへの送信が開始されます。

---

## 拡張機能ソースコード

### 📁 Get Subscriber Count - 拡張機能ファイル

#### 📜 `manifest.json`

このファイルは、拡張機能の基本情報と権限を定義しています。

```json
{
  "manifest_version": 3,
  "name": "Get Subscriber Count",
  "version": "1.0",
  "description": "Sends the number of subscribers to a YouTube channel.",
  "permissions": [
    "tabs",
    "nativeMessaging",
    "storage"
  ],
  "host_permissions": [
    "https://www.youtube.com/*",
    "https://studio.youtube.com/*"
  ],
  "background": {
    "service_worker": "background.js"
  },
  "action": {
    "default_popup": "popup.html"
  },
  "content_scripts": [
    {
      "matches": [
        "https://studio.youtube.com/channel/*/analytics/tab-overview/period-default/explore?entity_type=CHANNEL&entity_id=*&time_period=4_weeks&explore_type=SUBSCRIBERS"
      ],
      "js": [
        "content.js"
      ]
    }
  ]
}
```

-----

#### 📜 `popup.html`

拡張機能ツールバーのアイコンをクリックした際に表示されるポップアップのファイルです。

```html
<!DOCTYPE html>
<html lang="ja">

<head>
  <meta charset="UTF-8">
  <title>Native Host Controller</title>
  <style>
    body {
      width: 250px;
      height: 100px;
      justify-content: center;
      align-items: center;
      font-family: sans-serif;
      font-size: 17px;
    }

    * {
      font-size: 17px;
    }

    .toggle-label {
      display: flex;
      align-items: center;
    }

    .toggle-button {
      display: flex;
      align-items: center;
      position: relative;
      width: 25px;
      height: 10px;
      margin: 3px 15px 0 5px;
      border-radius: 20px;
      background-color: rgb(128, 128, 128);
      cursor: pointer;
    }

    .toggle-button:has(:checked) {
      background-color: rgb(75, 143, 216);
    }

    .toggle-button::after {
      position: absolute;
      left: -5px;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      box-shadow: 0 0 5px rgb(0 0 0 / 20%);
      background: rgb(192, 192, 192);
      content: '';
    }

    .toggle-button:has(:checked)::after {
      left: 10px;
    }

    .toggle-button input {
      display: none;
    }

    .toggle-label:has(#toggleButton:disabled) {
      color: gray;
      background-color: silver;
    }
  </style>
</head>

<body>
  <h1>YouTube登録者数をネイティブホストへ送信する</h1>
  <main>
    <label class="toggle-label">
      <div class="toggle-button">
        <input type="checkbox" id="toggleButton">
      </div>
      <div id="statusText">接続処理は停止中</div>
    </label>
  </main>
  <script src="popup.js"></script>
</body>

</html>
```

-----

#### 📜 `popup.js`

popup.htmlのUIを制御するスクリプトです。

```javascript
/**
 * @file popup.js
 * @brief ポップアップUIのロジック
 * @description 拡張機能のトグルボタンの状態を管理し、関連するメッセージをバックグラウンドスクリプトやコンテンツスクリプトに送信します。
 */

document.addEventListener('DOMContentLoaded', () => {
  /** トグルボタン要素 */
  const toggleButtonElement = document.getElementById('toggleButton');

  // 現在のタブで機能が有効かどうかを確認し、トグルボタンの有効/無効を設定
  chrome.runtime.sendMessage({ action: 'isFeatureEnabledForTab' }, (response) => {
    if (response && typeof response.enabled === 'boolean') {
      toggleButtonElement.disabled = !response.enabled;
    }
  });

  // 保存されたトグルの状態を読み込み、UIに反映
  chrome.storage.local.get(['isToggledOn'], (result) => {
    const isToggledOn = result.isToggledOn ?? false;
    toggleButtonElement.checked = isToggledOn;
    updateStatusText(isToggledOn);
  });

  // トグルボタンの状態が変更されたときのイベントリスナーを設定
  toggleButtonElement.addEventListener('change', () => {
    const isToggledOn = toggleButtonElement.checked;

    // 新しい状態を保存
    chrome.storage.local.set({ isToggledOn: isToggledOn });

    // ステータステキストを更新
    updateStatusText(isToggledOn);

    // アクティブなタブにメッセージを送信
    chrome.tabs.query({ active: true, currentWindow: true }, (tabs) => {
      if (tabs[0]) {
        chrome.tabs.sendMessage(tabs[0].id, {
          action: 'toggleConnection',
          state: isToggledOn ? 'ON' : 'OFF'
        });
      }
    });
  });

  /**
   * ステータス表示テキストを更新する関数
   * @param {boolean} isToggledOn - トグルがONかどうか
   */
  function updateStatusText(isToggledOn) {
    statusText.textContent = isToggledOn ? '接続処理は有効' : '接続処理は停止中';
  }
});
```

-----

#### 📜 `content.js`

この拡張機能の中核をなすスクリプトで、YouTube Studioのページ上で直接動作します。

```javascript
/**
 * @file content.js
 * @brief 登録者数取得Chrome拡張機能のメインコンテンツスクリプト
 * @description YouTubeなどのウェブページから登録者数を取得し、ネイティブホストを介して外部アプリケーションに送信します。
 */

/**
 * アプリケーションの動作に関する定数。
 * @type {Config}
 */
const Config = {
  SUBSCRIBER_COUNT_ELEMENT_ID: 'counter',
  MAX_RECONNECT_ATTEMPTS: 5,
  BASE_RECONNECT_DELAY: 1000,
  ELEMENT_CHECK_INTERVAL: 100,
  ELEMENT_CHECK_TIMEOUT: 10000,
  INITIAL_SEND_DELAY: 3000,
};

/**
 * アプリケーションの状態を管理するグローバルオブジェクト。
 * @type {AppState}
 */
const State = {
  subscriberCountObserver: null,
  targetElement: null,
  previousSubscriberCount: -1,
  reconnectAttempts: 0,
  connectionTimeoutId: null,
  currentSessionId: 0,
  isConnectionDesired: false,
  isConnectedToNative: false,
};

/**
 * @typedef {object} Config
 * @property {string} SUBSCRIBER_COUNT_ELEMENT_ID 登録者数のカウンター要素のID
 * @property {Number} MAX_RECONNECT_ATTEMPTS      再接続の試行回数の上限
 * @property {Number} BASE_RECONNECT_DELAY        再接続時のベースとなる遅延時間（ミリ秒）
 * @property {Number} ELEMENT_CHECK_INTERVAL      対象要素の探索間隔（ミリ秒）
 * @property {Number} ELEMENT_CHECK_TIMEOUT       対象要素の探索タイムアウト時間（ミリ秒）
 * @property {Number} INITIAL_SEND_DELAY          最初の送信までの遅延時間（ミリ秒）
 */

/**
 * @typedef {object} AppState
 * @property {MutationObserver | null} subscriberCountObserver 登録者数の変更を監視するMutationObserverのインスタンス。
 * @property {HTMLElement | null} targetElement 登録者数のカウンター要素。
 * @property {Number} previousSubscriberCount 前回送信した登録者数。
 * @property {Number} reconnectAttempts 再接続の試行回数。
 * @property {Number | null} connectionTimeoutId 接続試行中のタイマーID。
 * @property {Number} currentSessionId 単調増加するセッション識別子。
 * @property {boolean} isConnectionDesired ユーザーが接続を望んでいるか（トグルがONか）。
 * @property {boolean} isConnectedToNative 実際にネイティブホストに接続済みか。
 */

// ページの初期読み込み時、および動的なコンテンツ生成後に実行
window.addEventListener('load', () => {
  // 登録者数の要素を取得できるまで指定時間ごとに再取得する
  const checkElementInterval = setInterval(() => {
    const element = document.getElementById(Config.SUBSCRIBER_COUNT_ELEMENT_ID);
    if (element) {
      clearInterval(checkElementInterval);
      State.targetElement = element;

      // ページ読み込み時のトグルの状態を確認し、ONであれば接続と監視を開始
      chrome.storage.local.get(['isToggledOn'], (result) => {
        if (result.isToggledOn) {
          controlProcess('connect');
        }
      });
    }
  }, Config.ELEMENT_CHECK_INTERVAL);

  // 10秒待機しても要素が見つからなければタイムアウトとする。
  setTimeout(() => {
    if (!State.targetElement) {
      clearInterval(checkElementInterval);
      console.log('タイムアウト: 登録者数の要素が見つかりませんでした。');
    }
  }, Config.ELEMENT_CHECK_TIMEOUT);
});

// popup.jsからのメッセージを処理するリスナー
chrome.runtime.onMessage.addListener((request) => {
  if (request.action === 'toggleConnection') {
    if (request.state === 'ON') {
      controlProcess('connect');
    } else {
      controlProcess('disconnect');
    }
  }
});

/**
 * プロセスの開始または停止を制御します。
 * @param {string} action - 'connect' または 'disconnect'。
 * @returns {Promise<void>}
 */
const controlProcess = async (action) => {
  if (action === 'disconnect') {
    // ユーザーが意図的に切断を要求した
    State.isConnectionDesired = false;
    // 既存の接続試行やタイマーを無効化する
    State.currentSessionId++;
    await disconnectFromNativeHost(State.currentSessionId);
  } else if (action === 'connect') {
    State.isConnectionDesired = true;
    // 既に接続済みであれば何もしない
    if (State.isConnectedToNative) {
      console.log('既に接続されているため connect はスキップされます。');
      return;
    }

    // 新しいセッションで接続を試みる
    State.currentSessionId++;
    State.reconnectAttempts = 0;
    await connectToNativeHost(State.currentSessionId);
  } else {
    // フェールセーフ
    console.error(`間違った引数が渡されました。(args:${action})`);
  }
};

/**
 * 再接続を試みます。
 * @param {string} reason - 再接続の理由。
 * @returns {Promise<void>}
 */
const reconnect = async (reason) => {
  if (!State.isConnectionDesired) {
    console.log(`再接続をスキップ (理由: ユーザーが接続を望んでいない)`);
    return;
  }
  if (State.reconnectAttempts >= Config.MAX_RECONNECT_ATTEMPTS) {
    console.error(`再接続試行の上限に達しました。(理由: ${reason})`);
    return;
  }
  State.reconnectAttempts++;
  // 再接続時に前回の送信登録者数をリセットし、再送信を強制する
  State.previousSubscriberCount = -1;
  const delay = Config.BASE_RECONNECT_DELAY * Math.pow(2, State.reconnectAttempts - 1);
  console.log(`再接続を試みます... (${State.reconnectAttempts}回目, 次は${delay / 1000}秒後)`);

  setTimeout(() => {
    if (!State.isConnectionDesired) {
      console.log('再接続キャンセル (理由: ユーザーがOFFにしました)');
      return;
    }
    State.currentSessionId++;
    const mySession = State.currentSessionId;
    connectToNativeHost(mySession).catch(err => console.error('再接続失敗:', err));
  }, delay);
};

/**
 * ネイティブホストへの接続を開始します。
 * @param {number} mySession - 開始時のセッションID。
 * @returns {Promise<string>} 接続ステータス。
 */
const connectToNativeHost = (mySession) => {
  return new Promise((resolve) => {
    // 既に他セッションで無効化されているなら終了
    if (State.currentSessionId !== mySession || !State.isConnectionDesired) {
      console.warn('connectToNativeHost: セッションが無効化されたため中止');
      return resolve('Cancelled');
    }

    const payload = { action: 'connect', sessionId: mySession };
    chrome.runtime.sendMessage(payload, (response) => {
      if (chrome.runtime.lastError) {
        console.error('connect runtime error:', chrome.runtime.lastError.message);
        State.isConnectedToNative = false;
        reconnect('runtime error');
        return resolve('Failed');
      }

      if (!response) {
        console.error('connect: 無応答');
        State.isConnectedToNative = false;
        reconnect('no response');
        return resolve('Failed');
      }

      // 遅延応答を破棄
      if (State.currentSessionId !== mySession) {
        console.warn('connect: 受信した応答は古いセッションのものなので破棄します。');
        return resolve('Stale');
      }

      if (response.status === 'Native host connected') {
        // 接続成功
        State.isConnectedToNative = true;
        State.reconnectAttempts = 0;
        console.log('ネイティブホストへの接続が確立しました。');
        setupObserver(mySession);
        return resolve('Connected');
      } else {
        console.error('connect failed:', response.error || response.status);
        State.isConnectedToNative = false;
        reconnect('connection failed');
        return resolve('Failed');
      }
    });
  });
};

/**
 * ネイティブホストとの接続を切断します。
 * @param {number} mySession - 切断時のセッションID。
 * @returns {Promise<string>} 切断ステータス。
 */
const disconnectFromNativeHost = (mySession) => {
  return new Promise((resolve) => {
    // 接続中のタイマーを無効にする
    if (State.connectionTimeoutId) {
      clearTimeout(State.connectionTimeoutId);
      State.connectionTimeoutId = null;
    }
    // 送信した登録者数をリセット
    State.previousSubscriberCount = -1;
    State.isConnectedToNative = false;

    const payload = { action: 'disconnect', sessionId: mySession };
    chrome.runtime.sendMessage(payload, (response) => {
      if (response && response.status === 'Native host disconnected') {
        console.log('Native host disconnected. ネイティブホストとの接続を切断しました。');
      } else {
        console.warn('disconnect failed?:', response || '無応答');
      }

      if (State.subscriberCountObserver) {
        try {
          State.subscriberCountObserver.disconnect();
        } catch (e) {
          console.warn('MutationObserverの切断中にエラーが発生しました:', e);
        }
        State.subscriberCountObserver = null;
      }
      console.log('監視を停止しました。');
      return resolve('Disconnected');
    });
  });
};

/**
 * 登録者数の変更をバックグラウンドプロセスに送信します。
 * @returns {Promise<string>} Promiseされた状態ログメッセージ。
 */
const sendSubscriberCount = () => {
  return new Promise((resolve, reject) => {
    if (!State.targetElement) {
      return reject('error: targetElementが見つかりません');
    }
    if (!State.isConnectedToNative) {
      return reject('error: ネイティブホストに接続されていません');
    }

    // 要素から数字のみを抽出する
    const rawCount = State.targetElement.textContent || '';
    const subscriberCount = rawCount.replace(/\D/g, '');

    // 登録者数に変更がない場合は送信しない
    if (State.previousSubscriberCount === subscriberCount) {
      const msg = 'Unchanged, not sent.';
      console.log(msg);
      return resolve(msg);
    }

    State.previousSubscriberCount = subscriberCount;

    // 送信時に現在のセッションIDを付与
    const payload = {
      action: 'sendSubscriberCount',
      count: subscriberCount,
      sessionId: State.currentSessionId
    };

    chrome.runtime.sendMessage(payload, (response) => {
      if (chrome.runtime.lastError) {
        console.error('Chrome runtime error:', chrome.runtime.lastError.message);
        State.isConnectedToNative = false;
        reconnect('runtime error');
        return reject(chrome.runtime.lastError.message);
      }

      if (!response) {
        const errorMsg = 'error: no response';
        console.warn(errorMsg);
        State.isConnectedToNative = false;
        reconnect('no response');
        return reject(errorMsg);
      }

      if (response.status === 'Stale session') {
        const errorMsg = 'error: Stale session';
        console.warn(errorMsg);
        State.isConnectedToNative = false;
        reconnect('stale session');
        return reject(errorMsg);
      }

      if (response.status === 'Sent to native host') {
        const successMsg = `Send Subscriber Count: ${subscriberCount}`;
        console.log(successMsg);
        return resolve(successMsg);
      } else {
        const errorMsg = `error: ${response.error || 'Unknown Error'}`;
        console.warn(errorMsg);
        if (response.error === 'Not connected to native host') {
          State.isConnectedToNative = false;
          reconnect('not connected');
        }
        return reject(errorMsg);
      }
    });
  });
};

/**
 * 登録者数の変更を監視するためのMutationObserverを設定します。
 * @param {number} mySession - 開始時のセッションID。
 */
const setupObserver = (mySession) => {
  if (State.currentSessionId !== mySession) {
    console.warn('setupObserver: セッションが無効化されました。中止します。');
    return;
  }

  if (!State.targetElement) {
    console.error('対象要素が見つかりません。');
    reconnect('target element not found');
    return;
  }

  // 既にオブザーバーが存在する場合は切断
  if (State.subscriberCountObserver) {
    try {
      State.subscriberCountObserver.disconnect();
    } catch (e) {
      console.warn('既存のMutationObserverの切断中にエラーが発生しました:', e);
    }
    State.subscriberCountObserver = null;
  }

  // 新しいMutationObserverのインスタンスを生成
  State.subscriberCountObserver = new MutationObserver(() => {
    // 変更通知が来たら送信を試みる
    sendSubscriberCount().catch(err => {
      // sendSubscriberCount内で再接続を試行している可能性があるため、ここではログに留める
      console.warn('MutationObserver -> sendSubscriberCount error:', err);
    });
  });

  // 接続中のタイマーを無効にする
  if (State.connectionTimeoutId) {
    clearTimeout(State.connectionTimeoutId);
    State.connectionTimeoutId = null;
  }

  // 一定時間待ってから最初の送信を行い、成功したらオブザーバーを有効化する
  State.connectionTimeoutId = setTimeout(async () => {
    State.connectionTimeoutId = null;

    if (State.currentSessionId !== mySession || !State.isConnectionDesired || !State.isConnectedToNative) {
      console.warn('setupObserver timeout: 接続状態またはセッションが無効化されました。');
      return;
    }

    try {
      const result = await sendSubscriberCount();
      if (typeof result === 'string' && result.startsWith('Send Subscriber Count')) {
        try {
          // オブザーバーを有効化
          State.subscriberCountObserver.observe(State.targetElement, {
            characterData: true,
            subtree: true,
            childList: true,
          });
          console.log('登録者数の監視を開始しました。');
        } catch (e) {
          console.error('MutationObserver.observe エラー:', e);
        }
      } else {
        console.warn('初回送信に失敗:', result);
        reconnect('initial send failed');
      }
    } catch (err) {
      console.error('初回送信中にエラー発生:', err);
      reconnect('initial send error');
    }
  }, Config.INITIAL_SEND_DELAY);
};
```

-----

#### 📜 `background.js`

拡張機能のバックグラウンドで動作し、ネイティブホストとの通信を一手に引き受けるファイルです。

```javascript
/**
 * @file background.js
 * @brief 登録者数取得Chrome拡張機能のバックグラウンドスクリプト
 * Chrome拡張機能とネイティブアプリケーション（Native Host）間の通信を管理する。
 */

/**
 * @brief 対象URLパターン
 */
const matchesURLPattern = [
  "https://studio.youtube.com/channel/*/analytics/tab-overview/period-default/explore?entity_type=CHANNEL&entity_id=*&time_period=4_weeks&explore_type=SUBSCRIBERS"
];

/** 現在アクティブなセッションID（content 側が付与） */
let currentSessionId = null;
/** ネイティブポート */
let port = null;
/** 再接続試行用カウンタ */
let reconnectAttempts = 0;
const maxReconnectAttempts = 5;
/** 初期ハンドシェイク待ち時間(ms) — 必要に応じ調整（5秒） */
const HANDSHAKE_TIMEOUT = 5000;

/**
 * ネイティブホストと接続を確立し port を返す
 * @brief 
 * * 新しいセッションで呼ばれた場合は既存ポートを切断して再接続する
 * * Promise は接続確立（ポート生成後）を示し、ハンドシェイクACKが来れば確実に接続済みにする
 * @returns {Promise<chrome.runtime.Port>} 接続が成功したPortを返すPromise
 */
function connectToNativeHostForSession(sessionId) {
  return new Promise((resolve, reject) => {
    // 既に別セッションでポートが存在するなら切断して新規に作る
    if (port && currentSessionId !== sessionId) {
      try {
        port.disconnect();
      } catch (e) { /* ignore */ }
      port = null;
    }

    // 既にこのセッションのポートがある場合は即時解決
    if (port && currentSessionId === sessionId) {
      return resolve(port);
    }

    if (reconnectAttempts >= maxReconnectAttempts) {
      return reject(new Error('Max reconnect attempts reached.'));
    }

    try {
      // ポート生成
      port = chrome.runtime.connectNative('com.example.websocket_server');
      currentSessionId = sessionId;
      reconnectAttempts = 0;

      let handshakeTimer = null;
      let handshakeResolved = false;

      // onMessage を監視してハンドシェイクACKを待つ
      const onFirstMessage = (msg) => {
        // native から { type: 'initAck', sessionId: <n> } のような応答が来ればベター
        if (msg && msg.type === 'initAck' && msg.sessionId === sessionId) {
          handshakeResolved = true;
          if (handshakeTimer) clearTimeout(handshakeTimer);
          port.onMessage.removeListener(onFirstMessage);
          resolve(port);
        }
      };

      port.onMessage.addListener(onFirstMessage);

      port.onDisconnect.addListener(() => {
        console.error('ネイティブホストのポートが切断されました:', chrome.runtime.lastError?.message || 'unknown');
        port = null;
        currentSessionId = null;
        reconnectAttempts++;
        // 再試行 (遅延)
        setTimeout(() => {
          // 再接続は content 側の希望に依存するため、background 単独で無限再接続はしない。
          // 必要なら content が connect を再要求する設計にすること。
          console.log('background: ポート切断検出 — 再接続は content 側の要求を待ちます。');
        }, 20000);
      });

      // ハンドシェイク待ちタイムアウト — タイムアウト後は「接続済み」とみなして解決
      handshakeTimer = setTimeout(() => {
        if (!handshakeResolved) {
          handshakeResolved = true;
          try { port.onMessage.removeListener(onFirstMessage); } catch (e) {/*ignore*/ }
          console.warn('handshake timeout: ACK が来ませんでしたが、ポートを接続済みとして扱います。');
          resolve(port);
        }
      }, HANDSHAKE_TIMEOUT);

      // すぐにテストメッセージ送信（エラーならcatch）
      try {
        port.postMessage({ type: 'init', sessionId });
      } catch (err) {
        console.error('port.postMessage error during init:', err?.message || err);
      }
    } catch (err) {
      console.error('connectToNativeHostForSession failed:', err?.message || err);
      port = null;
      currentSessionId = null;
      reconnectAttempts++;
      reject(err);
    }
  });
}

// メッセージハンドラ
chrome.runtime.onMessage.addListener((request, sender, sendResponse) => {
  (async () => {
    try {
      // 必ず sessionId の有無を検査する（connect を除く）
      const reqSession = request.sessionId;

      if (request.action === 'connect') {
        // connect 要求には sessionId が必要
        if (typeof reqSession === 'undefined' || reqSession === null) {
          sendResponse({ status: 'Error', error: 'sessionId required' });
          return;
        }
        try {
          await connectToNativeHostForSession(reqSession);
          // currentSessionId を明示的にセット（connectToNativeHostForSession 内でもセット済み）
          currentSessionId = reqSession;
          sendResponse({ status: 'Native host connected' });
        } catch (err) {
          sendResponse({ status: 'Error', error: err.message });
        }
        return;
      }

      if (request.action === 'disconnect') {
        // disconnect はセッションチェックなしで受け付ける（常に切断）
        if (port) {
          try {
            port.disconnect();
          } catch (e) { /* ignore */ }
          port = null;
          currentSessionId = null;
        }
        sendResponse({ status: 'Native host disconnected' });
        return;
      }

      if (request.action === 'sendSubscriberCount') {
        // 送信時は sessionId 必須。古いセッションからの送信は拒否する
        if (typeof reqSession === 'undefined' || reqSession === null) {
          sendResponse({ status: 'Error', error: 'sessionId required' });
          return;
        }
        if (currentSessionId !== reqSession) {
          // 古いセッションからの送信 -> 拒否
          sendResponse({ status: 'Stale session', error: 'Stale session' });
          return;
        }

        if (!port) {
          sendResponse({ status: 'Error', error: 'Not connected to native host' });
          return;
        }

        try {
          // port.postMessage を安全に行う
          port.postMessage({ subscriberCount: request.count, sessionId: reqSession });
          sendResponse({ status: 'Sent to native host' });
        } catch (err) {
          console.error('postMessage failed:', err?.message || err);
          // port に問題があると判断してクリーンアップ
          try { port.disconnect(); } catch (e) { }
          port = null;
          currentSessionId = null;
          sendResponse({ status: 'Error', error: err?.message || 'postMessage failed' });
        }
        return;
      }

      // popup からの問い合わせ
      if (request.action === 'isFeatureEnabledForTab') {
        chrome.tabs.query({ active: true, currentWindow: true }, (tabs) => {
          const enabled = tabs[0] && isUrlMatchPatterns(tabs[0].url, matchesURLPattern);
          sendResponse({ enabled });
        });
        // 非同期応答
        return true;
      }

      // 未知アクション
      sendResponse({ status: 'Error', error: 'Unknown action' });
    } catch (topErr) {
      console.error('background onMessage top-level error:', topErr);
      sendResponse({ status: 'Error', error: topErr?.message || String(topErr) });
    }
  })();

  // 非同期レスポンスを行うため true を返す
  return true;
});

/**
 * アクティブタブのURLに基づき、拡張機能アイコンの表示/非表示を切り替える
 * @param {number} tabId - タブID
 * @param {string} url - タブのURL
 */
const updateActionState = (tabId, url) => {
  if (isUrlMatchPatterns(url, matchesURLPattern)) {
    // 関連URLであればアイコンを表示
    chrome.action.show(tabId);
  } else {
    // それ以外であればアイコンを非表示
    // 権限外のページでエラーが出るため握りつぶし
    try { chrome.action.hide(tabId); } catch (e) { }
  }
};

/**
 * ワイルドカード（*）付きURLパターンにマッチするか判定
 * @param {string} url - 判定対象のURL
 * @param {string[]} patterns - パターン配列（*を含む）
 * @returns {boolean}
 */
function isUrlMatchPatterns(url, patterns) {
  return patterns.some(pattern => {
    // パターン内の * を正規表現の .+ に変換
    const regexStr = '^' + pattern.replaceAll(/[\.\+\?\^\$\{\}\(\)\|\[\]\\\/]/g, '\\$&').replaceAll('*', '[^\=/:\?& ]*') + '$';
    const regex = new RegExp(regexStr);
    return regex.test(url);
  });
}

// タブが更新された際にアイコンの状態を切り替え
chrome.tabs.onUpdated.addListener((tabId, changeInfo, tab) => {
  // `changeInfo.status`が'complete'のときに実行
  if (changeInfo.status === 'complete' && tab.url) {
    updateActionState(tabId, tab.url);
  }
});

// タブがアクティブになった際にアイコンの状態を切り替え
chrome.tabs.onActivated.addListener(activeInfo => {
  chrome.tabs.get(activeInfo.tabId, (tab) => {
    if (tab.url) {
      updateActionState(tab.id, tab.url);
    }
  });
});
```