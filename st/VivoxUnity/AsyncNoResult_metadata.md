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
		File Offset 0x01961F80
		Ram Offset 0x181962b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: get_Callback:
		Accessibility: Public
		Return Type: System.AsyncCallback
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_Callback:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.AsyncCallback
			Default Value: 
	Method: get_AsyncState:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 6

	Method: get_AsyncWaitHandle:
		Accessibility: Public
		Return Type: System.Threading.WaitHandle
		File Offset 0x01961FC0
		Ram Offset 0x181962bc0
		Virtual Method Slot: 5

	Method: CheckForError:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01961D70
		Ram Offset 0x181962970
		Virtual Method Slot: 65535

	Method: get_CompletedSynchronously:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DE3E90
		Ram Offset 0x180de4a90
		Virtual Method Slot: 7

	Method: set_CompletedSynchronously:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082DD50
		Ram Offset 0x18082e950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsCompleted:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x011FFD60
		Ram Offset 0x181200960
		Virtual Method Slot: 4

	Method: set_IsCompleted:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0082DD60
		Ram Offset 0x18082e960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: SetComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01961DD0
		Ram Offset 0x1819629d0
		Virtual Method Slot: 65535

	Method: SetComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01961F10
		Ram Offset 0x181962b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: exception
			Type: System.Exception
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01961DB0
		Ram Offset 0x1819629b0
		Virtual Method Slot: 8
