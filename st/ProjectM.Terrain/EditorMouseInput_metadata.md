Type: ProjectM.Terrain.EditorMouseInput:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: CameraMouseRay
		Type: System.Nullable`1<UnityEngine.Ray>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MousePosition
		Type: UnityEngine.Vector2
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: LastMousePosition
		Type: System.Nullable`1<UnityEngine.Vector2>
		Offset in Defining Type: 0x24
		Has Default: False

	Field: PressedThisFrame
		Type: ProjectM.Terrain.MouseButtons
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ReleasedThisFrame
		Type: ProjectM.Terrain.MouseButtons
		Offset in Defining Type: 0x34
		Has Default: False

	Field: CurrentPressed
		Type: ProjectM.Terrain.MouseButtons
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MouseWithinSceneView
		Type: System.Boolean
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: IsPressed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0180FC20
		Ram Offset 0x181810820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: button
			Type: ProjectM.Terrain.MouseButtons
			Default Value: 
	Method: WasPressedThisFrame:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0180FC30
		Ram Offset 0x181810830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: button
			Type: ProjectM.Terrain.MouseButtons
			Default Value: 
	Method: WasReleasedThisFrame:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0180FC40
		Ram Offset 0x181810840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: button
			Type: ProjectM.Terrain.MouseButtons
			Default Value: 