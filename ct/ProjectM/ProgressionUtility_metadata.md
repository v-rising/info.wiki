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
		File Offset 0x02049C10
		Ram Offset 0x18204ae10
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
		File Offset 0x02049D40
		Ram Offset 0x18204af40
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
		File Offset 0x02048410
		Ram Offset 0x182049610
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
		File Offset 0x02049050
		Ram Offset 0x18204a250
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
		File Offset 0x02049AC0
		Ram Offset 0x18204acc0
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
		File Offset 0x02049B50
		Ram Offset 0x18204ad50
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
		File Offset 0x020499A0
		Ram Offset 0x18204aba0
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
		File Offset 0x020485B0
		Ram Offset 0x1820497b0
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
		File Offset 0x020484C0
		Ram Offset 0x1820496c0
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
		File Offset 0x020487B0
		Ram Offset 0x1820499b0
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
		File Offset 0x02048D50
		Ram Offset 0x182049f50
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
		File Offset 0x02047D90
		Ram Offset 0x182048f90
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
		File Offset 0x02048260
		Ram Offset 0x182049460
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
		File Offset 0x020476D0
		Ram Offset 0x1820488d0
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
		File Offset 0x02048360
		Ram Offset 0x182049560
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
		File Offset 0x02049600
		Ram Offset 0x18204a800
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
		File Offset 0x02047870
		Ram Offset 0x182048a70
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
		File Offset 0x02047C90
		Ram Offset 0x182048e90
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
		File Offset 0x020477C0
		Ram Offset 0x1820489c0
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
		File Offset 0x02049260
		Ram Offset 0x18204a460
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
		File Offset 0x020475F0
		Ram Offset 0x1820487f0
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
		File Offset 0x0204B140
		Ram Offset 0x18204c340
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
		File Offset 0x0204B1D0
		Ram Offset 0x18204c3d0
		Virtual Method Slot: 65535
