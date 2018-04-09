OnCPU()とOnCUDA()で囲った中で使えるフィルタ

| Internal Filter | Description |
|:-----------|:------------|
|Invert|
|MergeLuma / MergeChroma|
|Merge|
|Crop|後でAlign()が必要※|
|CropBottom|後でAlign()が必要※|
|AlignedSplice / UnalignedSplice|フレームノータッチ|
|AssumeFPS / AssumeScaledFPS / ChangeFPS / ConvertFPS|フレームノータッチ|
|DeleteFrame|フレームノータッチ|
|DuplicateFrame|フレームノータッチ|
|FreezeFrame|フレームノータッチ|
|Interleave|フレームノータッチ|
|Loop|フレームノータッチ|
|Reverse|フレームノータッチ|
|SelectEven / SelectOdd|フレームノータッチ|
|SelectEvery|フレームノータッチ|
|SelectRangeEvery|フレームノータッチ|
|Trim|フレームノータッチ|
|AssumeFrameBased / AssumeFieldBased|フレームノータッチ|
|AssumeBFF / AssumeTFF|フレームノータッチ|
|ComplementParity|
|DoubleWeave|
|Pulldown|
|SeparateFields|後でAlign()が必要※|
|Weave|
|ConditionalFilter / FrameEvaluate / ScriptClip / ConditionalSelect|
|ConditionalReader|
|WriteFile / WriteFileIf / WriteFileStart / WriteFileEnd|フレームノータッチ|
|BlankClip / Blackness|フレームノータッチ|
|ColorBars / ColorBarsHD|
|MessageClip|
|Version|

※後でAlign()が必要なフィルタは、そのフィルタ実行後、他のフィルタに渡す前にAlign()を入れる必要がある。後でAlign()が必要なフィルタと、フレームノータッチのフィルタを繋げる場合は、そのまま繋げて問題ない。