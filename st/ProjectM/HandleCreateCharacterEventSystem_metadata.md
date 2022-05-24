Type: ProjectM.HandleCreateCharacterEventSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.HandleCreateCharacterEventSystem/<>c__DisplayClass5_0
		ProjectM.HandleCreateCharacterEventSystem/ProjectM.<>c__DisplayClass_TryIsNameValid_LambdaJob0

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _BootstrapSystem
		Type: ProjectM.ServerBootstrapSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CreateCharacterEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>TryIsNameValid_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>TryIsNameValid_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04872C20
		Ram Offset 0x184873820
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04872D90
		Ram Offset 0x184873990
		Virtual Method Slot: 13

	Method: TryIsNameValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04873C60
		Ram Offset 0x184874860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: characterNameString
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: invalidReason
			Type: ProjectM.CreateCharacterFailureReason
			Default Value: 
	Method: CheckFeaturesRequirements:
		Accessibility: Private
		Return Type: System.Byte
		File Offset 0x00E9C460
		Ram Offset 0x180e9d060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Byte
			Default Value: 
		Parameter 1:
			Name: userContent
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
		Parameter 2:
			Name: features
			Type: Unity.Entities.DynamicBuffer`1<T>
			Default Value: 
		Parameter 3:
			Name: defaultIndex
			Type: System.Byte
			Default Value: 
	Method: CheckAndClampFeature:
		Accessibility: Private
		Return Type: System.Byte
		File Offset 0x04872830
		Ram Offset 0x184873430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Byte
			Default Value: 
		Parameter 1:
			Name: featureCount
			Type: System.Byte
			Default Value: 
	Method: CreateFadeToBlackEntity:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x048728C0
		Ram Offset 0x1848734c0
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
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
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
		File Offset 0x04872A20
		Ram Offset 0x184873620
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForTryIsNameValid_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04873E70
		Ram Offset 0x184874a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 