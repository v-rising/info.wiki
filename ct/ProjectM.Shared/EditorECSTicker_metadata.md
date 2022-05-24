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
		File Offset 0x00E7D7B0
		Ram Offset 0x180e7e9b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dirtyTarget
			Type: UnityEngine.Object
			Default Value: 
	Method: Enable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: Disable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: SetEnabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enabled
			Type: System.Boolean
			Default Value: 