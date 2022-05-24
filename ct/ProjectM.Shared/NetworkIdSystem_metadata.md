Type: ProjectM.Network.NetworkIdSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _NetworkIdToEntityMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Dependency
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x28
		Has Default: False

	Method: GetNetworkIdMapAndComplete:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
		File Offset 0x0386AEC0
		Ram Offset 0x18386c0c0
		Virtual Method Slot: 65535

	Method: GetNetworkIdMapAsync:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
		File Offset 0x0386AEF0
		Ram Offset 0x18386c0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: ResetDependency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386AFC0
		Ram Offset 0x18386c1c0
		Virtual Method Slot: 65535

	Method: AddDependency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386AE80
		Ram Offset 0x18386c080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0386AF10
		Ram Offset 0x18386c110
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0386AF80
		Ram Offset 0x18386c180
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
