Type: ProjectM.StunDebug.ModelDrawer:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.StunDebug.ModelDrawer/ModelEnum
		ProjectM.StunDebug.ModelDrawer/ModelData

	Static Field: CAMERA_EVENT
		Type: UnityEngine.Rendering.CameraEvent
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 11

	Field: _ModelsToDraw
		Type: System.Collections.Generic.List`1<ProjectM.StunDebug.ModelDrawer/ModelData>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _CommandBuffer
		Type: UnityEngine.Rendering.CommandBuffer
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Block
		Type: UnityEngine.MaterialPropertyBlock
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Cameras
		Type: System.Collections.Generic.List`1<UnityEngine.Camera>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: CleanUp:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBB840
		Ram Offset 0x180dbc440
		Virtual Method Slot: 65535

	Method: Draw:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBC340
		Ram Offset 0x180dbcf40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: camera
			Type: UnityEngine.Camera
			Default Value: 
	Method: DrawSphere:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBC0A0
		Ram Offset 0x180dbcca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: DrawWireSphere:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBC1F0
		Ram Offset 0x180dbcdf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: DrawCube:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBBA10
		Ram Offset 0x180dbc610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: scale
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: DrawModels:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DBBB10
		Ram Offset 0x180dbc710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: drawData
			Type: System.Collections.Generic.List`1<ProjectM.StunDebug.ModelDrawer/ModelData>
			Default Value: 
		Parameter 1:
			Name: camera
			Type: UnityEngine.Camera
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBC350
		Ram Offset 0x180dbcf50
		Virtual Method Slot: 65535
