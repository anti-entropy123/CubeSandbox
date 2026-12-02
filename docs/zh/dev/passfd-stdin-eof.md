# Passfd stdin 的 EOF

Passfd stdin 将 containerd FIFO 中的数据经宿主机 Shim 和 VMM 转发给 Guest 进程。CloseIO 若立即取消 Guest 的复制任务，可能截断仍在传输的数据。建连时提前关闭临时 FIFO 写端，也会在真实写端接入前触发 HUP。

Shim 持有 FIFO 写端直到收到 CloseIO，先放开写端，再请求 Agent 完成排空。如果 CloseIO 早于 Start 到达，Shim 在创建 exec 后释放写端并补发请求。VMM 沿现有的 credit 和数据处理路径处理可读状态下的 HUP，读到零字节后才发送 shutdown。进程退出或删除时，清理逻辑仍可取消复制任务。

交互客户端应在输入结束时发送 CloseIO。如果客户端在注册关闭回调前已消费 EOF，Shim 无法补发未收到的请求。

Agent 和 Shim 可独立部署，因此 CloseStdin 请求通过标志显式启用排空。旧 Shim 省略该标志时，新 Agent 仍立即关闭。旧 Agent 忽略该标志。PTY 保持原有的关闭行为。修改宿主机转发 EOF 的方式时，应重新评估该标志，并保留 FIFO 排空顺序、清理时取消和混版本行为。
