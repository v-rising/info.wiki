Type: ProjectM.Terrain.MapBiomeOverrideComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.Terrain.IWorldMapPolygonBehaviour
		ProjectM.Terrain.IPolygonColorSource

	Field: MapBiome
		Type: ProjectM.MapBiome
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Color
		Type: UnityEngine.Color
		Offset in Defining Type: 0x20
		Has Default: False

	Method: GetPolygonDisplayColor:
		Accessibility: Public
		Return Type: UnityEngine.Color
		File Offset 0x00EA9F70
		Ram Offset 0x180eaab70
		Virtual Method Slot: 4

	Method: get_ColorPriority:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CA8F0
		Ram Offset 0x1800cb4f0
		Virtual Method Slot: 5

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01106A90
		Ram Offset 0x181107690
		Virtual Method Slot: 65535
