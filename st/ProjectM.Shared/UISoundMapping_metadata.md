Type: ProjectM.UISoundMapping:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Nested Types:
		ProjectM.UISoundMapping/UISound

	Field: Sounds
		Type: ProjectM.UISoundMapping/UISound[]
		Offset in Defining Type: 0x18
		Has Default: False

	Method: TryGetFmodEvent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FE19A0
		Ram Offset 0x180fe25a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.UISoundType
			Default Value: 
		Parameter 1:
			Name: fmodEvent
			Type: Stunlock.Fmod.FmodEvent
			Default Value: 
	Method: GetFmodEvent:
		Accessibility: Public
		Return Type: Stunlock.Fmod.FmodEvent
		File Offset 0x00FE18E0
		Ram Offset 0x180fe24e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.UISoundType
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE1A30
		Ram Offset 0x180fe2630
		Virtual Method Slot: 65535
