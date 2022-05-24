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
		File Offset 0x04E210C0
		Ram Offset 0x184e21cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: queueCapacity
			Type: System.Int32
			Default Value: 
	Method: TimerThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04E20600
		Ram Offset 0x184e21200
		Virtual Method Slot: 65535

	Method: Tick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04E1F490
		Ram Offset 0x184e20090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timer
			Type: StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>
			Default Value: 
	Method: NewTimerAvailable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04E1EE90
		Ram Offset 0x184e1fa90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timer
			Type: StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>
			Default Value: 
	Method: FindNextTimer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04E1EB10
		Ram Offset 0x184e1f710
		Virtual Method Slot: 65535

	Method: SetNextTimer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04E1F3A0
		Ram Offset 0x184e1ffa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nextTimer
			Type: StunShared.Optional`1<StunMetrics.Core.TimerQueue`1/EnqueuedTimer<T>>
			Default Value: 
	Method: FirstOccursBeforeOrAtSecond:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04E1EE60
		Ram Offset 0x184e1fa60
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
		File Offset 0x04E1E130
		Ram Offset 0x184e1ed30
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
		File Offset 0x04E1DA50
		Ram Offset 0x184e1e650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timerId
			Type: StunMetrics.DataId
			Default Value: 
	Method: Destroy:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04E1DF80
		Ram Offset 0x184e1eb80
		Virtual Method Slot: 65535
