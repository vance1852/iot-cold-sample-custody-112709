# 低温样品的机械臂换位与进样签发

fixtures/equipment.json 登记本地试验台设备和业务资料。fixtures/shift.ndjson 是合成班次消息，消息中的实物编号只用于演练。无需连接现场控制器。

## 班次资料

实验室采用合成数值样品。所有设备时刻以站时钟秒计，interval_s 的结束点不包含在区间内。收料按 sample 及独立 aliquot 标识，柜内正向状态只有设备资料登记的一类。柜状态和槽位识别是两类观测，状态合格不能推出柜里一定有该份样。grab 后未得实物落位证据不能沿用旧槽，抓取消息名为 grasp。reader 扫描若 slot 为空，只给出所处容器。柜、台面实物帧可以补传早于收到时刻的记录。
analyzer 的 slot_readback、started、result 分别表示槽位识别、开始和结果读回，给出相同槽位关联的时刻。设备槽位读口与人工扫码是独立证据，scan_correction 指明某读口在指定时刻存在身份争议。assays 的 consumes 为真时从开始实测消耗这一份；issued 表示现场曾经发出对应结果。

## 读取与回放

使用 Python 3.11 或更新版本，依赖均为标准库。在仓库根目录执行 `python -m unittest -v` 检查资料引用、两段读取及设备回环重连。执行 `python wire.py inspect` 查看当前输入涉及的设备和消息数。`python wire.py serve` 在 127.0.0.1:9040 提供本机回放，可用 --port 改端口和 --capture 指定外发消息记录。回放入口用 --trace 指定另一份兼容的班次文件，参数放在动作名之前。

每行 UTF-8 JSON 含 offset、peer、kind、body。offset 自 0 起连续递增，表示回放接收顺序。设备正文保留自己的观测时刻、动作号或参考读点，可能晚到或重传。行偏移可用于重新接续读取。

回放端接受逐行 JSON 请求。`read` 的请求字段是 op、from、limit，回复中的 events 是对应的连续消息片段。读取超出已有范围时返回空数组。`write` 的请求带 message，其内有 peer 和 body。工具将外发信封原样记到捕获文件，返回 recorded。这个回执来自本地记录器，设备的接收、读回及动作来自各自的设备消息。每次连接可执行多条请求。
