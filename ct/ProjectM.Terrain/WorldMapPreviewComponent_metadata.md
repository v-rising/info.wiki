Type: ProjectM.Terrain.WorldMapPreviewComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: _PlaneMesh
		Type: UnityEngine.Mesh
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PlaneMaterial
		Type: UnityEngine.Material
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PlaneRenderer
		Type: UnityEngine.MeshRenderer
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PlaneMeshFilter
		Type: UnityEngine.MeshFilter
		Offset in Defining Type: 0x30
		Has Default: False

	Method: UpdateEditorMaterialAndBindMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B28D80
		Ram Offset 0x182b29f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zone
			Type: ProjectM.Terrain.WorldZoneAuthoring
			Default Value: 
	Method: CreatePlaneMesh:
		Accessibility: Private
		Return Type: UnityEngine.Mesh
		File Offset 0x02B289F0
		Ram Offset 0x182b29bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldOffset
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: planeWidth
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: planeHeight
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
