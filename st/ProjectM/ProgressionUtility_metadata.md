Type: ProjectM.ProgressionUtility:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.ProgressionUtility/UpdateUnlockedJobData
		ProjectM.ProgressionUtility/ProgressionNotUnlockedReason

	Static Field: Shapeshift_NormalFormGUID
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: SHAPESHIFT_ABILITY_COUNT
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Static Field: EMOTE_ABILITY_COUNT
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Method: UpdateUnlockedBuffers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04827310
		Ram Offset 0x184827f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: progressionEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: unlockedProgressionElements
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement>
			Default Value: 
		Parameter 2:
			Name: jobData
			Type: ProjectM.ProgressionUtility/UpdateUnlockedJobData
			Default Value: 
	Method: UpdateUnlockedBuffers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04827440
		Ram Offset 0x184828040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: progressionEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: unlockedProgressionElements
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement>
			Default Value: 
		Parameter 2:
			Name: userContentFlags
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
		Parameter 3:
			Name: jobData
			Type: ProjectM.ProgressionUtility/UpdateUnlockedJobData
			Default Value: 
	Method: GetUnlockedAbilityCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04825B10
		Ram Offset 0x184826710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: progressionEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasUnlockedShapeshift:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04826750
		Ram Offset 0x184827350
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
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: shapeShift
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: notUnlockedReason
			Type: ProjectM.ProgressionUtility/ProgressionNotUnlockedReason
			Default Value: 
	Method: TryGetProgressionEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x048271C0
		Ram Offset 0x184827dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: progressionEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetProgressionEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04827250
		Ram Offset 0x184827e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: getProgressionMapper
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.ProgressionMapper>
			Default Value: 
		Parameter 2:
			Name: progressionEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetDiscoveredMapZones:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x048270A0
		Ram Offset 0x184827ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: result
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement>
			Default Value: 
	Method: HasDiscoveredMapZone:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04825CB0
		Ram Offset 0x1848268b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: zoneId
			Type: ProjectM.Terrain.MapZoneId
			Default Value: 
	Method: HasDiscoveredMapZone:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04825BC0
		Ram Offset 0x1848267c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zoneId
			Type: ProjectM.Terrain.MapZoneId
			Default Value: 
		Parameter 1:
			Name: discoveredMapZones
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement>
			Default Value: 
	Method: HasUnlockedProgression:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04825EB0
		Ram Offset 0x184826ab0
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
			Name: progressionEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: progression
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: HasUnlockedRecipeForItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04826450
		Ram Offset 0x184827050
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
			Name: progressionEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: item
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: recipeData
			Type: System.Nullable`1<ProjectM.RecipeData>
			Default Value: 
	Method: GetMappedShapeshiftAbilities:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04825490
		Ram Offset 0x184826090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: output
			Type: Unity.Collections.NativeList`1<ProjectM.PrefabGUID>
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: GetMappedShapeshiftAbility:
		Accessibility: Private
		Return Type: ProjectM.PrefabGUID
		File Offset 0x04825960
		Ram Offset 0x184826560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: slot
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
	Method: ClearMappedShapeshiftAbilities:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04824DD0
		Ram Offset 0x1848259d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: GetShapeshiftSettingsKey:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04825A60
		Ram Offset 0x184826660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: slot
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
	Method: SetMappedShapeshiftAbility:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04826D00
		Ram Offset 0x184827900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: slot
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 4:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 5:
			Name: clearPrevious
			Type: System.Boolean
			Default Value: True
	Method: GetMappedEmoteAbilities:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04824F70
		Ram Offset 0x184825b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: output
			Type: Unity.Collections.NativeList`1<ProjectM.PrefabGUID>
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: GetMappedEmoteAbility:
		Accessibility: Private
		Return Type: ProjectM.PrefabGUID
		File Offset 0x04825390
		Ram Offset 0x184825f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: slot
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
	Method: GetEmoteSettingsKey:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04824EC0
		Ram Offset 0x184825ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: slot
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
	Method: SetMappedEmoteAbility:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04826960
		Ram Offset 0x184827560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: slot
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 4:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 5:
			Name: clearPrevious
			Type: System.Boolean
			Default Value: True
	Method: AlwaysUnlocked:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04824CF0
		Ram Offset 0x1848258f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: recipeData
			Type: ProjectM.RecipeData
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: progressionDependencyMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.PrefabGUID>
			Default Value: 
		Parameter 3:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
	Method: UserOwnsRequiredContent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04828840
		Ram Offset 0x184829440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: recipeData
			Type: ProjectM.RecipeData
			Default Value: 
		Parameter 1:
			Name: userContentFlags
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
		Parameter 2:
			Name: userContentDependencies
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.Shared.UserContentFlags>
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048288D0
		Ram Offset 0x1848294d0
		Virtual Method Slot: 65535
