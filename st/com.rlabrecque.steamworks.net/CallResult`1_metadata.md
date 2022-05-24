Type: Steamworks.CallResult`1:
	Base Class: 
		Steamworks.CallResult

	Interfaces:
		System.IDisposable

	Nested Types:
		Steamworks.CallResult`1/APIDispatchDelegate

	Field: m_Func
		Type: Steamworks.CallResult`1/APIDispatchDelegate<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_hAPICall
		Type: Steamworks.SteamAPICall_t
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_bDisposed
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: Steamworks.CallResult`1<T>
		File Offset 0x0114AE60
		Ram Offset 0x18114ba60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: Steamworks.CallResult`1/APIDispatchDelegate<T>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0114BAC0
		Ram Offset 0x18114c6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: Steamworks.CallResult`1/APIDispatchDelegate<T>
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0114B0B0
		Ram Offset 0x18114bcb0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0114AF30
		Ram Offset 0x18114bb30
		Virtual Method Slot: 6

	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0114B890
		Ram Offset 0x18114c490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hAPICall
			Type: Steamworks.SteamAPICall_t
			Default Value: 
		Parameter 1:
			Name: func
			Type: Steamworks.CallResult`1/APIDispatchDelegate<T>
			Default Value: 
	Method: IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0114B130
		Ram Offset 0x18114bd30
		Virtual Method Slot: 65535

	Method: Cancel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0114ADD0
		Ram Offset 0x18114b9d0
		Virtual Method Slot: 65535

	Method: OnRunCallResult:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0114B410
		Ram Offset 0x18114c010
		Virtual Method Slot: 4

		Parameter 0:
			Name: pvParam
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: bFailed
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: hSteamAPICall_
			Type: System.UInt64
			Default Value: 
	Method: SetUnregistered:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0114B680
		Ram Offset 0x18114c280
		Virtual Method Slot: 5
