Type: StunMetrics.Core.TimerQueue`1:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		StunMetrics.Core.TimerQueue`1/TickDelegate
		StunMetrics.Core.TimerQueue`1/EnqueuedTimer

	Field: _Thread
		Type: System.Threading.Thread
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _LockObject
		Type: System.Object
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _TimerIds
		Type: StunMetrics.Collections.SafeIdCollection_RWLock
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _ActiveTimers
		Type: StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _NextTimer
		Type: StunShared.Optional`1<StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _TimersAreAvailable
		Type: System.Threading.ManualResetEvent
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _DestroyEvent
		Type: System.Threading.ManualResetEvent
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _WaitEvents
		Type: System.Threading.ManualResetEvent[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Tick
		Type: System.Action`1<StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F132F0
		Ram Offset 0x183f144f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: queueCapacity
			Type: System.Int32
			Default Value: 
	Method: TimerThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F12830
		Ram Offset 0x183f13a30
		Virtual Method Slot: 65535

	Method: Tick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F116C0
		Ram Offset 0x183f128c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timer
			Type: StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>
			Default Value: 
	Method: NewTimerAvailable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F110C0
		Ram Offset 0x183f122c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timer
			Type: StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>
			Default Value: 
	Method: FindNextTimer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F10D40
		Ram Offset 0x183f11f40
		Virtual Method Slot: 65535

	Method: SetNextTimer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F115D0
		Ram Offset 0x183f127d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nextTimer
			Type: StunShared.Optional`1<StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>>
			Default Value: 
	Method: FirstOccursBeforeOrAtSecond:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03F11090
		Ram Offset 0x183f12290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: first
			Type: System.DateTime
			Default Value: 
		Parameter 1:
			Name: second
			Type: System.DateTime
			Default Value: 
	Method: Enqueue:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x03F10360
		Ram Offset 0x183f11560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tagData
			Type: T
			Default Value: 
		Parameter 1:
			Name: intervalMS
			Type: System.Double
			Default Value: 
		Parameter 2:
			Name: dueTime
			Type: System.Double
			Default Value: 
		Parameter 3:
			Name: tick
			Type: StunMetrics.Core.TimerQueue`1/TickDelegate<T>
			Default Value: 
	Method: Dequeue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F0FC80
		Ram Offset 0x183f10e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timerId
			Type: StunMetrics.DataId
			Default Value: 
	Method: Destroy:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03F101B0
		Ram Offset 0x183f113b0
		Virtual Method Slot: 65535
