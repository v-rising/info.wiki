Type: ProjectM.Network.SetupNetworkIdSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.SetupNetworkIdSystem/<>c__DisplayClass12_0
		ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SetupNetworkIdQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: IdGenerations
		Type: Unity.Collections.NativeList`1<System.Byte>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: FreeIds
		Type: Unity.Collections.NativeQueue`1<System.Int32>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>GrowUserEntityNetworkState_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>GrowUserEntityNetworkState_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Method: get_NumOfFreeIds:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02135590
		Ram Offset 0x182136790
		Virtual Method Slot: 65535

	Method: get_MaxIds:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02135550
		Ram Offset 0x182136750
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02133190
		Ram Offset 0x182134390
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021334C0
		Ram Offset 0x1821346c0
		Virtual Method Slot: 9

	Method: ReturnNetworkId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02134B60
		Ram Offset 0x182135d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 3:
			Name: networkIdMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
		Parameter 4:
			Name: idGenerations
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 5:
			Name: freeIds
			Type: Unity.Collections.NativeQueue`1<System.Int32>
			Default Value: 
		Parameter 6:
			Name: forceRemoveEvenIfNotMatchingEntity
			Type: System.Boolean
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021345E0
		Ram Offset 0x1821357e0
		Virtual Method Slot: 13

	Method: GrowUserEntityNetworkState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02132D80
		Ram Offset 0x182133f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: oldCount
			Type: System.Int32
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
		File Offset 0x02132F50
		Ram Offset 0x182134150
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForGrowUserEntityNetworkState_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x021353F0
		Ram Offset 0x1821365f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0_RunWithoutJobSystem_00002B95$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02132F00
		Ram Offset 0x182134100
		Virtual Method Slot: 65535
