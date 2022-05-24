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
		File Offset 0x027DE130
		Ram Offset 0x1827df330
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
		File Offset 0x027DE070
		Ram Offset 0x1827df270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.UISoundType
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027DE1C0
		Ram Offset 0x1827df3c0
		Virtual Method Slot: 65535
