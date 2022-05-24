Type: ProjectM.UnlockResearchSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ProgressionDependencySystem
		Type: ProjectM.ProgressionDependencySystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _EventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _InitializeSystem
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0478D420
		Ram Offset 0x18478e020
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0478D640
		Ram Offset 0x18478e240
		Virtual Method Slot: 13

	Method: HandleEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0478CA80
		Ram Offset 0x18478d680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unlockResearchEvent
			Type: ProjectM.Network.UnlockResearchEvent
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
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: PlayUnlockedSequence:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0478D920
		Ram Offset 0x18478e520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 2:
			Name: targetResearchStation
			Type: Unity.Entities.Entity
			Default Value: 
	Method: UnlockProgression:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478DBE0
		Ram Offset 0x18478e7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 2:
			Name: progressionJobData
			Type: ProjectM.ProgressionUtility/UpdateUnlockedJobData
			Default Value: 
		Parameter 3:
			Name: researchGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 6:
			Name: prefabMapping
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 7:
			Name: progressionEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 8:
			Name: logOnDuplicate
			Type: System.Boolean
			Default Value: True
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
