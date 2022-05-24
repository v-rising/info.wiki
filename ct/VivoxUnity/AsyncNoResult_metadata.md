Type: VivoxUnity.AsyncNoResult:
	Base Class: 
		System.Object

	Interfaces:
		System.IAsyncResult
		System.IDisposable

	Field: _waitHandle
		Type: System.Threading.EventWaitHandle
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _exception
		Type: System.Exception
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <Callback>k__BackingField
		Type: System.AsyncCallback
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <AsyncState>k__BackingField
		Type: System.Object
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <CompletedSynchronously>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <IsCompleted>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x31
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034833B0
		Ram Offset 0x1834845b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: get_Callback:
		Accessibility: Public
		Return Type: System.AsyncCallback
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_Callback:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.AsyncCallback
			Default Value: 
	Method: get_AsyncState:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 6

	Method: get_AsyncWaitHandle:
		Accessibility: Public
		Return Type: System.Threading.WaitHandle
		File Offset 0x034833F0
		Ram Offset 0x1834845f0
		Virtual Method Slot: 5

	Method: CheckForError:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034831A0
		Ram Offset 0x1834843a0
		Virtual Method Slot: 65535

	Method: get_CompletedSynchronously:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D40310
		Ram Offset 0x180d41510
		Virtual Method Slot: 7

	Method: set_CompletedSynchronously:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC610
		Ram Offset 0x180dcd810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsCompleted:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DF27B0
		Ram Offset 0x180df39b0
		Virtual Method Slot: 4

	Method: set_IsCompleted:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0A1D0
		Ram Offset 0x181e0b3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: SetComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03483200
		Ram Offset 0x183484400
		Virtual Method Slot: 65535

	Method: SetComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03483340
		Ram Offset 0x183484540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: exception
			Type: System.Exception
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034831E0
		Ram Offset 0x1834843e0
		Virtual Method Slot: 8
