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
		File Offset 0x01D2FE00
		Ram Offset 0x181d30a00
		Virtual Method Slot: 65535

	Method: GetNetworkIdMapAsync:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
		File Offset 0x01D2FE30
		Ram Offset 0x181d30a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: ResetDependency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2FF00
		Ram Offset 0x181d30b00
		Virtual Method Slot: 65535

	Method: AddDependency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2FDC0
		Ram Offset 0x181d309c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01D2FE50
		Ram Offset 0x181d30a50
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01D2FEC0
		Ram Offset 0x181d30ac0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
