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
		File Offset 0x044486C0
		Ram Offset 0x1844498c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: get_Result:
		Accessibility: Public
		Return Type: T
		File Offset 0x044487B0
		Ram Offset 0x1844499b0
		Virtual Method Slot: 65535

	Method: set_Result:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: get_Callback:
		Accessibility: Public
		Return Type: System.AsyncCallback
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_Callback:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.AsyncCallback
			Default Value: 
	Method: get_AsyncState:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 6

	Method: set_AsyncState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: get_AsyncWaitHandle:
		Accessibility: Public
		Return Type: System.Threading.WaitHandle
		File Offset 0x04448730
		Ram Offset 0x184449930
		Virtual Method Slot: 5

	Method: get_CompletedSynchronously:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D7FCD0
		Ram Offset 0x180d80ed0
		Virtual Method Slot: 7

	Method: set_CompletedSynchronously:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E60D30
		Ram Offset 0x180e61f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsCompleted:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00E61270
		Ram Offset 0x180e62470
		Virtual Method Slot: 4

	Method: set_IsCompleted:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01147970
		Ram Offset 0x181148b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: SetComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x044483D0
		Ram Offset 0x1844495d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: T
			Default Value: 
	Method: SetComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04448250
		Ram Offset 0x184449450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: exception
			Type: System.Exception
			Default Value: 
	Method: SetCompletedSynchronously:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04448560
		Ram Offset 0x184449760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: T
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034831E0
		Ram Offset 0x1834843e0
		Virtual Method Slot: 8
