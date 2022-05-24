Type: VivoxUnity.AsyncResult`1:
	Base Class: 
		System.Object

	Interfaces:
		System.IAsyncResult
		System.IDisposable

	Field: _waitHandle
		Type: System.Threading.EventWaitHandle
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _exception
		Type: System.Exception
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _result
		Type: T
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <Callback>k__BackingField
		Type: System.AsyncCallback
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <AsyncState>k__BackingField
		Type: System.Object
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <CompletedSynchronously>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <IsCompleted>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C2A190
		Ram Offset 0x182c2ad90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: get_Result:
		Accessibility: Public
		Return Type: T
		File Offset 0x02C2A280
		Ram Offset 0x182c2ae80
		Virtual Method Slot: 65535

	Method: set_Result:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: get_Callback:
		Accessibility: Public
		Return Type: System.AsyncCallback
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_Callback:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879270
		Ram Offset 0x180879e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.AsyncCallback
			Default Value: 
	Method: get_AsyncState:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 6

	Method: set_AsyncState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879920
		Ram Offset 0x18087a520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: get_AsyncWaitHandle:
		Accessibility: Public
		Return Type: System.Threading.WaitHandle
		File Offset 0x02C2A200
		Ram Offset 0x182c2ae00
		Virtual Method Slot: 5

	Method: get_CompletedSynchronously:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x008BCF30
		Ram Offset 0x1808bdb30
		Virtual Method Slot: 7

	Method: set_CompletedSynchronously:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008BCF60
		Ram Offset 0x1808bdb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsCompleted:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x008BCF40
		Ram Offset 0x1808bdb40
		Virtual Method Slot: 4

	Method: set_IsCompleted:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x008BCF70
		Ram Offset 0x1808bdb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: SetComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C29EA0
		Ram Offset 0x182c2aaa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: T
			Default Value: 
	Method: SetComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C29D20
		Ram Offset 0x182c2a920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: exception
			Type: System.Exception
			Default Value: 
	Method: SetCompletedSynchronously:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C2A030
		Ram Offset 0x182c2ac30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: T
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01961DB0
		Ram Offset 0x1819629b0
		Virtual Method Slot: 8
