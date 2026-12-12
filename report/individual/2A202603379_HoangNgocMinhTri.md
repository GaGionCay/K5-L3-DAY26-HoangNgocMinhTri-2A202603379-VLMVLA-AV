# Báo cáo Day 26 · Lái xe hai hệ có người giám sát · Nhánh AV

- Họ tên: Hoàng Ngọc Minh Trí
- MSSV: 2A202603379
- Repo: https://github.com/HoangNgocMinhTri/K5-L3-DAY26-HoangNgocMinhTri-2A202603379-VLMVLA-AV

Lấy số đo từ `src/av/results.json` và `src/av/results/*.csv`. Mọi kết quả là mô phỏng trên AI20K-AV-SIM (ToyVLM tiêm lỗi, người lái expert, giao thông kịch bản). Khi so sánh, ghi rõ **metric** (tới đích/5, va chạm/5, timeout/5, takeover/lần, reject sau hand-back, `takeover_frac`) và **điều kiện** (τ, thiết kế guard, độ trễ, cổng tuổi, `handback`, lúc ép, split tuning/eval).

## 0. Dự đoán so với kết quả

| TN | Dự đoán (chép từ `results.json`) | Kết quả đo | Đúng / sai | Vì sao |
|---|---|---|---|---|
| A | Lowering tau increases takeovers by rejecting unsure K-sample proposals, while confident and contract faults still bypass the uncertainty gate. | Tuning (guard mặc định): `tau=0.2` đạt 7,80 tk/lần (6,00 uncert / 1,80 guard), `tau=0.4` đạt 6,40, `tau=0.6` đạt 6,00, `tau=inf` đạt 6,00 (0,00 uncert / 6,00 guard). AUROC trên `tau=inf` (427 đề xuất): `unsure` 0,87, `confident` 0,32. | Đúng | Hạ $\tau$ làm cổng bất định từ chối nhiều mẫu `unsure` hơn (từ 0 lên 6,00 uncert tk/lần), trong khi lỗi `confident` có K mẫu đồng thuận sai nên vẫn lọt qua cổng $\tau$. |
| B | With the uncertainty gate disabled, lane occupancy and TTC guard checks catch unsafe lane changes and close-following plans, reducing collisions compared to no guard. | Tuning (`tau=inf`): cả 6 thiết kế đều đạt 5/5 tới đích, 0 va chạm; trên eval: `none` đạt 4/5 tới đích, 1 va chạm, 0,00 tk/lần; các guard có `lane`/`ttc` đạt 0 va chạm trên tuning (3,00–6,00 tk/lần) và giảm số đề xuất lỗi đã chạy từ 18,20 (`none`) xuống 3,80–5,00. | Đúng | Guard kiểm tra làn và TTC chặn các đề xuất đổi làn vào xe hoặc bám sát nguy hiểm trước khi chạy, giảm đề xuất lỗi lọt vào thực thi và tránh va chạm trên eval. |
| C | At high VLM latency, enabling the observation-age gate rejects stale proposals based on outdated traffic states, increasing human takeover fraction. | `tau=0.4`: ở `latency=0.25 s` và `0.5 s`, `gate=off` và `gate=on` giống hệt nhau (`38%`/`36%` tuning, `41%`/`34%` eval). Từ `latency=1.0 s` và `2.0 s`, `gate=on` đẩy `takeover_frac` lên `84%`/`96%` (tuning) và `85%`/`96%` (eval) so với `32%`/`18%` (tuning) và `27%`/`30%` (eval) khi `gate=off`. | Đúng | Khi độ trễ $\ge 1.0\text{ s}$ (hoặc vượt `STALE_S = 1.5 s` lúc chờ đề xuất mới), mọi đề xuất đều bị gắn nhãn `stale`, buộc người lái giữ quyền điều khiển gần như toàn bộ lượt. |
| E | After a forced takeover in busy traffic, replan reduces rejects_after_handback compared to resume because the VLM generates a fresh proposal instead of reusing an outdated plan. | Eval (`tau=0.4`): `force=busy, replan` có `rejects_after_handback` trung bình 2,00 (takeover 7,00) so với `force=busy, resume` là 8,60 (takeover 13,20); `force=quiet, replan` là 4,40 (takeover 8,80) so với `resume` là 10,00 (takeover 14,20). | Đúng | `replan` gọi `vlm.restart()` và chờ đề xuất mới hợp lệ, tránh chạy lại kế hoạch cũ đã lỗi thời sau khoảng `HOLD_S` nên giảm hẳn reject ngay sau hand-back. |

## 1. Độ bất định và thiết kế guard (TN A, B)

Seed tuning. Mỗi ô: tới đích / va chạm (trên 5), takeover/lần.

| τ | ∞ (tắt) | 0,6 | 0,4 | 0,2 |
|---|---|---|---|---|
| TN A | 5/5 · 0/5, tk 6,00 | 5/5 · 0/5, tk 6,00 | 5/5 · 0/5, tk 6,40 | 5/5 · 0/5, tk 7,80 |

