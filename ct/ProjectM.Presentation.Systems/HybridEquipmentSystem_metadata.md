Type: ProjectM.Hybrid.HybridEquipmentSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Hybrid.HybridEquipmentSystem/AttachmentChange
		ProjectM.Hybrid.HybridEquipmentSystem/HeadgearToggleChangeType
		ProjectM.Hybrid.HybridEquipmentSystem/HeadgearToggleChange
		ProjectM.Hybrid.HybridEquipmentSystem/<>c__DisplayClass10_0
		ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SingletonEntityQuery_LocalCharacter_2
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D5AA50
		Ram Offset 0x182d5bc50
		Virtual Method Slot: 5

	Method: GetHeadgearEquippedPrefabGuid:
		Accessibility: Private
		Return Type: ProjectM.PrefabGUID
		File Offset 0x02D5A3A0
		Ram Offset 0x182d5b5a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkedEquipmentEntity
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 1:
			Name: getDurability
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Shared.Durability>
			Default Value: 
		Parameter 2:
			Name: getPrefabGUID
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID>
			Default Value: 
		Parameter 3:
			Name: equipmentEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetEquippedPrefabGuid:
		Accessibility: Private
		Return Type: ProjectM.PrefabGUID
		File Offset 0x02D5A2B0
		Ram Offset 0x182d5b4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkedEquipmentEntity
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 1:
			Name: getDurability
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Shared.Durability>
			Default Value: 
		Parameter 2:
			Name: getPrefabGUID
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID>
			Default Value: 
	Method: CheckEquipment:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D5A0A0
		Ram Offset 0x182d5b2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: slotEntity
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 2:
			Name: currentSlotId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: getDurability
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Shared.Durability>
			Default Value: 
		Parameter 4:
			Name: getPrefabGUID
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID>
			Default Value: 
		Parameter 5:
			Name: attachmentChanges
			Type: Unity.Collections.NativeList`1<ProjectM.Hybrid.HybridEquipmentSystem/AttachmentChange>
			Default Value: 
		Parameter 6:
			Name: defaultEquipmentPrefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: CheckEquipmentHead:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D59D10
		Ram Offset 0x182d5af10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: slotEntity
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 2:
			Name: currentSlotId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: getDurability
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Shared.Durability>
			Default Value: 
		Parameter 4:
			Name: getPrefabGUID
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID>
			Default Value: 
		Parameter 5:
			Name: attachmentChanges
			Type: Unity.Collections.NativeList`1<ProjectM.Hybrid.HybridEquipmentSystem/AttachmentChange>
			Default Value: 
		Parameter 6:
			Name: headgearToggleChanges
			Type: Unity.Collections.NativeList`1<ProjectM.Hybrid.HybridEquipmentSystem/HeadgearToggleChange>
			Default Value: 
		Parameter 7:
			Name: hybridModelGameplayEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 8:
			Name: getHeadgearToggleData
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.HeadgearToggleData>
			Default Value: 
	Method: CheckCustomization:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D59C20
		Ram Offset 0x182d5ae20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: category
			Type: ProjectM.CustomizationCategoryEnum
			Default Value: 
		Parameter 2:
			Name: newIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: currentIndex
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: attachmentChanges
			Type: Unity.Collections.NativeList`1<ProjectM.Hybrid.HybridEquipmentSystem/AttachmentChange>
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D5AAB0
		Ram Offset 0x182d5bcb0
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
		File Offset 0x02D5A540
		Ram Offset 0x182d5b740
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D5BEA0
		Ram Offset 0x182d5d0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D5C070
		Ram Offset 0x182d5d270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000002E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D5A4A0
		Ram Offset 0x182d5b6a0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000037$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D5A4F0
		Ram Offset 0x182d5b6f0
		Virtual Method Slot: 65535
