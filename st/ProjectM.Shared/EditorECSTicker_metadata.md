Type: ProjectM.Terrain.Editor.EditorECSTicker:
	Base Class: 
		System.Object

	Interfaces:

	Field: _EnableConstantTicking
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: DirtyTarget
		Type: UnityEngine.Object
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F00D90
		Ram Offset 0x181f01990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dirtyTarget
			Type: UnityEngine.Object
			Default Value: 
	Method: Enable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: Disable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: SetEnabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enabled
			Type: System.Boolean
			Default Value: 