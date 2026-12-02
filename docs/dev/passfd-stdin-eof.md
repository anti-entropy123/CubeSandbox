# Passfd stdin EOF

Passfd stdin carries a containerd FIFO through the host Shim and VMM to a guest process. Closing the guest copy task at CloseIO can truncate bytes already in flight. Closing a temporary FIFO writer during setup can also send HUP before the real writer connects.

The Shim holds a FIFO writer until CloseIO. It drops that writer before asking the agent to drain. If CloseIO reaches the Shim before Start, the Shim drops the writer and sends the guest request after the exec is created. The VMM handles readable HUP through its normal credit and data path, emitting shutdown after a zero-byte read. Cleanup can still cancel the guest copy if the process exits or is removed.

Interactive clients must submit CloseIO when input ends. An EOF that a client consumes before its CloseIO callback is registered cannot be replayed by the Shim.

The CloseStdin request carries a drain flag because agents and Shims can be deployed independently. An older Shim omits the flag and retains immediate close behavior with a newer agent. An older agent ignores the flag. PTYs retain their existing teardown. Revisit the flag if the host transport changes how it forwards EOF, and preserve FIFO ordering, cancellation, and mixed-version behavior.
