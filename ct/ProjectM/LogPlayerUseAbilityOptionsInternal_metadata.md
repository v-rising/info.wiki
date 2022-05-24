Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseAbilityOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_PlayerHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_AbilityId
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_AbilityDurationMs
		Type: System.UInt32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: m_AbilityCooldownMs
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_PlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCA7D0
		Ram Offset 0x181dcb9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_AbilityId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: set_AbilityDurationMs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC630
		Ram Offset 0x180dcd830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: set_AbilityCooldownMs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7D90
		Ram Offset 0x182ef8f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseAbilityOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7CF0
		Ram Offset 0x182ef8ef0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7C90
		Ram Offset 0x182ef8e90
		Virtual Method Slot: 5
