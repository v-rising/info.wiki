Type: ProjectM.ServantCoffinstationActionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ServantCoffinstationActionSystem/<>c__DisplayClass9_0
		ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CurveCollection
		Type: ProjectM.CurveCollectionSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ServantPerkCollectionAccessor
		Type: SingletonAccessor`1<ProjectM.ServantPerkCollectionSingleton>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _EventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02499570
		Ram Offset 0x18249a770
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x024997F0
		Ram Offset 0x18249a9f0
		Virtual Method Slot: 13

	Method: HandleEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02498330
		Ram Offset 0x182499530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: actionEvent
			Type: ProjectM.Network.ServantCoffinActionEvent
			Default Value: 
		Parameter 1:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 2:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: ownerToConvertionTargetMap
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, Unity.Entities.Entity>
			Default Value: 
		Parameter 4:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 5:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
			Default Value: 
		Parameter 6:
			Name: buildingTerritoryDisabled
			Type: System.Boolean
			Default Value: 
		Parameter 7:
			Name: serverTime
			Type: System.Double
			Default Value: 
	Method: Insert:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02498A30
		Ram Offset 0x182499c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: station
			Type: ProjectM.ServantCoffinstation
			Default Value: 
		Parameter 1:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 2:
			Name: targetWorkstation
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 4:
			Name: ownerToConvertionTargetMap
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, Unity.Entities.Entity>
			Default Value: 
	Method: Revive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02499EC0
		Ram Offset 0x18249b0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: station
			Type: ProjectM.ServantCoffinstation
			Default Value: 
		Parameter 1:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 2:
			Name: targetWorkstation
			Type: Unity.Entities.Entity
			Default Value: 
	Method: WakeUp:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0249AF20
		Ram Offset 0x18249c120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: station
			Type: ProjectM.ServantCoffinstation
			Default Value: 
		Parameter 1:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 2:
			Name: targetWorkstation
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: serverTime
			Type: System.Double
			Default Value: 
	Method: Terminate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0249AA20
		Ram Offset 0x18249bc20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: station
			Type: ProjectM.ServantCoffinstation
			Default Value: 
		Parameter 1:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 2:
			Name: targetWorkstation
			Type: Unity.Entities.Entity
			Default Value: 
	Method: FinishConvert:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02498250
		Ram Offset 0x182499450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: station
			Type: ProjectM.ServantCoffinstation
			Default Value: 
		Parameter 1:
			Name: targetWorkstation
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Summon:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0249A850
		Ram Offset 0x18249ba50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: station
			Type: ProjectM.ServantCoffinstation
			Default Value: 
		Parameter 1:
			Name: targetWorkstation
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasFueledCastleHeartConnection:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x024988C0
		Ram Offset 0x182499ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coffinEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SpawnUnit:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x0249A310
		Ram Offset 0x18249b510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stationEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: fromUnit
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: team
			Type: ProjectM.Team
			Default Value: 
		Parameter 5:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 6:
			Name: servantPerkCollectionEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: prefabMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 8:
			Name: mapToStation
			Type: System.Boolean
			Default Value: 
		Parameter 9:
			Name: curveCollection
			Type: ProjectM.CurveCollection
			Default Value: 
		Parameter 10:
			Name: servantPower
			Type: ProjectM.ServantPower
			Default Value: 
		Parameter 11:
			Name: usingServantColors
			Type: System.Boolean
			Default Value: False
		Parameter 12:
			Name: hybridModelSeed
			Type: System.Byte
			Default Value: 0
		Parameter 13:
			Name: playerEyeColorIndex
			Type: System.Byte
			Default Value: 0
		Parameter 14:
			Name: followerTarget
			Type: Unity.Entities.Entity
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
		File Offset 0x02499340
		Ram Offset 0x18249a540
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0249ADC0
		Ram Offset 0x18249bfc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000DCE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024989E0
		Ram Offset 0x182499be0
		Virtual Method Slot: 65535
