Type: ProjectM.Terrain.MapOceanComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.Terrain.IWorldMapPolygonBehaviour
		ProjectM.Terrain.IPolygonColorSource

	Field: OceanColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x18
		Has Default: False

	Field: EditorDisplayColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x28
		Has Default: False

	Method: GetPolygonDisplayColor:
		Accessibility: Public
		Return Type: UnityEngine.Color
		File Offset 0x00EAA020
		Ram Offset 0x180eab220
		Virtual Method Slot: 4

	Method: get_ColorPriority:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CC6090
		Ram Offset 0x180cc7290
		Virtual Method Slot: 5

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A1A650
		Ram Offset 0x182a1b850
		Virtual Method Slot: 65535
