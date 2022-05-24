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
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535

	Method: add_MainLoopRun:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034929C0
		Ram Offset 0x183493bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: RunLoop
			Default Value: 
	Method: remove_MainLoopRun:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03492AE0
		Ram Offset 0x183493ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: RunLoop
			Default Value: 
	Method: get_Instance:
		Accessibility: Public
		Return Type: MessagePump
		File Offset 0x03492A60
		Ram Offset 0x183493c60
		Virtual Method Slot: 65535

	Method: RunUntil:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03492960
		Ram Offset 0x183493b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: done
			Type: LoopDone
			Default Value: 
	Method: RunOnce:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03492690
		Ram Offset 0x183493890
		Virtual Method Slot: 65535

	Method: IsDone:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x034925F0
		Ram Offset 0x1834937f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: handle
			Type: System.Threading.WaitHandle
			Default Value: 
		Parameter 1:
			Name: until
			Type: System.DateTime
			Default Value: 