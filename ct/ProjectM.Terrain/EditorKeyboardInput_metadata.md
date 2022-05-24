Type: ProjectM.Terrain.EditorKeyboardInput:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Nested Types:
		ProjectM.Terrain.EditorKeyboardInput/<AllPressedKeys>e__FixedBuffer
		ProjectM.Terrain.EditorKeyboardInput/<AllNewPressedKeys>e__FixedBuffer
		ProjectM.Terrain.EditorKeyboardInput/<AllNewReleasedKeys>e__FixedBuffer

	Static Field: KeyCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 510

	Field: AllPressedKeys
		Type: ProjectM.Terrain.EditorKeyboardInput/<AllPressedKeys>e__FixedBuffer
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AllNewPressedKeys
		Type: ProjectM.Terrain.EditorKeyboardInput/<AllNewPressedKeys>e__FixedBuffer
		Offset in Defining Type: 0x1FE
		Has Default: False

	Field: AllNewReleasedKeys
		Type: ProjectM.Terrain.EditorKeyboardInput/<AllNewReleasedKeys>e__FixedBuffer
		Offset in Defining Type: 0x3FC
		Has Default: False

	Method: WasPressedThisFrame:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032DEA30
		Ram Offset 0x1832dfc30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyCode
			Type: UnityEngine.KeyCode
			Default Value: 
	Method: WasReleasedThisFrame:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032DEA70
		Ram Offset 0x1832dfc70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyCode
			Type: UnityEngine.KeyCode
			Default Value: 
	Method: IsPressed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032DEA00
		Ram Offset 0x1832dfc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyCode
			Type: UnityEngine.KeyCode
			Default Value: 
	Method: AssertKeyCode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x032DE930
		Ram Offset 0x1832dfb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyCode
			Type: UnityEngine.KeyCode
			Default Value: 