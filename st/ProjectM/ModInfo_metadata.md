Type: Epic.OnlineServices.Mods.ModInfo:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: <Mods>k__BackingField
		Type: Epic.OnlineServices.Mods.ModIdentifier[]
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <Type>k__BackingField
		Type: Epic.OnlineServices.Mods.ModEnumerationType
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_Mods:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Mods.ModIdentifier[]
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_Mods:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Mods.ModIdentifier[]
			Default Value: 
	Method: get_Type:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Mods.ModEnumerationType
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_Type:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Mods.ModEnumerationType
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04CE8E20
		Ram Offset 0x184ce9a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Mods.ModInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE8C70
		Ram Offset 0x184ce9870
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
