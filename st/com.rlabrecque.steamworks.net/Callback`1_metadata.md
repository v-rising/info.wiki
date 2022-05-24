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
		File Offset 0x0114DDC0
		Ram Offset 0x18114e9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: Steamworks.Callback`1/DispatchDelegate<T>
			Default Value: 
	Method: CreateGameServer:
		Accessibility: Public
		Return Type: Steamworks.Callback`1<T>
		File Offset 0x0114DCF0
		Ram Offset 0x18114e8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: Steamworks.Callback`1/DispatchDelegate<T>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01150290
		Ram Offset 0x181150e90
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
		File Offset 0x0114E690
		Ram Offset 0x18114f290
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0114E1F0
		Ram Offset 0x18114edf0
		Virtual Method Slot: 8

	Method: Register:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0114F800
		Ram Offset 0x181150400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: Steamworks.Callback`1/DispatchDelegate<T>
			Default Value: 
	Method: Unregister:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01150170
		Ram Offset 0x181150d70
		Virtual Method Slot: 65535

	Method: get_IsGameServer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0072EF30
		Ram Offset 0x18072fb30
		Virtual Method Slot: 4

	Method: GetCallbackType:
		Accessibility: Assembly
		Return Type: System.Type
		File Offset 0x0114E7F0
		Ram Offset 0x18114f3f0
		Virtual Method Slot: 5

	Method: OnRunCallback:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0114EA90
		Ram Offset 0x18114f690
		Virtual Method Slot: 6

		Parameter 0:
			Name: pvParam
			Type: System.IntPtr
			Default Value: 
	Method: SetUnregistered:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0114FF80
		Ram Offset 0x181150b80
		Virtual Method Slot: 7
