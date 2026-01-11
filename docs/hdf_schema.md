# HDFファイル構造仕様（LAMBDA-Melting）

## 概要
本ドキュメントは、リポジトリ内の実装（HDF5Writer / HDF5Reader / Notebook内の書き込みパス）から推定される
HDFファイルの構造をまとめたものです。実データのサンプルを照合できていないため、**推定項目は明示**しています。

> **サンプル確認状況**
> - `data/test` などのHDFサンプルを探索しましたが、本環境では確認できませんでした。
> - 実サンプルを確認でき次第、shape・dtype・単位などを更新してください。

## ファイル種別
- **processed HDF**: `*_up_processed.hdf`, `*_down_processed.hdf` など
  - 温度・XRD・圧力の統合データ、ピーク解析結果、補間済みデータを保存
- **中間HDF（温度抽出など）**: `entry/value/T` 等を含む単純なHDF
- **NeXus (.nxs)**: 原データの検出器フレーム（2D画像）と露光時間を保持

## 共通設計指針
- ルートは `entry/` グループを持つ想定
- `entry/measured/*` は測定値、`entry/processed/*` は処理済み値、`entry/params/*` はパラメータを表す
- HDF5Writerは、`int` / `float` / `str` / `np.ndarray` / `pd.DataFrame` を保存可能

---

# 1. processed HDF 構造（推定）
**対象ファイル例:**
- `*_up_processed.hdf`
- `*_down_processed.hdf`

## 1.1 measured
```
entry/
  measured/
    value/
      T
      frame_T
      max_position_T
      frame_XRD
      pattern
      tth
      max_pos_V/
        kcl110
        dia111
      fitted_V/
        kcl110
        dia111
    error/
      T
      fitted_V_max/
        kcl110
        dia111
      fitted_V_min/
        kcl110
        dia111
```

### 推定内容
- `T`: 温度の時系列（1D）
- `frame_T`: 温度データに対応するフレーム番号
- `max_position_T`: 温度変化の最大位置（温度センサー処理由来）
- `frame_XRD`: XRDパターン取得フレーム
- `pattern`: XRDの1Dパターン（`tth` と同じ長さの強度配列）
- `tth`: 2θ軸（度）
- `max_pos_V/*`: ピーク位置（体積換算 or 格子定数換算が入っている可能性）
- `fitted_V/*`: フィットされた体積もしくは格子定数関連値
- `error/*`: 対応する誤差（標準偏差、フィット誤差等）

## 1.2 params
```
entry/
  params/
    framerate/
      T
      XRD
    frame/
      T
      XRD
    x-ray_wavelength
```

### 推定内容
- `framerate/T`, `framerate/XRD`: 各測定のフレームレート
- `frame/T`, `frame/XRD`: 各測定のフレーム総数
- `x-ray_wavelength`: X線波長（単位は要確認）

## 1.3 processed
```
entry/
  processed/
    value/
      interpolated_T
      P
    error/
      interpolated_T
      P
```

### 推定内容
- `interpolated_T`: XRDフレームに補間された温度
- `P`: 圧力の推定値（多くは回折ピークから推定）
- `error/*`: それぞれの誤差

## 1.4 pwlf_fitting
```
entry/
  pwlf_fitting/
    segment_2/
      RSS
      breakpoints_x
      breakpoints_y
      intercepts
      slopes
    segment_3/
      ...
    segment_4/
      ...
    segment_5/
      ...
```

### 推定内容
- Piecewise Linear Fit の結果（セグメントごと）
- `breakpoints_x/y`: 折れ点
- `intercepts`, `slopes`: 各セグメントの線形係数
- `RSS`: 残差平方和

---

# 2. 中間HDF（温度抽出など）
**Notebookで一時的に作成されるHDF。**

```
entry/
  value/
    T
    scale
  error/
    T
    scale
  spe/
    2d_max_intensity
```

### 推定内容
- `T`: 温度測定値
- `scale`: 温度スケール（校正係数など）
- `spe/2d_max_intensity`: SPE由来の最大強度

---

# 3. NeXus (.nxs)
```
entry/
  instrument/
    detector/
      data
      count_time
```

### 推定内容
- `data`: detectorの2Dフレーム（shape: [frame, y, x]）
- `count_time`: 露光時間（ms）

---

# 4. 推察されるドメイン仕様
- **高圧・高温下でのXRD測定**を前提にした構成
- 温度・圧力・XRDパターンを**フレーム同期**で統合
- **ダイヤモンド（dia111）**と**KCl（kcl110）**のピーク解析から
  格子定数・体積を推定し、それを圧力推定に利用している可能性
- 昇圧・降圧サイクルを **up/down processed HDF** に分離

---

# 5. TODO（サンプル確認後に追記すべき項目）
- 各データセットの **shape** と **dtype**
- 単位（K / GPa / degree など）
- `max_position_T` / `max_pos_V` の厳密な意味
- `P` の推定方法（EOSフィットか、ピーク位置から換算か）

