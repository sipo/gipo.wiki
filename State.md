Stateパターンは頻出するため、Gipoでも利用できるよう用意されています。

# StateSwitcherとState

![](https://www.lucidchart.com/publicSegments/view/03846db4-32d1-44b5-8016-23392ee50384/image.png)

切り替えるstateを保持するクラスはStateSwitcherと呼びます。切り替わるクラスはStateです。

それぞれ、Gearの他に各機能を担当する、StateSwitcherGearとStateGearを保持します。

GearHolderと同じく、定義はインターフェースですが、最小の実装が用意されており、これを継承することですぐに使用することができます。

- [StateSwitcherGearHolderImpl.hx](https://github.com/sipo/gipo/blob/develop/gipo/src/jp/sipo/gipo/core/state/StateSwitcherGearHolderImpl.hx)
- [StateGearHolderImpl.hx](https://github.com/sipo/gipo/blob/develop/gipo/src/jp/sipo/gipo/core/state/StateGearHolderImpl.hx)

# 使用例

- [PilotView.hx](https://github.com/sipo/gipo/blob/develop/template/src/jp/sipo/gipo_framework_example/pilotView/PilotView.hx)
- [Logic.hx](https://github.com/sipo/gipo/blob/develop/template/src/jp/sipo/gipo_framework_example/context/Logic.hx)