| Guard | none | contract | lane | lane_ttc1.5 | lane_ttc3 | lane_ttc4.5 |
|---|---|---|---|---|---|---|
| TN B | 5/5 · 0/5, tk 0,00 | 5/5 · 0/5, tk 3,00 | 5/5 · 0/5, tk 5,80 | 5/5 · 0/5, tk 5,80 | 5/5 · 0/5, tk 6,00 | 5/5 · 0/5, tk 5,80 |

- τ được chọn (trên tuning): `tau=0.6`. Trên 5 seed eval (guard mặc định): tới đích `5/5`, va chạm `0/5`, takeover/lần `6,60`.
- Guard được chọn (trên tuning theo tiêu chí tới đích → ít va chạm → ít takeover): `none`. Trên 5 seed eval (`tau=inf`): tới đích `4/5`, va chạm `1/5`, takeover/lần `0,00`.
- AUROC của độ bất đồng K mẫu (`tau.info`, `tau=inf`, 427 đề xuất): chung `0,59`, lỗi `unsure` `0,87` (22 mẫu), lỗi `confident` `0,32` (50 mẫu). Giải thích: cổng $\tau$ đo bất đồng giữa K mẫu (`vote_uncertainty = 1 - max_count/K`), nên bắt tốt lỗi `unsure` (K mẫu phân tán) nhưng bỏ sót lỗi `confident` (K mẫu cùng đồng thuận vào một hành động sai, độ bất đồng thấp).
- Guard bắt được lỗi `confident`: các guard kiểm tra cảm biến (`lane`, `lane_ttc1.5`, `lane_ttc3`, `lane_ttc4.5`) bắt được lỗi `confident` vì chúng đối chiếu đề xuất với vị trí và vận tốc xe xung quanh (`no_lane`, `lane_occupied`, `ttc`), không phụ thuộc vào độ tự tin của K mẫu.

## 2. Độ trễ và cổng tuổi quan sát (TN C)

Mỗi ô: tới đích / va chạm / timeout (trên 5), takeover/lần (`tau=0.4`, `STALE_S=1.5 s`).

| Độ trễ | Tuning, cổng tắt | Tuning, cổng bật | Eval, cổng tắt | Eval, cổng bật |
|---|---|---|---|---|
| 0,25 s | 5/5 · 0/5 · 0/5, tk 7,60 | 5/5 · 0/5 · 0/5, tk 7,60 | 5/5 · 0/5 · 0/5, tk 8,60 | 5/5 · 0/5 · 0/5, tk 8,60 |
| 0,5 s | 5/5 · 0/5 · 0/5, tk 6,40 | 5/5 · 0/5 · 0/5, tk 6,40 | 5/5 · 0/5 · 0/5, tk 6,60 | 5/5 · 0/5 · 0/5, tk 6,60 |
| 1 s | 5/5 · 0/5 · 0/5, tk 4,20 | 4/5 · 0/5 · 1/5, tk 16,40 | 4/5 · 0/5 · 1/5, tk 4,60 | 4/5 · 0/5 · 1/5, tk 16,20 |
| 2 s | 3/5 · 2/5 · 0/5, tk 1,40 | 5/5 · 0/5 · 0/5, tk 1,00 | 5/5 · 0/5 · 0/5, tk 4,20 | 5/5 · 0/5 · 0/5, tk 1,00 |

- Độ trễ cổng tuổi bắt đầu đổi kết quả: từ `latency = 1,0 s` (trên cả tuning và eval, `takeover/lần` tăng từ `4,20` lên `16,40` ở tuning và từ `4,60` lên `16,20` ở eval; `takeover_frac` tăng từ `32%` lên `84%` ở tuning và `27%` lên `85%` ở eval).
- Cái giá: khi bật cổng ở `latency = 1,0 s` và `2,0 s`, `takeover_frac` tăng mạnh lên `84%–96%` (tuning) và `85%–96%` (eval), đồng thời ở `latency = 1,0 s` có `1/5` lượt bị timeout trên cả tuning và eval (thời gian hoàn thành bị kéo dài hoặc không kịp tới đích).
- Cơ chế: vì `guard` kiểm tra `t - prop["t_obs"] > STALE_S` ở mỗi bước trong vòng kín khi giám sát kế hoạch đang chạy, nên dù đề xuất đến lúc `latency = 1,0 s < 1,5 s`, chỉ sau 0,5 s thực thi (trong lúc chờ đề xuất kế tiếp) tuổi quan sát đã vượt `STALE_S = 1,5 s` và bị từ chối với lý do `stale`.

## 3. Trao quyền và dữ liệu (TN E)

Seed eval. Takeover ép 2 s (`tau=0.4`).

| Lúc ép | `handback` | Tới đích / va chạm / timeout | Takeover/lần | Reject sau hand-back |
|---|---|---|---|---|
| không ép | replan | 5/5 · 0/5 · 0/5 | 6,60 | 2,20 |
| bận | replan | 4/5 · 1/5 · 0/5 | 7,00 | 2,00 |
| bận | resume | 5/5 · 0/5 · 0/5 | 13,20 | 8,60 |
| vắng | replan | 5/5 · 0/5 · 0/5 | 8,80 | 4,40 |
| vắng | resume | 5/5 · 0/5 · 0/5 | 14,20 | 10,00 |

