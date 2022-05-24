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
		File Offset 0x048DC160
		Ram Offset 0x1848dcd60
		Virtual Method Slot: 65535

	Method: get_MaxIds:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x048DC120
		Ram Offset 0x1848dcd20
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048D9D60
		Ram Offset 0x1848da960
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048DA090
		Ram Offset 0x1848dac90
		Virtual Method Slot: 9

	Method: ReturnNetworkId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048DB730
		Ram Offset 0x1848dc330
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
		File Offset 0x048DB1B0
		Ram Offset 0x1848dbdb0
		Virtual Method Slot: 13

	Method: GrowUserEntityNetworkState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D9950
		Ram Offset 0x1848da550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: oldCount
			Type: System.Int32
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
		File Offset 0x048D9B20
		Ram Offset 0x1848da720
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForGrowUserEntityNetworkState_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x048DBFC0
		Ram Offset 0x1848dcbc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0_RunWithoutJobSystem_00002BCA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D9AD0
		Ram Offset 0x1848da6d0
		Virtual Method Slot: 65535
