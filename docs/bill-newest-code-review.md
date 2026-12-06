# Remaining code issues to address to ensure paper results are correct

🔴 = corrupts main results · 🟠 = affects some results or a stated claim · 🟡 = minor

Numbers refer to line numbers in the current code files.

## Step 1 — Code fixes

### 🔴 1.1 Border cue trained on one statistic, applied as another
- **Issue:**
  - The border bound is trained on natural images with the two-patch `Rb` (`nat_near_far_dv_2.m:129,170`). Each half is normalized separately.
  - On GTR images, near pairs use `Rb12`, a single border-centred patch that is not contrast-normalized (`self_sup_tex_disc.m:680,741`). Far pairs use `Rb` (`:799,854`).
- **Effect:** Every cb/c discrimination number, and segmentation. Within an image, near and far pairs get different border statistics.
- **Fix (pick one):**
  - **(a) Quickest:** use `flgs(5)=0` in every run. Near pairs then use `Rb`, matching training. The paper text then needs to change (Step 3).
  - **(b) Keep the centred patch:**
    1. In `nat_near_far_dv_2.m:129,170`, replace `Rb(...)` with `Rb12` applied to the centre crop `ptch(1:psz, psz/2+1:psz+psz/2, :, i)`. Here `ptch` is `ptchf` at `:129` and `ptchn` at `:170`.
    2. Normalize that crop exactly like `ptch12` in `self_sup_tex_disc.m`: `ptch_norm` + `rot`, no `cntrst_norm`.
    3. In `self_sup_tex_disc.m:799,854`, do the same for far pairs: join the two patches, then take the centre crop.

### 🟠 1.2 All-pairs similarity hard-codes the power constant and level
- **Issue:** `mk_phi.m:24,27` and `mk_phi_c.m:24,27` set `lev = 1` and `b0 = 0.00005`.
  - The trained content DV uses `b0 = 4.9e-4` at level 1 (`b0_opt_nat.mat`), so this is 10× off.
  - At levels 2, 4 and 8 it also uses level-1 bin bounds.
- **Effect:** Mutual similarity, isolated-patch assignment and region merging. That covers every model with $w$ (Figs 4C, 5A, 6B).
- **Fix:**
  1. Delete those two lines in both files.
  2. Add `lev,b0` to both function signatures.
  3. Pass `lev,b0` at the calls: `self_sup_tex_disc.m:589,592`, `self_sup_tex_segm.m:560,563`, `ss_disc.m:294,297`, `ss_segm.m:268,271`.

### 🟠 1.3 Segmentation self-training uses content + border
- **Issue:** Every saved segmentation run has `flgs(2)=0`, which makes `self_sup_tex_segm.m:861-867` use `rbcn`/`rbcf`.
- **Effect:** Fig 6B. The paper says content only (lines 338–347).
- **Fix:** Set `flgs(2)=1` in `GTR_segment.m:19`.

### 🟠 1.4 "c" model: border classes balanced non-randomly
- **Issue:** `nat_near_far_dv_2.m:447` balances the two classes by taking the first `nm` pairs in image order. So the "near" class comes mostly from image Sets 9 and 10.
- **Effect:** The c bars in Figs 4C, 5A and 6B.
- **Fix:**
  1. Before line 448, add `ph = randperm(hicnt,nm); pl = randperm(locnt,nm);`
  2. Use `rb1sh(ph), rb2sh(ph), rb1sl(pl), rb2sl(pl)` in both `classify_normals` calls.

### 🟠 1.5 Color segmentation crashes (Fig 8B)
- **Issue:** `self_sup_tex_segm.m:638,695,755,809,966` call `dvhcfun`, which is never defined.
- **Fix:**
  1. At those lines, change `dvhcfun` → `dvhfun`.
  2. In the NaN fallback 2 lines below each one, change `dvhfun` → `dvhfun3`, as in `self_sup_tex_disc.m:660-662`.

