Type: ProjectM.DrawColoredGridSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Material
		Type: UnityEngine.Material
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Texture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Mesh
		Type: UnityEngine.Mesh
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B68160
		Ram Offset 0x183b69360
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B682F0
		Ram Offset 0x183b694f0
		Virtual Method Slot: 13

	Method: UpdateIt:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B68510
		Ram Offset 0x183b69710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: colorBuffer
			Type: Unity.Collections.NativeArray`1<UnityEngine.Color32>
			Default Value: 
		Parameter 1:
			Name: showgrid
			Type: ProjectM.DrawGrid
			Default Value: 
	Method: CreateMesh:
		Accessibility: Private
		Return Type: UnityEngine.Mesh
		File Offset 0x03B67D20
		Ram Offset 0x183b68f20
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
