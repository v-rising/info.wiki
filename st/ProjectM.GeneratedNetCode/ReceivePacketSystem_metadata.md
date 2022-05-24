Type: ProjectM.Network.ReceivePacketSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.ReceivePacketSystem/ReceivePacketJob
		ProjectM.Network.ReceivePacketSystem/EntityToSpawn
		ProjectM.Network.ReceivePacketSystem/EntityToDestroy
		ProjectM.Network.ReceivePacketSystem/EntityHeader
		ProjectM.Network.ReceivePacketSystem/CreateEntitiesJob

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CopySnapshotsToEntitiesSystem
		Type: ProjectM.Network.CopySnapshotsToEntitiesSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CreateEntitiesQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ReceivePacketQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _WeakRefTracker
		Type: ProjectM.Network.WeakRefTracker
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _NetworkIndexToNetworkId
		Type: Unity.Collections.NativeHashMap`2<System.Int32,ProjectM.Network.NetworkId>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _EntitiesToSpawn
		Type: Unity.Collections.NativeList`1<ProjectM.Network.ReceivePacketSystem/EntityToSpawn>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _EntitiesToDestroy
		Type: Unity.Collections.NativeList`1<ProjectM.Network.ReceivePacketSystem/EntityToDestroy>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _Dependency
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _SingletonEntityQuery_ClientNetworkState_5
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Method: GetWeakRefTracker:
		Accessibility: Assembly
		Return Type: ProjectM.Network.WeakRefTracker
		File Offset 0x01B9F650
		Ram Offset 0x181ba0250
		Virtual Method Slot: 65535

	Method: GetNetworkIndexToNetworkId:
		Accessibility: Assembly
		Return Type: Unity.Collections.NativeHashMap`2<System.Int32, ProjectM.Network.NetworkId>
		File Offset 0x011FECC0
		Ram Offset 0x1811ff8c0
		Virtual Method Slot: 65535

	Method: ReadEntityHeader:
		Accessibility: Private
		Return Type: ProjectM.Network.ReceivePacketSystem/EntityHeader
		File Offset 0x01B9FF20
		Ram Offset 0x181ba0b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: ResetDependency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BA0070
		Ram Offset 0x181ba0c70
		Virtual Method Slot: 65535

	Method: AddDependency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01B9EE70
		Ram Offset 0x181b9fa70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01B9F730
		Ram Offset 0x181ba0330
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01B9FAC0
		Ram Offset 0x181ba06c0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01B9FB70
		Ram Offset 0x181ba0770
		Virtual Method Slot: 13

	Method: CreateEntities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01B9EEC0
		Ram Offset 0x181b9fac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentFrame
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: networkEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: DestroyEntities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01B9F2C0
		Ram Offset 0x181b9fec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkedIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: SetupJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BA00A0
		Ram Offset 0x181ba0ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: receivePacketJob
			Type: ProjectM.Network.ReceivePacketSystem/ReceivePacketJob/JobParams
			Default Value: 
	Method: ConvertPrefabsOnDemand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: SpawnNewEntities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BA0900
		Ram Offset 0x181ba1500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01B9F680
		Ram Offset 0x181ba0280
		Virtual Method Slot: 4
