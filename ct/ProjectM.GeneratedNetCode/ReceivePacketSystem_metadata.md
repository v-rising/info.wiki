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
		File Offset 0x036935B0
		Ram Offset 0x1836947b0
		Virtual Method Slot: 65535

	Method: GetNetworkIndexToNetworkId:
		Accessibility: Assembly
		Return Type: Unity.Collections.NativeHashMap`2<System.Int32, ProjectM.Network.NetworkId>
		File Offset 0x02BC8610
		Ram Offset 0x182bc9810
		Virtual Method Slot: 65535

	Method: ReadEntityHeader:
		Accessibility: Private
		Return Type: ProjectM.Network.ReceivePacketSystem/EntityHeader
		File Offset 0x03693E80
		Ram Offset 0x183695080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: ResetDependency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03693FD0
		Ram Offset 0x1836951d0
		Virtual Method Slot: 65535

	Method: AddDependency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03692DD0
		Ram Offset 0x183693fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03693690
		Ram Offset 0x183694890
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03693A20
		Ram Offset 0x183694c20
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03693AD0
		Ram Offset 0x183694cd0
		Virtual Method Slot: 13

	Method: CreateEntities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03692E20
		Ram Offset 0x183694020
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
		File Offset 0x03693220
		Ram Offset 0x183694420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkedIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: SetupJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03694000
		Ram Offset 0x183695200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: receivePacketJob
			Type: ProjectM.Network.ReceivePacketSystem/ReceivePacketJob/JobParams
			Default Value: 
	Method: ConvertPrefabsOnDemand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: SpawnNewEntities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03694860
		Ram Offset 0x183695a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x036935E0
		Ram Offset 0x1836947e0
		Virtual Method Slot: 4
