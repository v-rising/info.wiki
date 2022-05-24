Type: Steamworks.Callback`1:
	Base Class: 
		Steamworks.Callback

	Interfaces:
		System.IDisposable

	Nested Types:
		Steamworks.Callback`1/DispatchDelegate

	Field: m_Func
		Type: Steamworks.Callback`1/DispatchDelegate<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_bGameServer
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_bIsRegistered
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_bDisposed
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: Steamworks.Callback`1<T>
		File Offset 0x02B5EE50
		Ram Offset 0x182b60050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: Steamworks.Callback`1/DispatchDelegate<T>
			Default Value: 
	Method: CreateGameServer:
		Accessibility: Public
		Return Type: Steamworks.Callback`1<T>
		File Offset 0x02B5ED80
		Ram Offset 0x182b5ff80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: Steamworks.Callback`1/DispatchDelegate<T>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B61320
		Ram Offset 0x182b62520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: Steamworks.Callback`1/DispatchDelegate<T>
			Default Value: 
		Parameter 1:
			Name: bGameServer
			Type: System.Boolean
			Default Value: False
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02B5F720
		Ram Offset 0x182b60920
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B5F280
		Ram Offset 0x182b60480
		Virtual Method Slot: 8

	Method: Register:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B60890
		Ram Offset 0x182b61a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: Steamworks.Callback`1/DispatchDelegate<T>
			Default Value: 
	Method: Unregister:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B61200
		Ram Offset 0x182b62400
		Virtual Method Slot: 65535

	Method: get_IsGameServer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D3B4D0
		Ram Offset 0x180d3c6d0
		Virtual Method Slot: 4

	Method: GetCallbackType:
		Accessibility: Assembly
		Return Type: System.Type
		File Offset 0x02B5F880
		Ram Offset 0x182b60a80
		Virtual Method Slot: 5

	Method: OnRunCallback:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02B5FB20
		Ram Offset 0x182b60d20
		Virtual Method Slot: 6

		Parameter 0:
			Name: pvParam
			Type: System.IntPtr
			Default Value: 
	Method: SetUnregistered:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02B61010
		Ram Offset 0x182b62210
		Virtual Method Slot: 7
