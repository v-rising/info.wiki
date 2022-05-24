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
		File Offset 0x02B5BEF0
		Ram Offset 0x182b5d0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: Steamworks.CallResult`1/APIDispatchDelegate<T>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B5CB50
		Ram Offset 0x182b5dd50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: Steamworks.CallResult`1/APIDispatchDelegate<T>
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02B5C140
		Ram Offset 0x182b5d340
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B5BFC0
		Ram Offset 0x182b5d1c0
		Virtual Method Slot: 6

	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B5C920
		Ram Offset 0x182b5db20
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
		File Offset 0x02B5C1C0
		Ram Offset 0x182b5d3c0
		Virtual Method Slot: 65535

	Method: Cancel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B5BE60
		Ram Offset 0x182b5d060
		Virtual Method Slot: 65535

	Method: OnRunCallResult:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02B5C4A0
		Ram Offset 0x182b5d6a0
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
		File Offset 0x02B5C710
		Ram Offset 0x182b5d910
		Virtual Method Slot: 5
