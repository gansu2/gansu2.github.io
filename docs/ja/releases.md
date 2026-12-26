---
layout: default
title: "リリース履歴"
nav_order: 85
lang: ja
hreflang_alt: "en/releases"
hreflang_lang: "en"
description: "GANSU2 の各版の主な変更と、計算し直しをお勧めする不具合の修正。"
---

# リリース履歴

各版の主な変更です。詳しい内容は、各版の「リリースノート」（GitHub の [gansu2/dist](https://github.com/gansu2/dist/releases)、日本語）にあります。**計算し直し**は、その版より前の版で得た結果が誤っている可能性のあるものです。

前の版を使うには、版を指定してインストールします（PyPI は 2026.9.19 から）。

```bash
pip install gansu2==2026.12.20
```

## 2026.12.26（2026-12-26）

- UHF の安定性解析を既定で行い、不安定な解からより低い解へ進みます（`--uhf_stability`）。原子ごとに不対電子の向きを指定する初期推定（`--guess_atom_spin`）を追加しました。
- 対称な分子で、縮退した状態や軌道の扱いが GPU や実行によって変わらないようにしました（CIS などの Davidson 法、DLPNO、NTO）。縮退した状態の振動子強度は組の平均にします。
- 積分・勾配・Hessian・post-HF・CASSCF を速くしました。
- **計算し直し**：STEOM-CCSD の励起エネルギー（最大 26 meV 低かった）、補助基底が線形従属に近いときの RI の解析勾配、GPU 2 枚以上の `direct_ri` / `semi_direct_ri`（初期推定 MINAO / SAD）、Kohn–Sham の `ri_j` の構造最適化、r¹ の項を持つ ECP、UHF のエネルギー（不安定な解）、対称な分子の CIS の縮退した状態（6 状態以上）

[リリースノート](https://github.com/gansu2/dist/releases/tag/v2026.12.26)

## 2026.12.24（2026-12-24）

- `--eri_method hash` を速くしました。
- DMET-STEOM（`--dmet_cluster_solver dlpno`）のクラスタの基底状態の計算を速くしました。
- 既定の設定での計算結果は変わりません。

[リリースノート](https://github.com/gansu2/dist/releases/tag/v2026.12.24)

## 2026.12.22（2026-12-22）

- DFT の解析勾配、点電荷の積分、複数 GPU の RKS の Vxc と RI-CCSD を速くしました。
- meta-GGA（SCAN）、大きな系の IP-EOM-CCSD と DFT の格子、CASSCF / FCI の不具合を直しました。
- 既定の設定での計算結果は変わりません。

[リリースノート](https://github.com/gansu2/dist/releases/tag/v2026.12.22)

## 2026.12.20（2026-12-20）

- 構造最適化：RFO の optimizer（`--optimizer rfo`）と原子の固定（`--opt_frozen_atoms`）。
- 点電荷と QM 原子の Lennard-Jones 相互作用（`--point_charge_lj`）。
- 複数 GPU：RI-MP2 系の勾配、Kohn–Sham の `--eri_method direct`。
- 既定の設定での計算結果は変わりません。

[リリースノート](https://github.com/gansu2/dist/releases/tag/v2026.12.20)

## 2026.12.8（2026-12-08）

- **NVIDIA ドライバ 550 以上が必要になりました。**
- CASSCF の解析勾配と構造最適化、NEVPT2、ROHF 参照の CC の解析勾配、`--batch`（1 プロセスで複数の入力）を追加しました。
- CASSCF のオプション名を変えました。
- **計算し直し**：セルの外に原子を書いた周期系、RI の post-HF の勾配の ECP の項、THC-MP2 と hash_ri の MP2 の frozen core、振動数解析の虚数の振動数、点電荷を置いた構造最適化など

[リリースノート](https://github.com/gansu2/dist/releases/tag/v2026.12.8)

## 2026.11.17（2026-11-17）

- TDDFT（TDA / RPA）と TDHF を追加しました。
- 励起状態の解析勾配と構造最適化（CC2、EOM-CC2、EOM-CCSD、SOS-ADC(2)）を追加しました。
- UHF 参照の CC2 / EOM-CC2、UHF 参照の post-HF の RI 版、ゴースト原子を追加しました。
- **計算し直し**：RKS の RI-J の解析勾配、DMET-STEOM の振動子強度（diffuse 基底など）

[リリースノート](https://github.com/gansu2/dist/releases/tag/v2026.11.17)

## 2026.11.16（2026-11-16）

- 積分の計算を Rys 求積で作り直しました（direct の Fock は 50 倍以上、stored の ERI 構築は 10 倍以上速い）。
- CASSCF、混合基底、AutoAux の補助基底、解析勾配（SCS / SOS-MP2、ADC(2)）、開殻の DLPNO-CCSD(T) と FCI、k 点の HF を追加しました。
- キー無しで使える規模（Max Size）を 50 から 100 にしました。CLI は `libgansu2.so` を呼ぶ小さなラッパになりました。
- **値が変わるもの**：`-ag` を省いたときの補助基底（def2-universal-jkfit に）、DFT の解析勾配（格子の応答を含める）
- **計算し直し**：C-PCM の RKS、周期系の開殻 + 球面調和基底 + post-HF、post-HF・励起状態の構造最適化

[リリースノート](https://github.com/gansu2/dist/releases/tag/v2026.11.16)

## 2026.11.2（2026-11-02）

- 開殻の DFT（UKS / ROKS）、汎関数 BLYP・B3LYP・B3LYP5・PBE0、周期系（Γ 点）の UHF / ROHF と Kohn–Sham を追加しました。
- NCCL が不要になりました。
- **値が変わるもの**：SCF の収束しきい値の既定（1e-6 → 1e-10）、SOS-ADC(2) の `adc_c_c` の既定（0.85 → 1.17）
- **計算し直し**：DLPNO-CCSD / DLPNO-CCSD(T)、MP4、RI の MP2 系の frozen core、CC2 / EOM-CC2、一重項の EOM（MP2 / CC2 / CCSD）

[リリースノート](https://github.com/gansu2/dist/releases/tag/v2026.11.2)

## 2026.10.27（2026-10-27）

- libgomp（GCC の OpenMP ランタイム）が不要になり、最小構成のコンテナでも動きます。
- 計算結果は 2026.10.24 と同じです。

[リリースノート](https://github.com/gansu2/dist/releases/tag/v2026.10.27)

## 2026.10.24（2026-10-24）

- V100 に対応しました（x86_64 版）。
- **計算し直し**：数百原子規模の RKS、`eri_method=direct` の構造最適化、励起状態・post-HF（EOM-CCSD、STEOM-CCSD、EOM-CC2、EOM-MP2 など）、g 殻以上を含む ECP、MINAO の初期推定

[リリースノート](https://github.com/gansu2/dist/releases/tag/v2026.10.24)

## 2026.10.22（2026-10-22）

- Arm（aarch64）版を追加しました（GH200、GB200、GB10）。
- ライセンスの通信がプロキシ（`https_proxy`）に対応しました。
- **計算し直し**：2026.9.14〜2026.10.21 を Blackwell 世代の GPU（B200 / GB200、RTX 50 シリーズなど）で使った計算のうち、d 殻を含む基底、周期系、勾配

[リリースノート](https://github.com/gansu2/dist/releases/tag/v2026.10.22)

## 2026.10.21（2026-10-21）

- フローティングキーで実行しても、そのキーをマシンの既定キーとして保存しなくなりました。

[リリースノート](https://github.com/gansu2/dist/releases/tag/v2026.10.21)

## 2026.10.5（2026-10-05）

- フローティングライセンスの席の扱いを直しました（同じマシンで 2 つのキーを使うとき、エラーで止まったとき、`fork()` した子プロセス）。

[リリースノート](https://github.com/gansu2/dist/releases/tag/v2026.10.5)

## 2026.9.25（2026-09-25）

- 配布物を GANSU2 の利用規約で配布するようにしました（上流 GANSU の BSD-3 の表示は NOTICE に）。

## 2026.9.22（2026-09-21）

- C API のヘッダ（`gansu2_api.h`）を配布物に入れました。

## 2026.9.21（2026-09-21）

- PyPI の説明を直しました（コードは 2026.9.19 と同じ）。

## 2026.9.19（2026-09-19）

- 最初の PyPI 公開（`pip install gansu2`）。分子の DFT（RKS、SVWN5 / PBE）を追加しました。

## 2026.9.14（2026-09-15）

- 周期系（Γ 点の PBC-RHF）を追加しました。Python から `Molecule(..., lattice=)` で使えます。
- GPU は sm_80 / 86 / 89 / 90 / 100 / 120 に対応しました。
