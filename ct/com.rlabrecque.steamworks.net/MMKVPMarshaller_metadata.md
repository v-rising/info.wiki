Type: Steamworks.MMKVPMarshaller:
	Base Class: 
		System.Object

	Interfaces:

	Field: m_pNativeArray
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_pArrayEntries
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F10080
		Ram Offset 0x184f11280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filters
			Type: Steamworks.MatchMakingKeyValuePair_t[]
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F0FF80
		Ram Offset 0x184f11180
		Virtual Method Slot: 1

	Method: op_Implicit:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x011C8DF0
		Ram Offset 0x1811c9ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: that
			Type: Steamworks.MMKVPMarshaller
			Default Value: 