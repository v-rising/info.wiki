Type: MessagePump:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _instance
		Type: MessagePump
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MainLoopRun
		Type: RunLoop
		Offset in Defining Type: 0x10
		Has Default: False

	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535

	Method: add_MainLoopRun:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01971590
		Ram Offset 0x181972190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: RunLoop
			Default Value: 
	Method: remove_MainLoopRun:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019716B0
		Ram Offset 0x1819722b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: RunLoop
			Default Value: 
	Method: get_Instance:
		Accessibility: Public
		Return Type: MessagePump
		File Offset 0x01971630
		Ram Offset 0x181972230
		Virtual Method Slot: 65535

	Method: RunUntil:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01971530
		Ram Offset 0x181972130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: done
			Type: LoopDone
			Default Value: 
	Method: RunOnce:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01971260
		Ram Offset 0x181971e60
		Virtual Method Slot: 65535

	Method: IsDone:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x019711C0
		Ram Offset 0x181971dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.Threading.WaitHandle
			Default Value: 
		Parameter 1:
			Name: until
			Type: System.DateTime
			Default Value: 