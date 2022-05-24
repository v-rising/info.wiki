Type: ProjectM.Hybrid.HybridModelBoneSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: BoneRequests
		Type: Unity.Collections.NativeList`1<ProjectM.Hybrid.BoneRequest>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BoneResults
		Type: Unity.Collections.NativeList`1<Unity.Transforms.LocalToWorld>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Dependency
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _HybridModelSystem
		Type: ProjectM.Hybrid.HybridModelSystem
		Offset in Defining Type: 0x48
		Has Default: False

	Method: AddDependency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018E8420
		Ram Offset 0x1818e9020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04AC58F0
		Ram Offset 0x184ac64f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04AC59C0
		Ram Offset 0x184ac65c0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04AC5A20
		Ram Offset 0x184ac6620
		Virtual Method Slot: 13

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