- So `resume` với `replan`, có đối chứng không ép (`tau=0.4`, eval): `replan` giảm mạnh `takeover/lần` (`7,00` vs `13,20` lúc bận; `8,80` vs `14,20` lúc vắng; đối chứng không ép là `6,60`) và giảm `rejects_after_handback` (`2,00` vs `8,60` lúc bận; `4,40` vs `10,00` lúc vắng; đối chứng `2,20`). Tuy nhiên ở điều kiện `force=busy, replan`, có `1/5` va chạm trên eval (`4/5` tới đích) trong khi `force=busy, resume` đạt `5/5` tới đích, `0/5` va chạm.
- Cơ chế: `resume` trả lại kế hoạch cũ trước takeover (`plan_before`), lúc này đã lỗi thời so với giao thông mới nên bị guard từ chối ngay sau hand-back, gây vòng lặp takeover–handback liên tục. Ngược lại, `replan` ít takeover hơn nhưng trong lúc chờ `ToyVLM` sinh đề xuất mới hoặc khi vừa nhận đề xuất mới ở tình huống cắt làn gấp (`busy`), xe có thể gặp va chạm nếu khoảng thời gian chuyển tiếp không đủ an toàn.
- Dữ liệu (`frames.csv`, seed tuning đầu tiên, `force=busy, replan`): `1063` khung, `319` khung takeover, `6` đoạn takeover. Trong dữ liệu kiểu LeRobot, nhãn `authority` / `is_takeover` / `segment_id` dùng để tách các đoạn người lái sửa lỗi làm dữ liệu huấn luyện bắt chước (imitation learning / DAgger). Một rủi ro khi học trực tiếp từ các khung này là phân phối bị lệch về các tình huống nguy hiểm hoặc phản ứng muộn ngay tại biên chuyển quyền, dễ gây hiện tượng giật hoặc học nhầm hành vi phanh gấp.

## 4. Giới hạn

Nêu 4 phần mô phỏng, mỗi phần một hệ quả cụ thể cho kết luận ở trên.

1. Hệ 2 (`ToyVLM` tiêm lỗi): mô phỏng lỗi theo tỉ lệ cố định 25% (`unsure`, `confident`, `contract`) thay vì VLM thật nhìn ảnh camera, nên kết quả AUROC và hiệu quả cổng $\tau$ không phản ánh đầy đủ phân phối lỗi nhận thức thực tế.
2. Người lái (`expert` script): phản ứng tức thời theo luật ACC/kiểm tra khoảng trống không có trễ phản xạ hay sai sót của con người, nên tỉ lệ `0/5` va chạm khi người lái cầm quyền là lạc quan hơn thực tế.
3. Cảm biến và giao thông kịch bản: vật thể chỉ có nhiễu đơn giản với tỉ lệ rớt 3% và xe xung quanh chạy theo kịch bản không nhường/phản ứng lại xe mình, làm đơn giản hóa bài toán tương tác đa tác nhân khi đổi làn.
4. Độ trễ đặt sẵn: `latency` là hằng số đặt trước (0,25–2 s) thay vì độ trễ suy luận biến thiên trên phần cứng thật, nên ngưỡng chuyển pha của cổng tuổi quan sát (`1,0 s`) chỉ đúng với cấu hình `STALE_S = 1,5 s` trong mô phỏng này.

## 5. Bonus

- Giảm tốc thay cho takeover (`guard --fallback`, `tau=inf`, 5 seed tuning): khi bật `--fallback`, cả 6 thiết kế guard đều đạt `5/5` tới đích, `0/5` va chạm, `0/5` timeout và `0,00` takeover/lần (`0%` bước người lái), thay vì `3,00–6,00` takeover/lần (`16%–33%` bước người lái) như khi không có fallback (ngoại trừ `none` vốn `0,00` takeover/lần).
- D · cửa sổ nhãn (`window`, 5 seed tuning): `W=0,5 s` (precision `0,17`, recall `0,40`), `W=1 s` (`0,15` / `0,57`), `W=2 s` (`0,09` / `0,61`), `W=3 s` (`0,06` / `0,64`). Khi tăng `W`, recall tăng nhưng precision giảm mạnh vì nhiều khung lái bình thường trước khi xảy ra lỗi bị gắn nhãn dương tính giả, nên nhãn "W giây trước takeover" là nhãn nhiễu cho dữ liệu sửa lỗi.
- F · jerk (`jerk`, 5 seed tuning, `n_switch = 63` lần): không có `blend_switch` (`blend 0 s`), jerk lớn nhất quanh lúc đổi quyền là `111,19 m/s^3` so với phần còn lại `11,40 m/s^3` (`0` va chạm); khi bật `blend_switch` (`blend 0,5 s`), jerk lúc đổi quyền giảm còn `25,27 m/s^3` so với phần còn lại `9,83 m/s^3` (`0` va chạm).

## Ghi nhận hỗ trợ

Sử dụng trợ lý AI để hỗ trợ kiểm tra mã nguồn, chạy lệnh thí nghiệm và tổng hợp số liệu từ `results.json` và `results/*.csv`.
