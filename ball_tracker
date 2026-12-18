import cv2
import numpy as np
import sys

BALL_DIAMETER = 65.0  # ボールの実寸直径 (mm)

mtx = np.array([
    [502.23343549, 0.0, 441.77777412],
    [0.0, 502.90515027, 271.3506745],
    [0.0, 0.0, 1.0]
])
dist = np.array([[0.06499769, -0.9029687, 0.00527708, 0.005094045, 0.03463443]])

FOCAL_LENGTH = mtx[0][0]

# --- 検出する色のHSV範囲設定 ---
COLOR_SETTINGS = {
    "Red": {
        "lower1": np.array([0, 70, 50]),   "upper1": np.array([10, 255, 255]),
        "lower2": np.array([170, 70, 50]), "upper2": np.array([180, 255, 255]),
        "draw_color": (0, 0, 255)
    },
    "Yellow": {
        "lower1": np.array([10, 60, 60]),  "upper1": np.array([40, 255, 255]),
        "lower2": None, "upper2": None,
        "draw_color": (0, 255, 255)
    },
    "Blue": {
        "lower1": np.array([95, 60, 60]),  "upper1": np.array([125, 255, 255]),
        "lower2": None, "upper2": None,
        "draw_color": (255, 0, 0)
    }
}


CAMERA_INDEX = 0
cap = cv2.VideoCapture(CAMERA_INDEX, cv2.CAP_V4L2)

if not cap.isOpened():
    print("エラー: カメラにアクセスできません。")
    sys.exit()

kernel = np.ones((5, 5), np.uint8)
printed_res = False

while True:
    ret, frame = cap.read()
    if not ret:
        break

    if not printed_res:
        h_raw, w_raw = frame.shape[:2]
        print(f"カメラ解像度: {w_raw} x {h_raw}")
        printed_res = True

    
    frame = cv2.undistort(frame, mtx, dist, None, mtx)

  
    h, w, _ = frame.shape
    start_x = int(w * 0.38)
    end_x = int(w * 0.74)

    roi = frame[:, start_x:end_x]
    hsv = cv2.cvtColor(roi, cv2.COLOR_BGR2HSV)

    for color_name, params in COLOR_SETTINGS.items():
        # 二値化（マスク画像の生成）
        if color_name == "Red":
            mask1 = cv2.inRange(hsv, params["lower1"], params["upper1"])
            mask2 = cv2.inRange(hsv, params["lower2"], params["upper2"])
            mask = cv2.bitwise_or(mask1, mask2)
        else:
            mask = cv2.inRange(hsv, params["lower1"], params["upper1"])

        # ノイズ消去 (OPEN) ＋ 光の反射穴を埋める処理 (CLOSE)
        mask = cv2.morphologyEx(mask, cv2.MORPH_OPEN, kernel)
        mask = cv2.morphologyEx(mask, cv2.MORPH_CLOSE, kernel)

        cv2.imshow(f"Mask_{color_name}", mask)

        # 輪郭抽出
        contours, _ = cv2.findContours(mask, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
        valid_balls = []

        for cnt in contours:
            area = cv2.contourArea(cnt)
            # 小さなノイズを除外（遠方のボールも測るため150に設定）
            if area < 150:
                continue

            # 縦横比チェック（細長い段ボールの縁などを除外）
            x, y, border_w, border_h = cv2.boundingRect(cnt)
            if border_h == 0:
                continue
            aspect_ratio = float(border_w) / border_h
            if not (0.6 <= aspect_ratio <= 1.4):
                continue

            # 円形度チェック（遠方のギザギザを考慮して0.45以上）
            perimeter = cv2.arcLength(cnt, True)
            if perimeter == 0:
                continue
            circularity = 4 * np.pi * (area / (perimeter * perimeter))
            if circularity < 0.45:
                continue

            valid_balls.append(cnt)

        if valid_balls:
            best_ball = max(valid_balls, key=cv2.contourArea)

            # 影やノイズの影響を抑えるため、輪郭の面積から直径(pixel)を逆算
            area = cv2.contourArea(best_ball)
            diameter_pixel = 2.0 * np.sqrt(area / np.pi)

            # 描画の中心座標のみ外接円から取得
            ((circle_x, circle_y), _) = cv2.minEnclosingCircle(best_ball)

            if diameter_pixel > 15:
                distance = (BALL_DIAMETER * FOCAL_LENGTH) / diameter_pixel

                actual_cx = int(circle_x) + start_x
                actual_cy = int(circle_y)
                radius = int(diameter_pixel / 2)

                # 計算に使った直径と一致する円と距離を描画
                cv2.circle(frame, (actual_cx, actual_cy), radius, params["draw_color"], 2)
                text = f"{color_name}: {distance:.1f}mm"
                cv2.putText(
                    frame,
                    text,
                    (actual_cx - 40, actual_cy - radius - 10),
                    cv2.FONT_HERSHEY_SIMPLEX,
                    0.5,
                    params["draw_color"],
                    2
                )

    # ROIの境界線を表示
    cv2.line(frame, (start_x, 0), (start_x, h), (0, 255, 0), 1)
    cv2.line(frame, (end_x, 0), (end_x, h), (0, 255, 0), 1)

    cv2.imshow("Multi-Color Ball Tracker", frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
