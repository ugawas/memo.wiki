# 予約ブロックの確認
tune2fs -l /dev/xvdc

Reserved block count:

# 予約ブロックの調整(%)
tune2fs -m 0 /dev/xvdc