# React Navigation の使い方

## インストール

    $ yarn add react-navigation

## TabNavigator

画面上下に表示されるタブを使って  画面遷移を  行うことができる。  
`TabNavigator(RouteConfigs, TabNavigatorConfig)` を  利用して実装できる。

RouteConfigs

---

`TabNavigator`の第１引数には、タブ選択で表示される画面の設定を JOSN 形式で指定する。  
 キー名には画面を識別する  任意の文字を設定し、値には画面に対するオブジェクトを設定する。  
 オブジェクトには、`screen`キーの値に画面のコンポーネント、`navigationOptions`キーの値はタブの詳細設定を指定する。
`navigationOptions`の主な設定は以下の通り。

| key           | value                                                                                              |
| ------------- | -------------------------------------------------------------------------------------------------- |
| tabBarLabel   | アイコン  下部に表示されるタブの  名称。                                                           |
| tabBarIcon    | アイコンを表示するコンポーネント、または`{ focused, tintColor }`を引数にコンポーネントを返す関数。 |
| tabBarVisible | `false`にするとアイコンが非表示になる。デフォルトは`true`。                                        |
| tabBarOnPress |  タブが押された時のコールバック。                                                                  |

TabNavigatorConfig

---

`TabNavigator`の第２引数には、タブ画面の設定を JSON 形式で指定する。主な設定は以下の通り。

| key              | value                                                             |
| ---------------- | ----------------------------------------------------------------- |
| initailRoute     | 初期表示にする画面の`screen`キーを設定する。                      |
| headMode         | `none`を指定すると標準で表示されるヘッダーを非表示できる。        |
| tabBarPosition   | `top`でタブを  画面上部に、`bottom`でタブを画面下部に表示できる。 |
| swipeEnabled     | `true`にすると  スワイプで画面  遷移ができるようになる。          |
| animationEnabled | `true`にすると画面遷移がアニメーションになる。                    |

### 例

```
// @flow

import React, { ReactElement } from 'react';
import { TabNavigator } from 'react-navigation';
import MaterialCommunityIcons from 'react-native-vector-icons/MaterialCommunityIcons';
import TodoMain from '../screens/TodoMain';
import TodoList from '../screens/TodoList';

const renderTabBarIcon = (Icon: ReactElement, color: string, name: string, size: number) => (
  <Icon color={color} name={name} size={size} />
);

const routeConfig = {
  TodoListTab: {
    screen: TodoList,
    navigationOptions: {
      tabBarLabel: 'List',
      tabBarIcon: ({ tintColor }) =>
        renderTabBarIcon(MaterialCommunityIcons, tintColor, 'format-list-numbers', 24),
    },
  },
  TodoMainTab: {
    screen: TodoMain,
    navigationOptions: {
      tabBarLabel: 'Home',
      tabBarIcon: ({ tintColor }) =>
        renderTabBarIcon(MaterialCommunityIcons, tintColor, 'plus-outline', 24),
    },
  },
};

const tabNavigatorConfig = {
  headerMode: 'none',
  tabBarPosition: 'bottom',
  initialRouteName: 'TodoListTab',
};

const TodoTabNavigator = TabNavigator(routeConfig, tabNavigatorConfig);

export default TodoTabNavigator;
```
