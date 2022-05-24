Type: ProjectM.ServantHelper:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.ServantHelper/ActiveMissionExtensions

	Method: TryGetMissionSetting:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04800360
		Ram Offset 0x184800f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: missionList
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.ServantMissionSetting>
			Default Value: 
		Parameter 1:
			Name: missionDataID
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: mission
			Type: ProjectM.ServantMissionSetting
			Default Value: 
	Method: GetMissionSuccessChanceForServant:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x047FF830
		Ram Offset 0x184800430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: servantMissionSettings
			Type: ProjectM.ServantMissionSettingsSingleton
			Default Value: 
		Parameter 3:
			Name: selectedMission
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: currentServant
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: allAssignedServants
			Type: Unity.Entities.Entity[]
			Default Value: 
		Parameter 6:
			Name: missionStability
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: partyPower
			Type: System.Int32
			Default Value: 
		Parameter 8:
			Name: perkLootBonus
			Type: System.Single
			Default Value: 
	Method: TryFindFactionPerk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x048000E0
		Ram Offset 0x184800ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: perkCollectionEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: unitEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: perk
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryFindBloodTypePerk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x047FFED0
		Ram Offset 0x184800ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: perkCollectionEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: unitEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: perk
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetAllServants:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047FF4E0
		Ram Offset 0x1848000e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: throneEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: servantCoffinList
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: buildingFloorTerritoryDisabled
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
			Default Value: 
		Parameter 5:
			Name: result
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: AddRandomizedLootFromMission:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047FF000
		Ram Offset 0x1847ffc00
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
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
		Parameter 3:
			Name: itemMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 4:
			Name: prefabMapping
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 5:
			Name: selectedMission
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 6:
			Name: servantMissionSettings
			Type: ProjectM.ServantMissionSettingsSingleton
			Default Value: 
		Parameter 7:
			Name: servantMissionSetting
			Type: ProjectM.ServantMissionSetting
			Default Value: 
		Parameter 8:
			Name: servant
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 9:
			Name: perkLootBonus
			Type: System.Single
			Default Value: 
		Parameter 10:
			Name: serverGameBalanceSettings
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 