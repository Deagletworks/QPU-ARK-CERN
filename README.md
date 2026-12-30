<img width="1349" height="736" alt="QPU -ARK-CERN" src="https://github.com/user-attachments/assets/37825272-cc93-4d28-8603-0959eaa0b5c5" />


# **QPU-ARK: 16元数・アンプリチューヘドロン幾何学による実時間 \$t\\bar{t}H\$ イベントトリガー・ハードウェアアクセラレータ**

**QPU-ARK**（開発：**Deagletworks Inc.**）は、CERN大型ハドロン衝突型加速器（LHC）の主要なヒッグス・トップ随伴生成（\$pp \\to t\\bar{t}H\$）崩壊3チャネルにおいて、サブ4.5 \$\\mu\\text{s}\$（@ 300 MHz）での実時間イベントフィルタリングおよび耐量子計算機暗号（PQC）監査署名を実行する、非フォン・ノイマン型決定論的FPGAハードウェアアクセラレータです。

* **チャネル 0**: \$H \\to \\gamma\\gamma\$（二光子崩壊）  
* **チャネル 1**: \$H \\to \\text{Multilepton}\$（多レプトン崩壊：\$WW^\* / ZZ^\* / \\tau\\tau\$）  
* **チャネル 2**: \$H \\to b\\bar{b}\$（ボトムクォーク対崩壊 ＋ FeRAM/VCSEL物理インターフェース）

📄 詳細な数理定式化、グラスマン多様体 \$G\_+(2,4)\$ プリュッカー正値性証明、および ATLAS Run 2 模擬データでのベンチマーク指標については、**WHITEPAPER.md** を参照してください。

---

## **主要機能**

1. **8ビット運動学 ＋ 交差項の16元数投影**:  
   再構成されたイベント観測量（\$m\_{bb}/m\_{\\gamma\\gamma}\$, \$\\Delta R\_{bb}\$, アプラナリティ \$A\$, \$H\_T^{\\text{had}}\$）および2次交差相関項を512ビットの Q16.16 固定小数点16次元ケーリー・ディクソン（16元数 \$\\mathbb{S}\$）レジスタに量子化・埋め込み。  
2. **閉ループ・メキシカンハット質量生成演算子**:  
   代数的零因子（例：\$(e\_3 \+ e\_{10})(e\_6 \- e\_{15}) \= 0\$）を実時間検出。有効質量ギャップ \$\\\|\\phi\\\| \= \\sqrt{\\mu\_{\\text{eff}}^2 / \\lambda}\$ を動的に変調することで、信号トポロジーを安定化させ、圧倒的な QCD \$t\\bar{t} \+ b\\bar{b}\$ 背景事象を **96.5%以上拒絶**。  
3. **超コンパクト時分割多重（TDM）演算アーキテクチャ**:  
   256ステップの16元数乗算器（cayley\_dickson\_mul\_exact）と45ステップのプリュッカー／ツイスター評価器（amplituhedron\_g24\_tdm）で単一の 32x32 符号付きDSPパイプラインを共有。3チャネル並列全体で **わずか約33〜36個の DSP48E2 スライス** のみで実装可能。  
4. **ゼロコピー AXI4-Stream DMA ＆ 256ビット PQC 監査トレイル**:  
   拒絶された QCD 背景ビートは DMA 転送前に内部破棄（filter\_rejects \= 1）。トリガー条件を満たした \$t\\bar{t}H\$ 候補イベントのみ、QuPUFハードウェア指紋と256ビットARXアバランシェ署名（best\_pqc\_signature）を結合した512ビットパケットとして出力。

---

## **物理アーキテクチャ概要**

![][image1]

---

## **クイックスタート**

### **1\. RTL シミュレーション (Icarus Verilog)**

3チャネル並列トリガーおよび AXI4-Stream ゼロコピー DMA テストベンチを実行します：

```sh
# 1) 3チャネル並列調停 ＆ 零因子注入検証テスト
iverilog -g2005 -o sim_3ch.vvp rtl/*.v tb/tb_tth_3channel_parallel.v
vvp sim_3ch.vvp

# 2) AXI4-Stream ゼロコピーパケット破棄、TLAST 伝播 ＆ バックプレッシャー検証
iverilog -g2005 -o sim_dma.vvp rtl/*.v tb/tb_axis_dma_tth_3ch.v
vvp sim_dma.vvp
```

