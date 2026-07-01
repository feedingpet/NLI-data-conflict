=== STEP 5: Precision ===
|D∩C| = 0
|Agap| = 0
|Hint| = 38
|Hext| = 0
Precision_adj = (0 + 0) / 38 = 0.000

=== STEP 6: EMS ===

============================================================
   CONFLICT DETECTION EVALUATION REPORT
============================================================

DATA
  Ground Truth pairs (C)         : 5
  Model output pairs (D)         : 38

MATCHING (line-overlap)
  D∩C (matched)                  : 0
  D\C (unmatched, needs judge)   : 38
  C pairs missed by D            : 5

METRIC 2 — Recall@all (weighted by Sseverity)
  Total severity weight (C)      : 2.340
  Matched weight                 : 0.000
  Recall@all weighted            : 0.000

METRIC 3 — LLM-verified Precision
  |D∩C|                          : 0
  |Agap| (real, GT missed)       : 0
  |Hint| (hallucination nội sinh): 38
  |Hext| (hallucination ngoại sinh): 0
  Precision_adj                  : 0.000

METRIC 4 — EMS (Explanation Match Score)
  Pairs scored                   : 0
  Avg EMS                        : 0.000

METRIC 5 — SCHR (Hallucination Rate)
  CHRint                         : 1.000
  CHRext                         : 0.000
  AGR                            : 0.000
  SCHR = CHRint + CHRext         : 1.000

UCI — Unified Conflict Index
  β1=0.4 × Recall    = 0.000
  β2=0.4 × Precision = 0.000
  β3=0.2 × EMS       = 0.000
  Penalty (1-SCHR)   = 0.000
  UCI                = 0.000
============================================================

SSEVERITY BREAKDOWN (per C pair)
  Mean severity                  : 0.468
  Nhẹ    (<0.3)                  : 0
  Vừa    (0.3-0.7)               : 5
  Nặng   (>=0.7)                 : 0

C PAIRS MISSED BY MODEL (False Negatives)
  [sev=0.42] STT1 Thời gian mở cửa Seaview Lounge
    GT:  nan
    CF:  nan
  [sev=0.54] STT1 Thời gian mở cửa Seaview Lounge
    GT:  nan
    CF:  nan
  [sev=0.42] STT2 Thời gian mở cửa Lotus
    GT:  nan
    CF:  nan
  [sev=0.42] STT3 Đặc trưng của nhà hàng Lotus
    GT:  nan
    CF:  nan
  [sev=0.54] STT4 Thời gian mở cửa Jasmine
    GT:  nan
    CF:  nan