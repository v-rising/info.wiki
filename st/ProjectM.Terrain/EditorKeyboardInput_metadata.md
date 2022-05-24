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
		File Offset 0x0180FBA0
		Ram Offset 0x1818107a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyCode
			Type: UnityEngine.KeyCode
			Default Value: 
	Method: WasReleasedThisFrame:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0180FBE0
		Ram Offset 0x1818107e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyCode
			Type: UnityEngine.KeyCode
			Default Value: 
	Method: IsPressed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0180FB70
		Ram Offset 0x181810770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyCode
			Type: UnityEngine.KeyCode
			Default Value: 
	Method: AssertKeyCode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0180FAA0
		Ram Offset 0x1818106a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyCode
			Type: UnityEngine.KeyCode
			Default Value: 