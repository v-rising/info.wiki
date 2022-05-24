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
		File Offset 0x029550B0
		Ram Offset 0x1829562b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029550F0
		Ram Offset 0x1829562f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029551C0
		Ram Offset 0x1829563c0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02955220
		Ram Offset 0x182956420
		Virtual Method Slot: 13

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