### 🟡 1.6 Bin search skips some bins
- **Issue:** In `opt_bins_nat.m:126-143`, once a split has been accepted in a pass, the code tests bin `i+di` but freezes bin `i` on rejection. Some bins are never tested again.
- **Effect:** Bins are under-optimized. Fig 12 bin counts change, and accuracy changes slightly.
- **Fix:**
  1. Add `p = i + di;` at the top of the `for` loop.
  2. Use `bins(p)` in the `if` and in the reject branch, and pass `p` to `find_bnd`.
  3. In the accept branch, replace the `for j` loop with `bins(p+2:mbin) = bins(p+1:mbin-1); bins(p+1) = 0;`. Place this **after** `mbin = mbin+1`.

### 🟡 1.7 Pertex sheets differ between discrimination and segmentation
- **Issue:** Discrimination uses P31–90 (`self_sup_tex_disc.m:96`, `del = 30`). Segmentation uses P271–330 (`self_sup_tex_segm.m:108`, `del = 270`).
- **Fix:** Use the same `del` in both. If the difference is intentional, say so in the paper.

### 🟡 1.8 Rare lost patch in isolated-patch grouping
- **Issue:** When two isolated patches join a new group, `mk_groups.m:139-142` sets `gcnt = 1` instead of 2, so the second patch overwrites the first.
- **Fix:** In that `else` branch, replace `gcnt(gn) = gcnt(gn) + 1;` with `gcnt(gn) = 2;`

## Step 2 — Reruns

Run with the optics filter off everywhere: `filter = 0` in the training scripts, and `flgs(7)=0` in the GTR scripts.

1. `opt_bins_nat`: all levels (1, 2, 4, 8), all feature dims.
2. `nat_near_far_dv_2`: all levels, with `colorflg = 0` and `colorflg = 1`.
3. `GTR_disc`: every flag set behind Figs 4C, 5A and 8A.
   - Achromatic: `[lev 0 1 1 c 0 0]` (cb) and `[lev 0 1 2 c 0 0]` (c), for `lev` = 1, 2, 4, 8.
   - Color: `[1 0 1 1 c 1 0]` and `[1 0 1 2 c 1 0]` with `itype = [2;5;6]`.
   - `c` = `flgs(5)`: 0 if you chose fix 1.1(a), 1 if you chose (b).
4. `GTR_segment`: border flag 1 and 2, achromatic and color (Figs 6B, 8B).
5. Regenerate the inputs for Figs 5B, 5C and 5D. `sep_joined_plots.m` and `self_sup_figs.m` use hand-entered numbers.
6. Two checks on the new runs:
   - `nat_near_far_dv_2` drops pairs whose histogram LLR is 0, because `log(0) = -Inf`. If `n0s` or `n0d` is more than about 1% of 7820, tell Abhranil.
   - If the chosen per-image criterion `gcopt` is often 0 (the bottom of the grid), lower `gcmn` to `-4` in `self_sup_tex_disc.m:462` and `self_sup_tex_segm.m:419`, then rerun steps 3–4.

## Step 3 — Paper text updates

This is based on the older draft of the paper that I have. So you may have updated some of this already in your current draft.

| Paper | Change to |
|---|---|
| Optics filter applied (lines 130, 524–525) | Remove it |
| Border cue from one centred 1° patch (line 166) | "from the two joined patches", if fix 1.1(a) is used |
| c model avoids far-pair border responses (lines 222–233) | Only the border DV is near-only. The combined border+content bound is still trained near vs far (`nat_near_far_dv_2.m:485-489`) |
| Fig 6: $\gamma_l=0.75,\ \gamma_c=1.1,\ \gamma_r=0.8$ | The values from the new `GTR_segment` run. Note that $\gamma_l$ is an offset added to each image's learned criterion |
| 396 images, 7920 + 7920 pairs | 391 images, 7820 + 7820 pairs |
| 121 ($\gamma$, $w$) values | 441 (21 × 21) |
| Patches are 1° | 1.07° (64 px at 60 ppd) |
| GTR near pair "to the left" | to the right |
| Regions merged whenever similarity > $\gamma_r$ | Only the single most similar pair of regions is merged, once |
| Isolated patch → region with the highest *average* similarity | → region holding the single most similar patch, if that similarity > 0 |
