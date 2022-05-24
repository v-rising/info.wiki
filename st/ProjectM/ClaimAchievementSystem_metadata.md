Type: ProjectM.ClaimAchievementSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ProgressionDependencySystem
		Type: ProjectM.ProgressionDependencySystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ServerBalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049B85F0
		Ram Offset 0x1849b91f0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049B8840
		Ram Offset 0x1849b9440
		Virtual Method Slot: 13

	Method: HandleEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049B8060
		Ram Offset 0x1849b8c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: claimAchievement
			Type: ProjectM.Network.ClaimAchievementEvent
			Default Value: 
		Parameter 1:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: CompleteAchievement:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B7340
		Ram Offset 0x1849b7f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: achievementPrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: characterEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: achievementOwnerEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: logOnDuplicate
			Type: System.Boolean
			Default Value: True
	Method: IsSubTaskCompleted:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x049B8520
		Ram Offset 0x1849b9120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: requiredCompletedCount
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: subAchievementInProgressList
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AchievementInProgressElement>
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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
