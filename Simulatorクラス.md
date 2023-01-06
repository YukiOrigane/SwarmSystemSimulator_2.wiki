# Simulator
シミュレータでよく使う機能をまとめたクラス
#### プロパティ
- [struct param](#prop_param) : パラメータの入る構造体
#### コンストラクタ
- [obj = Simulator()](#constructor_simulator)
#### メソッド
- [obj = setDefaultParameters(obj)](#method_set_default_parameters) : パラメータとその初期値を定義
- [obj = setParam(obj, field, value)](#method_set_param) : パラメターを変更
- [obj = setMultiParam(obj, list)](#method_set_multi_param) : 複数のパラメータを一括で変更
## プロパティ
### <a name="prop_param">param</a>
```MATLAB
obj.param = struct;
```
パラメータを入れる構造体．setDefaultParameters関数内でパラメータの中身を定義して使う．<br/>
構造体なので，中身は数値，行列，文字列など変数であれば何でもよい．中身の定義は[setDefaultParameters関数](#method_setDefaultParameters)を書き換えて行う．
***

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
- コンストラクタ内で[setDefaultParameters関数](#method_set_default_parameters)を呼んでいる．そのため，[setDefaultParameters関数](#method_set_default_parameters)内で定義されているパラメータはSimulatorクラスを実体化した段階で利用できるようになる．
***

## メソッド
### <a name="method_set_default_parameters">setDefaultParameters</a>
```MATLAB
function obj = setDefaultParameters(obj)
```
パラメータとその初期値を定義
#### 返り値
| 名称 | 型 | 説明 |
| -------- | -------- | ----- |
| obj | Simulatorオブジェクト | |
#### 引数
| 名称 | 型 | 説明 |
| -------- | -------- | ----- |
| obj | Simulatorオブジェクト | 呼び出す際は空でよい |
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
***
### <a name="method_set_param">setParam</a>
```MATLAB
function obj = setParam(obj, field, value)
```
1つのパラメターを変更する
#### 返り値
| 名称 | 型 | 説明 |
| -------- | -------- | ----- |
| obj | Simulatorオブジェクト | |
#### 引数
| 名称 | 型 | 説明 |
| -------- | -------- | ----- |
| obj | Simulatorオブジェクト | 呼び出す際は空でよい |
| field | string | パラメータの名前 |
| value | | fieldで選択したパラメータに入れる値 |
#### 使い方
```MATLAB
simulator = Simulator();
simulator = simulator.setParam("dt",0.01);   % 刻み時間の指定
```
#### メモ
- fieldで指定するパラメータは，[setDefaultParameters関数](#method_set_default_parameters)内で定義しているものだけを変更できる．<br/>
上の例であれば，```obj.param.dt```が定義されている必要がある．<br/>
未定義のパラメータを指定した場合，コマンドウィンドウに警告文が出る．
***

### <a name="method_set_multi_param">setMultiParam</a>
```MATLAB
function obj = setParam(obj, field, value)
```