# 策略仓位实时更新表[realtimeposition]

---

| tradingday      | accountid        | stategyid       | instrumentid    | total           | updatetime | 
| --------------- |  --------------- | --------------- | --------------- | --------------- | --- |
| 交易日          | 账号ID           | 策略名          | 合约名          | 持仓(+0-)       | 更新时间 |

- realtimeposition表用于实时更新期货账号中各个策略的实时持仓
- 交易日、账号、策略名构成唯一主键
