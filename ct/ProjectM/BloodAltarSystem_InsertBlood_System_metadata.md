Type: ProjectM.BloodAltarSystem_InsertBlood_System:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _InitializeSystem
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ProgressionDependencySystem
		Type: ProjectM.ProgressionDependencySystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _EventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DF25B0
		Ram Offset 0x181df37b0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DF27D0
		Ram Offset 0x181df39d0
		Virtual Method Slot: 13

	Method: HandleEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DF1DB0
		Ram Offset 0x181df2fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: insertBloodEvent
			Type: ProjectM.Network.TryInsertBloodEvent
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
	Method: UnlockProgression:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DF2AB0
		Ram Offset 0x181df3cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: insertBloodEvent
			Type: ProjectM.Network.TryInsertBloodEvent
			Default Value: 
		Parameter 1:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 2:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 3:
			Name: prefabMapping
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 4:
			Name: targetBloodAltar
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: progressionEntity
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
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