### **2\. 運動学オフセット最適化 (Python)**

ATLAS \$t\\bar{t}H(b\\bar{b})\$ 模擬データと QCD \$t\\bar{t}b\\bar{b}\$ 背景事象を生成し、最適な Q16.16 チャネルオフセットを算出します：

```sh
pip install numpy
python3 host/benchmark_8bit_tth.py
```

### **3\. Vivado ビルド ＆ ブロックデザインフロー (300 MHz)**

Zynq UltraScale+ ブロックデザイン（Zynq PS HP0, AXI DMA, axis\_dma\_tth\_3ch\_wrapper の相互接続）を生成し、ビットストリーム（.bit, .hwh, .xsa）をエクスポートします：

```sh
source /tools/Xilinx/Vivado/2024.2/settings64.sh
vivado -mode batch -source scripts/create_bd_qpu_ark_dma.tcl
```

### **4\. 実機実証 (PYNQ / Zynq UltraScale+)**

生成された hw\_export\_dma/qpu\_ark\_dma\_system.{bit,hwh} を PYNQ ボードに転送し、ゼロコピー DMA によるイベントストリーム処理を実行します：

```py
import numpy as np
from host.pynq_axis_dma_burst import QpuArkDmaStreamDriver

OPT_BB = [0x0000E5A9, 0x000044DB, 0x0003ACAA, -0x000079EE,
          0x0002F390, 0x00052932, -0x0007F3AF, -0x0001A1DB]

drv = QpuArkDmaStreamDriver("./qpu_ark_dma_system.bit", ctrl_base=0xA0000000)
drv.load_offsets(OPT_BB, OPT_BB, OPT_BB)

rng = np.random.default_rng(42)
waves_yy = rng.integers(0, 0xFFFFFFFF, size=10000, dtype=np.uint32)
waves_ml = rng.integers(0, 0xFFFFFFFF, size=10000, dtype=np.uint32)
waves_bb = rng.integers(0, 0xFFFFFFFF, size=10000, dtype=np.uint32)

triggered_packets = drv.run_dma_batch(waves_yy, waves_ml, waves_bb, filter_rejects=True)
```

---

## **AXI4-Lite レジスタマップ要約 (Base: 0xA000\_0000)**

| オフセット | レジスタ名 | アクセス | 説明 |
| :---- | :---- | :---- | :---- |
| 0x000 | CTRL | R/W | \[0\]: filter\_rejects (DMAモード) / start\_event (Liteモード), \[1\]: inject\_zd, \[2\]: agora\_hazard, \[3\]: clear\_cnt |
| 0x004 | STATUS | RO | FSM状態 / スティッキー完了フラグ, global\_tth\_trigger, channel\_hit\_mask\[2:0\], winning\_channel\_id\[1:0\] |
| 0x008〜0x018 | COUNTERS | RO | cnt\_total\_rx, cnt\_global\_trig, cnt\_hit\_yy, cnt\_hit\_ml, cnt\_hit\_bb |
| 0x020〜0x03C | OFFSET\_YY | R/W | チャネル 0 (\$H \\to \\gamma\\gamma\$) 用 Q16.16 オフセット B0〜B7 |
| 0x040〜0x05C | OFFSET\_ML | R/W | チャネル 1 (多レプトン) 用 Q16.16 オフセット B0〜B7 |
| 0x060〜0x07C | OFFSET\_BB | R/W | チャネル 2 (\$H \\to b\\bar{b}\$) 用 Q16.16 オフセット B0〜B7 |

---

## **ライセンスと引用**

本プロジェクトは **Apache License 2.0** のもとで公開されています。詳細は [License](License.md)ファイルを参照してください。  
研究やトリガーアーキテクチャのベンチマークにおいて QPU-ARK を利用される場合は、Zenodo DOI を通じて **[White-Paper](White-Paper.md)** を引用してください。
