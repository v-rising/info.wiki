Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_UseWeaponData
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: set_UseWeaponData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF89F0
		Ram Offset 0x182ef9bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponData
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF8940
		Ram Offset 0x182ef9b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF8960
		Ram Offset 0x182ef9b60
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF88E0
		Ram Offset 0x182ef9ae0
		Virtual Method Slot: 5
