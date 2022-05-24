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
		File Offset 0x01F9E2C0
		Ram Offset 0x181f9f4c0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F9E430
		Ram Offset 0x181f9f630
		Virtual Method Slot: 13

	Method: TryIsNameValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01F9F300
		Ram Offset 0x181fa0500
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
		File Offset 0x028AAA60
		Ram Offset 0x1828abc60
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
		File Offset 0x01F9DED0
		Ram Offset 0x181f9f0d0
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
		File Offset 0x01F9DF60
		Ram Offset 0x181f9f160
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01F9E0C0
		Ram Offset 0x181f9f2c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForTryIsNameValid_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F9F510
		Ram Offset 0x181fa0710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 