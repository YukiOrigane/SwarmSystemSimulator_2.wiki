# Simulator
シミュレータでよく使う機能をまとめたクラス
#### プロパティ
- [struct param](#prop_param) : パラメータの入る構造体
#### コンストラクタ
- [obj = Simulator()](#constructor_simulator)
#### メソッド
- [obj = setDefaultParameters(obj)](#method_setDefaultParameters) : パラメータとその初期値を定義

## プロパティ
### <a name="prop_param">param</a>
```MATLAB
obj.param = struct;
```
パラメータを入れる構造体．setDefaultParameters関数内でパラメータの中身を定義して使う．<br/>
構造体なので，中身は数値，行列，文字列など変数であれば何でもよい．中身の定義は[setDefaultParameters関数](#method_setDefaultParameters)を書き換えて行う．

## コンストラクタ
### <a name="constructor_simulator">Simulator()</a>
```MATLAB
function Simulator()
```
#### 返り値
| 名称 | 型 | 説明 |
| -------- | -------- | ----- |
| obj | Simulatorオブジェクト | |
#### 使用例
```MATLAB
simulation = Simulator();
```
#### メモ
- param構造体を初期化する
- コンストラクタ内でsetFigureProperty関数がdefaultで呼ばれており．MATLABのFigure設定を初期化しているので注意．
- コンストラクタ内でsetDefaultParameters関数を呼んでいる．そのため，setDefaultParameters関数内で定義されているパラメータはSimulatorクラスを実体化した段階で利用できるようになる．

## メソッド
### <a name="method_setDefaultParameters">setDefaultParameters</a>
```MATLAB
function obj = setDefaultParameters(obj)
```
#### 返り値
| 名称 | 型 | 説明 |
| -------- | -------- | ----- |
| obj | Simulatorオブジェクト | |
#### 引数
| 名称 | 型 | 説明 |
| -------- | -------- | ----- |
| obj | Simulatorオブジェクト | |
#### メモ
- paramの中にパラメータを追加する．
- 継承したクラスで書き換えることを想定している．
- コンストラクタ内でsetDefaultParameters関数を呼んでいる．そのため，setDefaultParameters関数内で定義されているパラメータはSimulatorクラスを実体化した段階で利用できるようになる．
#### 書き方の例
```MATLAB
function obj = setDefaultParameters(obj)
    obj.param.dt = 0.01;  % 刻み時間
    obj.param.x_0 = [0; 0; 0; 1];  % 初期値
end
```