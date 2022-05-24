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
		File Offset 0x02003FD0
		Ram Offset 0x182004bd0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02004160
		Ram Offset 0x182004d60
		Virtual Method Slot: 13

	Method: UpdateIt:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02004380
		Ram Offset 0x182004f80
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
		File Offset 0x02003B90
		Ram Offset 0x182004790
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
