# Redux Persis の使い方

## インストール

    $ yarn add redux-persist

## 使い方

今回`Redux Persist`のバージョンは`v5`を利用することにする。  
まずは`store`の設定を行う。ファイルは`store.js`に切り分けている。

### store.js

    import { AsyncStorage } from 'react-native';
    import { createStore } from 'redux';
    import { persistStore, persistCombineReducers } from 'redux-persist';
    import reducers from '../reducers';

    const config = {
      key: 'learn_react_library',
      storage: AsyncStorage,
      blacklist: ['todoModal'],
      whitelist: ['todoForm', 'todoSettings'],
    };

    const combineReducers = persistCombineReducers(config, reducers);

    const configreStore = () => {
      const store = createStore(combineReducers);
      const persistor = persistStore(store);
      return { persistor, store };
    };

    export default configreStore;

#### config

`persistCombineReducers` を  利用して`Redux Persist`の設定を行う。通常通りの`Redux`の利用と同様に、その戻り値を`createStore`に渡し、さらに  作成した`store`を`persistStore`に渡せば永続化の用意は完了です。  
肝心なのは`persistCombineReducers` に渡す`config`です。`config`をカスタマイズして、永続化の設定を行います。公式の API ドキュメントは[こちら](https://github.com/rt2zz/redux-persist/blob/master/docs/api.md#user-content-type-persistconfig)。よく利用する項目について、以下に簡単に説明する。

| key       | value                                                                                             |
| --------- | ------------------------------------------------------------------------------------------------- |
| key       | 任意の文字列。データ保存用の識別キー。                                                            |
| storage   | データ保存先の種類。`React Native`なら`AsyncStorage`でよい。                                      |
| blacklist | データ保存の対象としない`Reducer`名の配列。                                                       |
| whitelist | データ保存の対象とする`Reducer`名の配列。指定しなければ`blacklist`を除く全`Reducer`が対象となる。 |

### App.js

`App.js`は`Redux`の利用通りで良い。

    // @flow

    import React from 'react';
    import { Provider } from 'react-redux';
    import configreStore from './src/store/configureStore';
    import TodoAppNavigator from './src/navigations/TodoAppNavigator';

    const App = () => {
      const { persistor, store } = configreStore();

      return (
        <Provider store={store}>
          <TodoAppNavigator />
        </Provider>
      );
    };

    export default App;
